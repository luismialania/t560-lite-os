# Auditoría de fuente candidata — Kernel SM-T560 / Linux 3.10.103

**Estado:** candidato de alta compatibilidad identificado; pendiente de validación local contra el kernel instalado.  
**Dispositivo objetivo:** Samsung Galaxy Tab E Wi‑Fi SM-T560 (`gtelwifi`).  
**Decisión actual:** mantener Linux 3.10.103 como base prevista de T560 Lite OS.

## 1. Hallazgo principal

Se identificó este repositorio público:

- **Repositorio:** [olliiiver/android_kernel_samsung_gtelwifi](https://github.com/olliiiver/android_kernel_samsung_gtelwifi)
- **Rama:** `cm-14.1`
- **Commit de la rama consultado:** `752bb20c79810ff54f07460dc5a6c4ff65c37463`
- **Versión declarada en Makefile:** Linux 3.10.103
- **Configuración:** `arch/arm/configs/my_defconfig`
- **Árbol de dispositivo:** `arch/arm/boot/dts/sprd-scx35_gtelwifi_revXX.dts`

Este árbol es una coincidencia mucho más cercana al objetivo que el kernel GTel3G: el propio defconfig activa `CONFIG_MACH_GTELWIFI=y` y el árbol incluye archivos DTS denominados `gtelwifi`.

## 2. Evidencia de correspondencia con SM-T560

### 2.1 Versión del kernel

El `Makefile` de la rama `cm-14.1` declara:

```make
VERSION = 3
PATCHLEVEL = 10
SUBLEVEL = 103
```

### 2.2 Configuración de plataforma

En `arch/arm/configs/my_defconfig` se encontraron:

```text
CONFIG_ARCH_SC=y
CONFIG_ARCH_SCX35=y
CONFIG_ARCH_SCX30G2=y
CONFIG_MACH_GTELWIFI=y
CONFIG_SPRD_CPU_DYNAMIC_HOTPLUG=y
CONFIG_HOTPLUG_CPU=y
CONFIG_CPU_FREQ_DEFAULT_GOV_INTERACTIVE=y
CONFIG_LOCALVERSION="-cm"
```

La configuración confirma que el defconfig está preparado para la plataforma GTel Wi‑Fi y activa el hotplug dinámico Spreadtrum.

### 2.3 Device tree

La rama contiene, entre otros, estos archivos:

- `sprd-scx35_gtelwifi_rev09.dts`
- `sprd-scx35_gtelwifi_rev10.dts`
- `sprd-scx35_gtelwifi_rev11.dts`

El archivo `sprd-scx35_gtelwifi_rev10.dts` incluye la base SCX35 y la descripción SC7730, identifica el panel táctil como modelo `T560` y reserva memoria para componentes del sistema. Es evidencia adicional de correspondencia con la familia de dispositivo objetivo.

## 3. Correspondencia del controlador hotplug

Archivo:

`drivers/cpuhotplug/sprd_hotplug.c`

SHA del blob consultado:

```text
84670d2677038bc431ebaf62a53640c0d9d7be5f
```

Se verificaron coincidencias relevantes con el dispositivo investigado:

- Nombre del controlador y funciones `sprd_hotplug`, `dbs_check_cpu_sprd`, `sd_check_cpu_sprd`, `sprd_plugin_one_cpu_ss` y `sprd_unplug_one_cpu_ss`.
- Parámetros sysfs como `cpu_num_limit`, `cpu_num_min_limit`, `cpu_down_threshold`, `cpu_down_count` y `cpu_score_up_threshold`.
- Selectores `dvfs_plug_select`, `dvfs_unplug_select` y `dvfs_score_select`.
- Mensajes de registro como `we gonna plugin cpu%d` y `we gonna unplug cpu%d`.
- Periodo nominal `SPRD_HOTPLUG_SCHED_PERIOD_TIME (100)`.

Además, los mensajes de depuración y los números de línea visibles en la reconstrucción del binario son compatibles con la organización de `sd_check_cpu_sprd()` en esta fuente. Esta coincidencia es una señal fuerte, pero no equivale a una comparación binaria completa.

### 3.1 Protección de tiempo mínimo online

En la función `sprd_unplug_one_cpu_ss()` de esta rama no aparece la protección `SPRD_HOTPLUG_MIN_ONLINE_TIME` que sí se encontró en la fuente de referencia 3.10.108 examinada anteriormente.

Esto concuerda con los ciclos cortos de conexión/desconexión observados en el dispositivo, aunque por sí solo no demuestra que esta rama sea el origen exacto del binario instalado.

### 3.2 Parámetro cpu_down_count

En este archivo, `cpu_down_count` aparece en la estructura de tuners, inicialización y funciones sysfs de lectura/escritura. No se encontró una referencia en la ruta principal de decisión de desconexión examinada. No se debe concluir que sea inútil en todo el kernel sin ampliar el análisis a otras rutas.

## 4. Diferencia que impide declararlo fuente exacta

El dispositivo informa:

```text
3.10.103-fuckingkernel
```

En cambio, el defconfig de esta rama contiene:

```text
CONFIG_LOCALVERSION="-cm"
```

Esto produce una diferencia de identificación de compilación, salvo que la compilación original haya sobrescrito la versión local mediante otro mecanismo o haya usado un defconfig modificado.

Por tanto:

- La versión base coincide: 3.10.103.
- La familia de dispositivo coincide: GTel Wi‑Fi.
- El controlador hotplug y sus interfaces coinciden ampliamente.
- La cadena de versión local no coincide.
- No se ha comparado todavía todo el árbol ni la configuración efectiva del binario instalado.

**Conclusión:** es una fuente candidata de alta compatibilidad y la mejor base localizada hasta ahora, pero no se etiqueta como fuente exacta del kernel instalado.

## 5. Repositorios de referencia secundarios

- [pedrocarvs26-ops/android_kernel_samsung_gtel3g](https://github.com/pedrocarvs26-ops/android_kernel_samsung_gtel3g): fuente de referencia GTel3G 3.10.108; útil para comparar cambios del controlador, pero no sustituye el árbol GTel Wi‑Fi.
- [codeworkx/android_kernel_samsung_gtelwifi](https://github.com/codeworkx/android_kernel_samsung_gtelwifi): árbol legacy 3.10.17; útil como referencia histórica, no como base directa 3.10.103.
- [denizkoekden/gtelwifi-mainline](https://github.com/denizkoekden/gtelwifi-mainline): referencia experimental mainline; no debe mezclarse automáticamente con el kernel vendor 3.10.

## 6. Siguiente procedimiento

1. Clonar la rama `cm-14.1` en WSL dentro de un directorio separado del árbol legacy.
2. Registrar el commit exacto y comprobar que el árbol de trabajo está limpio.
3. Comparar `sprd_hotplug.c`, `my_defconfig`, DTS y funciones cpufreq con los datos extraídos del dispositivo.
4. Comparar configuración efectiva y cadena de versión antes de compilar.
5. No copiar el árbol completo a este repositorio de proyecto ni publicar binarios de terceros hasta revisar licencia, procedencia y estrategia de mantenimiento.
6. Solo después crear una rama de trabajo propia para T560 Lite OS y empezar los cambios de Balanced.

## 7. Referencias directas

- [Makefile 3.10.103](https://github.com/olliiiver/android_kernel_samsung_gtelwifi/blob/cm-14.1/Makefile)
- [my_defconfig](https://github.com/olliiiver/android_kernel_samsung_gtelwifi/blob/cm-14.1/arch/arm/configs/my_defconfig)
- [DTS GTel Wi‑Fi rev10](https://github.com/olliiiver/android_kernel_samsung_gtelwifi/blob/cm-14.1/arch/arm/boot/dts/sprd-scx35_gtelwifi_rev10.dts)
- [Controlador Spreadtrum hotplug](https://github.com/olliiiver/android_kernel_samsung_gtelwifi/blob/cm-14.1/drivers/cpuhotplug/sprd_hotplug.c)
- [Commit consultado](https://github.com/olliiiver/android_kernel_samsung_gtelwifi/commit/752bb20c79810ff54f07460dc5a6c4ff65c37463)

---

**Resultado de la auditoría:** fuente 3.10.103 específica para GTel Wi‑Fi identificada. Pendiente de validación local y comparación con el kernel `3.10.103-fuckingkernel` del dispositivo.
