# Auditoría del flujo de CPU hotplug — kernel candidato 3.10.103

**Estado:** análisis estático de fuente; no implementado ni probado en el dispositivo.  
**Repositorio de referencia:** `olliiiver/android_kernel_samsung_gtelwifi`  
**Rama:** `cm-14.1`  
**Commit revisado:** `752bb20c79810ff54f07460dc5a6c4ff65c37463`  
**Archivo:** `drivers/cpuhotplug/sprd_hotplug.c`

> Esta auditoría describe el código fuente candidato. No demuestra que sea idéntico al kernel instalado en la tablet, cuyo identificador observado es `3.10.103-fuckingkernel`.

## 1. Ruta de conexión

La función `sprd_plugin_one_cpu_ss()`:

- Comprueba que el número de CPU online sea menor que `cpu_num_limit`.
- Selecciona la primera CPU offline posterior a CPU0 mediante `cpumask_next_zero(0, cpu_online_mask)`.
- Comprueba `cpu_hotplug_disable`.
- Invoca `cpu_up(cpuid)`.

El resultado de `cpu_up()` no se comprueba en este código. En la ruta normal no se observa un reinicio explícito del historial de carga de CPU0 antes o después de conectar una CPU.

## 2. Ruta de desconexión

La función `sprd_unplug_one_cpu_ss()`:

- Solo intenta desconectar cuando `num_online_cpus() > 1`.
- Selecciona la primera CPU online posterior a CPU0 mediante `cpumask_next(0, cpu_online_mask)`.
- Comprueba `cpu_hotplug_disable`.
- Invoca `cpu_down(cpuid)`.

El resultado de `cpu_down()` no se comprueba. La condición `num_online_cpus() > 1` permite desconectar desde dos CPU online y dejar una sola CPU online. Por tanto, esta condición no implementa un mínimo de dos CPU.

## 3. Decisión de desconexión e historial

En `sd_check_cpu_sprd()`, para `dvfs_unplug_select > 2`, se ejecuta `sd_unplug_avg_load11(0, ...)`. La carga entregada procede de `dbs_check_cpu_sprd()`, que calcula la utilización de cada CPU online y pasa a la función de decisión la carga máxima observada, no la suma de las utilizaciones.

Cuando el promedio calculado cae por debajo de `cpu_down_threshold` (o se supera el límite máximo en la condición correspondiente), el código reinicia el historial asociado a CPU0 antes de programar `unplug_work`. Se limpian:

- `percpu_load[0]`
- `cur_window_size[0]`, `cur_window_index[0]`, `cur_window_cnt[0]`
- `prev_window_size[0]`, `first_window_flag[0]`
- `sum_load[0]`
- `ga_percpu_total_load[0]`

El reinicio ocurre antes de que el worker confirme que la desconexión se completó. Si el trabajo no llega a ejecutarse o `cpu_down()` falla, se habrá descartado el historial igualmente.

No se observa un reinicio equivalente del historial en la ruta normal de conexión dentro de las funciones revisadas.

## 4. Programación de trabajos

Las operaciones se programan con `schedule_delayed_work_on(0, ... , 0)`, de modo que los trabajos se colocan en la CPU0. El valor de retorno de estas llamadas no se comprueba.

Una solicitud de trabajo ya pendiente puede no generar una segunda ejecución. La decisión de hotplug se evalúa desde el hilo `sprd_hotplug`, con periodo nominal de 100 ms, mientras las operaciones se ejecutan en trabajos diferidos.

No se debe interpretar esta programación como una garantía de que cada decisión produce una operación independiente. La implementación Balanced deberá mantener un estado explícito de transición y verificar los resultados de `cpu_up()` y `cpu_down()`.

## 5. Parámetros y observaciones

### `cpu_down_count`

En el archivo revisado solo aparece en:

- Declaración de la estructura de tuners.
- Inicialización con `DEF_CPU_DOWN_COUNT` (3).
- Funciones sysfs de lectura y escritura.
- Registro del atributo sysfs.

No aparece en la ruta de decisión de desconexión revisada. Por ello, en esta versión de fuente no representa un contador de muestras consecutivas antes de desconectar.

### `dvfs_unplug_select`

El valor inicial es 3. Los valores mayores que 2 seleccionan `sd_unplug_avg_load11()`. Para el valor 3 se usa la fila 3 de `a_sub_windowsize`:

`{4, 5, 5, 6, 7, 7}`

Con ventana máxima de 8 muestras, los tamaños elegidos por `sd_adjust_window()` son:

| Rango de carga | Tamaño de ventana |
|---|---:|
| >= 100 | 4 |
| >= 90 y < 100 | 3 |
| >= 80 y < 90 | 3 |
| >= 50 y < 80 | 2 |
| >= 0 y < 50 | 1 |

Los umbrales corresponden a los valores predeterminados de esta fuente (`load_critical=100`, `load_hi=90`, `load_mid=80`, `load_light=50`, `load_lo=0`). La ventana no es fija.

## 6. Implicaciones para Balanced

La política Balanced propuesta no debe limitarse a cambiar `cpu_down_count` ni a ajustar la tabla DVFS. Requiere una lógica de decisión propia porque sus objetivos son diferentes:

- Mínimo de dos CPU online y máximo de cuatro.
- Utilización agregada calculada a partir de deltas por CPU, con rango de 0 a 100 por cada CPU online.
- Ventana temporal definida y persistencia explícita para conectar y desconectar.
- Tiempo mínimo online y enfriamiento entre transiciones.
- Una sola transición de hotplug en curso.
- Comprobación de errores de `cpu_up()` y `cpu_down()`.
- Reinicio o actualización coherente de muestras al cambiar la topología.
- Respeto de suspensión, límites térmicos y mecanismos de seguridad existentes.

La selección de CPU para desconectar también debe ser deliberada. El controlador actual desconecta la primera CPU online después de CPU0; no selecciona la menos ocupada.

## 7. Límites de esta auditoría

- Es una revisión estática de la rama y commit indicados.
- No se ha compilado esta fuente ni se ha probado en el SM-T560.
- La similitud de mensajes de log y símbolos con el dispositivo no demuestra identidad binaria.
- No se ha establecido que el DTS de esta rama sea la revisión exacta de la tablet.
- No se debe flashear un kernel construido desde esta fuente sin completar auditoría de configuración, toolchain, DTB, ramdisk y recuperación.

**Conclusión:** el controlador candidato confirma la familia de implementación Spreadtrum, pero su algoritmo no cumple directamente los objetivos de Balanced. La siguiente fase es cerrar el diseño de estados, temporizadores, medición de carga y protección térmica antes de escribir o compilar código.
