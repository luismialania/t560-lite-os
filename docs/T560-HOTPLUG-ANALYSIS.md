# Análisis técnico del hotplug — Samsung Galaxy Tab E SM-T560

**Proyecto:** T560 Lite OS  
**Dispositivo:** Samsung Galaxy Tab E 9.6 Wi‑Fi (SM-T560, `gtelwifi`)  
**ROM observada:** DotOS Android 7.1.2 (`NJH47F`)  
**Kernel instalado:** `3.10.103-fuckingkernel`  
**Arquitectura:** ARMv7, 32 bits  
**Estado:** investigación preliminar consolidada; no es una auditoría completa del código exacto.

## 1. Objetivo

Documentar el comportamiento observado del hotplug original, separar los hechos del dispositivo de las conclusiones obtenidas en fuentes de referencia y establecer una base para diseñar la política de CPU de T560 Lite OS.

La investigación fue de solo lectura. No se modificaron parámetros del kernel ni valores de sysfs.

## 2. Plataforma

| Elemento | Dato |
|---|---|
| Modelo | Samsung Galaxy Tab E 9.6 Wi‑Fi SM-T560 |
| Codename | `gtelwifi` |
| SoC | Spreadtrum SC8830 / SC7730SE |
| CPU | 4 × ARM Cortex-A7 |
| Arquitectura | ARMv7 de 32 bits |
| Frecuencia máxima observada | 1.3 GHz |
| Kernel instalado | `3.10.103-fuckingkernel` |
| Gobernador cpufreq | `interactive` |
| Driver cpufreq | `sprd` |

Identificación observada:

```text
Linux localhost 3.10.103-fuckingkernel #2 SMP PREEMPT
Sun Apr 29 07:00:07 EEST 2018 armv7l
```

## 3. Evidencia observada en el dispositivo

### 3.1 Topología y actividad

```text
/sys/devices/system/cpu/possible = 0-3
/sys/devices/system/cpu/present  = 0-3
```

El estado `online` cambia dinámicamente. En reposo se observó `0`, y los registros de `dmesg` muestran conexión y desconexión repetida de CPU1; con mayor actividad también se observaron operaciones sobre CPU2 y CPU3.

Mensajes observados:

```text
!!  we gonna plugin cpu1  !!
CPU1: Booted secondary processor
!!  we gonna unplug cpu1  !!
CPU1: shutdown
```

### 3.2 Controlador integrado

En `/proc/kallsyms` se identificaron, entre otros, los símbolos:

- `sprd_hotplug`
- `sprd_hotplug_init`
- `ksprd_hotplug`
- `dbs_check_cpu_sprd`
- `sd_check_cpu_sprd`
- `sprd_plugin_one_cpu_ss`
- `sprd_unplug_one_cpu_ss`
- `cpu_up` y `cpu_down`

`/proc/modules` estaba vacío y no se encontró un módulo hotplug independiente en `/system/lib/modules`. La evidencia apunta a que el controlador Spreadtrum está integrado en el kernel (*built-in*).

### 3.3 Parámetros sysfs observados

Ruta: `/sys/devices/system/cpu/cpuhotplug/`

| Parámetro | Valor observado |
|---|---:|
| `cpu_hotplug_disable` | 0 |
| `cpu_num_limit` | 4 |
| `cpu_num_min_limit` | 1 |
| `cpu_down_threshold` | 30 |
| `cpu_down_count` | 3 |
| `cpu_score_up_threshold` | 100 |
| `dvfs_plug` | `dvfs_plug_select 0` |
| `dvfs_unplug` | `dvfs_unplug_select 3` |
| `dvfs_score` | `dvfs_score_select 4` |

Estos valores son una fotografía de la configuración observada, no una recomendación para T560 Lite OS. El significado completo de todos los selectores no está demostrado para el binario instalado. En particular, no se confirmó el uso de `cpu_down_count` en la ruta de decisión inspeccionada.

## 4. cpufreq

Se observó:

```text
scaling_driver = sprd
scaling_governor = interactive
scaling_available_governors = interactive performance
```

Frecuencias disponibles: `1300000 1200000 1000000 768000`.

Parámetros de `interactive` observados:

| Parámetro | Valor |
|---|---:|
| `timer_rate` | 100000 µs |
| `min_sample_time` | 80000 µs |
| `hispeed_freq` | 1300000 |
| `go_hispeed_load` | 99 |
| `above_hispeed_delay` | 20000 µs |
| `target_loads` | 90 |

El muestreo del gobernador cpufreq no debe confundirse con el periodo del hilo hotplug.

## 5. Lógica identificada en fuentes de referencia

Se estudiaron fuentes que no corresponden exactamente al kernel instalado:

