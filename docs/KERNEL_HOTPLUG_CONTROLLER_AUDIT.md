# Auditoría del controlador CPU hotplug — kernel 3.10.103 candidato

**Proyecto:** T560 Lite OS  
**Dispositivo objetivo:** Samsung Galaxy Tab E 9.6 Wi‑Fi (SM-T560, `gtelwifi`)  
**Fuente auditada:** `olliiiver/android_kernel_samsung_gtelwifi`, rama `cm-14.1`  
**Commit auditado:** `752bb20c79810ff54f07460dc5a6c4ff65c37463`  
**Archivo principal:** `drivers/cpuhotplug/sprd_hotplug.c`  
**Estado:** auditoría estática de fuente candidata; no compilada ni probada en el dispositivo.

> Esta auditoría describe el código del commit indicado. No demuestra que ese commit sea la fuente exacta del kernel instalado en la tablet. El kernel del dispositivo informa `3.10.103-fuckingkernel`, mientras que la configuración candidata incluye `CONFIG_LOCALVERSION="-cm"`. La similitud de mensajes y símbolos indica una familia de implementación compatible, no identidad binaria.

## 1. Resumen ejecutivo

El controlador Spreadtrum realiza sus decisiones de hotplug mediante un hilo de evaluación nominalmente periódico cada 100 ms. Para conectar CPU acumula una puntuación basada en la carga máxima observada; para desconectar utiliza una media móvil de esa carga. La carga que recibe la lógica de decisión no es la suma de utilización de todas las CPU: `dbs_check_cpu_sprd()` calcula la utilización de las CPU online y conserva el máximo.

La ruta de desconexión configurada en el dispositivo (`dvfs_unplug_select=3`) usa `sd_unplug_avg_load11()` y una ventana adaptativa. El parámetro `cpu_down_count` se expone mediante sysfs, pero en este archivo no participa en la decisión de desconexión.

El worker de desconexión selecciona la primera CPU online después de CPU0. El código examinado no implementa una protección explícita de tiempo mínimo online después de conectar una CPU. Las operaciones se programan como delayed work sobre CPU0.

## 2. Parámetros observados en el dispositivo

Valores leídos previamente en la tablet:

| Parámetro | Valor |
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

Estos son valores observados en el dispositivo; no todos son necesariamente valores predeterminados de la fuente.

## 3. Evaluación y carga utilizada

`sprd_hotplug()` llama a `dbs_check_cpu_sprd()` con un periodo nominal de 100 ms (`SPRD_HOTPLUG_SCHED_PERIOD_TIME`).

En `dbs_check_cpu_sprd()` se itera sobre las CPU online, se calcula la utilización de cada una a partir de los deltas de tiempo ocupado/idle y se conserva `max_load`. Ese único máximo se entrega a `sd_check_cpu_sprd(max_load)`.

**Consecuencia:** la decisión original no utiliza carga agregada. Una carga del 80% en una CPU y una carga del 80% en dos CPU pueden producir el mismo valor de entrada a la lógica. Balanced propone una métrica distinta: suma de utilizaciones por CPU online (rango conceptual 0–100 × número de CPU online), con umbrales definidos sobre esa suma.

## 4. Conexión de CPU

La conexión se programa mediante `schedule_delayed_work_on(0, &plugin_work, 0)`. El worker `sprd_plugin_one_cpu_ss()`:

- comprueba que el número de CPU online sea menor que `cpu_num_limit`;
- selecciona la primera CPU offline después de CPU0 mediante `cpumask_next_zero(0, cpu_online_mask)`;
- comprueba `cpu_hotplug_disable`;
- llama a `cpu_up(cpuid)`.

La ruta ordinaria no comprueba el código de retorno de `cpu_up()` en el fragmento auditado.

## 5. Desconexión de CPU

La desconexión se programa mediante `schedule_delayed_work_on(0, &unplug_work, 0)`. El worker `sprd_unplug_one_cpu_ss()`:

- exige que haya más de una CPU online;
- selecciona la primera CPU online después de CPU0 mediante `cpumask_next(0, cpu_online_mask)`;
- comprueba `cpu_hotplug_disable`;
- llama a `cpu_down(cpuid)`.

El worker no selecciona la CPU menos ocupada: desconecta por orden de máscara, preservando CPU0. Tampoco se identificó en esta función una comprobación explícita de tiempo mínimo online. Esto no excluye protecciones internas de otras capas del kernel.

## 6. Lógica de decisión y ventanas

### 6.1 Conexión

`sd_check_cpu_sprd()` acumula el resultado de `cpu_evaluate_score()` en `cpu_score`. Si la puntuación llega a `cpu_score_up_threshold`, reinicia la puntuación y programa `plugin_work`.

La evaluación de puntuación depende de `dvfs_score_select`, del número de CPU online, de los umbrales de carga y de tablas internas. No equivale a una condición de persistencia temporal fija.

### 6.2 Desconexión

Con `dvfs_unplug_select=3`, la ruta ejecutada es `sd_unplug_avg_load11()` (la condición del código es `dvfs_unplug_select > 2`). La ventana se ajusta mediante `sd_adjust_window()`, que usa la fila seleccionada de `a_sub_windowsize`.

La fila 3 (índice 3, cuarta fila) es:

`{4, 5, 5, 6, 7, 7}`

Con una ventana máxima de 8 muestras, el tamaño se obtiene restando el valor de la columna correspondiente a 8. Los umbrales de carga predeterminados en la fuente son 100, 90, 80, 50 y 0. Por ello, los tamaños nominales seleccionados por los seis intervalos son 4, 3, 3, 2, 1 y 1 muestras, respectivamente. La duración real depende del intervalo de evaluación y de los cambios de la tasa de muestreo; no debe describirse como una ventana fija de 500 ms.