- `pedrocarvs26-ops/android_kernel_samsung_gtel3g`, rama `lineage-17.1-gtel3g`, kernel 3.10.108.
- `codeworkx/android_kernel_samsung_gtelwifi`, rama `cm-11.0`, kernel 3.10.17.

En ambas fuentes se encontró el controlador `drivers/cpuhotplug/sprd_hotplug.c`. En las versiones revisadas:

- El hilo `ksprd_hotplug` usa un periodo nominal de evaluación de 100 ms.
- `dbs_check_cpu_sprd()` calcula carga a partir de diferencias de tiempo idle y wall.
- La carga máxima de los núcleos online alimenta la evaluación.
- `sd_check_cpu_sprd()` coordina las decisiones de conexión y desconexión.
- La desconexión usa una ventana móvil / buffer circular y umbrales.

En la fuente 3.10.108, `dvfs_score_select=4` selecciona la fila 0 de la tabla mediante módulo 4. Esto describe esa fuente de referencia, no demuestra que la tabla del binario 3.10.103 sea idéntica.

Diferencia importante: en la función de desconexión de 3.10.108 aparece una protección de tiempo mínimo online de aproximadamente un segundo desde la última conexión exitosa. No se encontró esa protección en la función revisada de 3.10.17. No se ha demostrado si está presente en el binario 3.10.103.

## 6. Extracción y análisis del binario 3.10.103

La imagen del kernel se extrajo de `/dev/block/mmcblk0p20`. SHA-256 de la copia local:

```text
5E06F6C9395E5EBBE3885C70E832FB333550B9CC9CE47862674D96B644DB84AE
```

Se extrajo el `zImage` y se descomprimió su payload. No se dispone de `vmlinux`, `System.map` ni `.config` originales.

Se reconstruyó KALLSYMS:

- 73 106 nombres de símbolos.
- Los offsets calculados de `kallsyms_markers` coincidieron con la tabla.
- Los 256 offsets de `kallsyms_token_index` coincidieron con los inicios de tokens reconstruidos.
- Se identificaron los símbolos hotplug y se contrastaron con `/proc/kallsyms`.

Direcciones reconstruidas:

| Símbolo | Dirección |
|---|---:|
| `sprd_unplug_one_cpu_ss` | `0xC052485C` |
| `sd_check_cpu_sprd` | `0xC0525510` |
| `dbs_check_cpu_sprd` | `0xC05255C4` |
| `sprd_hotplug` | `0xC0525648` |
| `sprd_plugin_one_cpu_ss` | `0xC0778510` |
| `sprd_hotplug_init` | `0xC0AEF984` |

Las direcciones son resultados de reconstrucción y deben tratarse con cautela: algunas asociaciones entre símbolos y destinos de llamadas del desensamblado mostraron discrepancias.

Al comienzo de `sprd_unplug_one_cpu_ss` se observó una lectura en `0xC0B380C0` y otra en `0xC0D703D0`, esta última coincidente con el símbolo reconstruido `percpu_load`. La primera dirección presenta alias de símbolos (`tasklist_lock` y `softirq_vec`); su significado semántico no se ha resuelto. No se atribuye una interpretación temporal o funcional definitiva a esa comparación.

## 7. Hallazgos y límites

### Confirmado en el dispositivo / binario

- El kernel instalado es `3.10.103-fuckingkernel`.
- El controlador Spreadtrum hotplug está integrado en el kernel.
- Hay cuatro CPU posibles y presentes.
- El hotplug está habilitado (`cpu_hotplug_disable=0`).
- Se observan conexiones y desconexiones de CPU secundarias.
- Los parámetros principales están expuestos en sysfs.
- Se reconstruyeron nombres KALLSYMS relevantes y se localizó la función de desconexión.

### Confirmado solo en las fuentes de referencia

- Periodo nominal de 100 ms.
- Cálculo de carga máxima entre CPU online.
- Detalles de las tablas de puntuación y ventanas analizadas.
- Protección de un segundo en la versión 3.10.108.

### No demostrado para 3.10.103

- Significado exacto de la lectura en `0xC0B380C0`.
- Lógica completa de todas las ramas de desconexión.
- Presencia o ausencia de una protección de un segundo.
- Uso de `cpu_down_count` en otras rutas.
- Semántica completa de todos los selectores `dvfs_*`.

## 8. Decisión para T560 Lite OS

Se selecciona el kernel 3.10.103 como base de trabajo, sujeto a recuperar y validar una fuente compatible. El controlador original se conservará como referencia hasta comprender sus dependencias.

La siguiente fase será diseñar e implementar una política propia, con pruebas reproducibles de estabilidad, latencia, consumo y temperatura. No se deben trasladar automáticamente al kernel instalado los detalles confirmados únicamente en las fuentes 3.10.108 o 3.10.17.

**Cierre:** la investigación del hotplug original es suficiente para pasar al diseño. No se recomienda continuar con más desensamblado de bajo nivel en esta etapa.