La carga que alimenta este historial es el máximo de utilización entre CPU online, no una carga independiente medida para CPU0. El historial está indexado como CPU0 porque la llamada examinada usa `sd_unplug_avg_load11(0, ...)`.

### 6.3 Reinicio de historial

Cuando la condición de desconexión se cumple, el código reinicia para el índice 0:

- `percpu_load[0]`
- `cur_window_size[0]`
- `cur_window_index[0]`
- `cur_window_cnt[0]`
- `prev_window_size[0]`
- `first_window_flag[0]`
- `sum_load[0]`
- el arreglo `ga_percpu_total_load[0]`

Después programa el trabajo de desconexión. En el fragmento de conexión revisado no aparece un reinicio equivalente del historial.

## 7. Parámetro `cpu_down_count`

La búsqueda de referencias en este archivo encontró usos para:

- declaración en `struct sd_dbs_tuners`;
- inicialización con `DEF_CPU_DOWN_COUNT` (3);
- función sysfs de escritura;
- función sysfs de lectura;
- registro del atributo.

No se encontró una referencia en la lógica de decisión de desconexión. Por tanto, **en este archivo y commit, `cpu_down_count` no representa un contador de muestras consecutivas ni determina cuándo desconectar una CPU**.

## 8. Desactivación del hotplug

`store_cpu_hotplug_disable()` actualiza el indicador y, cuando se establece un valor distinto de cero, activa `HOTPLUG_DISABLE_ACTION_ACTIVE` y programa `plugin_work`.

El worker de conexión reconoce ese estado y recorre `cpu_possible_mask`, llamando a `cpu_up()` para cada CPU offline. Luego limpia el estado atómico. En consecuencia, desactivar el hotplug dinámico también intenta reconectar todas las CPU posibles.

En la función de escritura revisada no se observan llamadas explícitas a `cancel_delayed_work()` o `cancel_delayed_work_sync()` para cancelar los trabajos de conexión/desconexión pendientes, ni una espera explícita a que termine un trabajo previo. Esto señala una cuestión de coordinación que una implementación nueva debe resolver; no prueba por sí solo que se produzca una carrera, porque el subsistema de hotplug del kernel tiene sus propios mecanismos de serialización.

## 9. Suspensión y gestión térmica

En este archivo:

- `is_suspend` se declara y se inicializa en `false`; no se encontró una lectura o actualización en las búsquedas realizadas.
- No se encontraron callbacks propios de early suspend, late resume, suspend o resume.
- `linux/thermal.h` está incluido, pero no se encontraron llamadas térmicas, lecturas de temperatura ni registro de cooling device en este archivo.

**Límite de la conclusión:** esto solo describe `sprd_hotplug.c`. La gestión térmica, las restricciones de CPU y la coordinación de suspensión pueden residir en otros subsistemas y archivos del kernel. No debe concluirse que el kernel completo carece de esas protecciones.

## 10. Riesgos y requisitos para Balanced

La nueva política no debe limitarse a cambiar tunables del controlador existente. Debe diseñarse y revisarse con, al menos, estas propiedades:

1. Límites explícitos: mínimo de 2 y máximo de 4 CPU online para el perfil Balanced.
2. CPU0 siempre online.
3. Métrica de carga agregada calculada a partir de deltas por CPU, con tratamiento correcto de CPU que entran o salen online.
4. Ventana móvil y persistencia temporal independientes y documentadas.
5. Una transición de hotplug a la vez; serialización y gestión de trabajos pendientes.
6. Verificación de los retornos de `cpu_up()` y `cpu_down()`, con recuperación ante fallos.
7. Reinicio o invalidación de muestras después de cambios de topología, suspensión y eventos térmicos relevantes.
8. Coordinación con los mecanismos térmicos y de suspensión existentes, que deben auditarse fuera de este archivo.
9. Temporizadores compatibles con Linux 3.10 y comparaciones seguras ante wraparound de jiffies.
10. Mantener inicialmente el governor cpufreq `interactive` sin cambios para aislar los efectos del hotplug.

### Parámetros de Balanced v1.0 propuestos

| Parámetro | Propuesta inicial |
|---|---:|
| CPU online mínima | 2 |
| CPU online máxima | 4 |
| Periodo de evaluación | 100 ms |
| Ventana móvil | 500 ms |
| Persistencia para conectar | 300 ms |
| Tiempo mínimo online antes de desconectar | 2 s |
| Enfriamiento tras conexión | 1.5 s |
| Transiciones simultáneas | 1 |

Los umbrales de carga agregada propuestos previamente (140% para conectar la tercera CPU, 210% para conectar la cuarta, 90% y 65% para desconexión) siguen siendo hipótesis iniciales. Deben validarse con mediciones reales y no están implementados ni probados.

## 11. Estado y limitaciones

- [x] Inspección estática del controlador candidato.
- [x] Identificación de la ruta de conexión y desconexión.
- [x] Identificación de la métrica de carga entregada a la política.
- [x] Revisión de tablas y ventana adaptativa para `dvfs_unplug_select=3`.
- [x] Comprobación de que `cpu_down_count` no interviene en la decisión examinada.
- [x] Revisión de desactivación y reconexión de CPU.
- [x] Búsqueda de referencias a suspensión y térmica en el archivo.
- [ ] Confirmar la revisión DTS exacta del dispositivo.
- [ ] Auditar los subsistemas térmico y de suspensión fuera de este archivo.
- [ ] Demostrar correspondencia exacta entre la fuente candidata y el kernel instalado.
- [ ] Diseñar, implementar, compilar y probar Balanced.

**No se ha modificado el código del kernel, no se ha compilado una imagen y no se ha flasheado el dispositivo.**
