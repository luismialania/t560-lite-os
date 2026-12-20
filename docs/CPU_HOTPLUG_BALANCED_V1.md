# T560 Lite OS — CPU Hotplug Balanced v1.0

**Estado:** propuesta de diseño; no implementada ni validada en hardware.  
**Base prevista:** kernel Linux 3.10.103 compatible con Samsung SM-T560 (`gtelwifi`).  
**Hardware objetivo:** 4 × ARM Cortex-A7, ARMv7, 32 bits.

## 1. Objetivo

Equilibrar fluidez, autonomía y estabilidad en el SM-T560. La política debe mantener al menos dos CPU online, activar núcleos adicionales cuando exista demanda sostenida y evitar oscilaciones frecuentes (*hotplug thrashing*).

Los parámetros de este documento son valores iniciales de ingeniería para pruebas, no valores óptimos demostrados.

## 2. Configuración inicial

| Parámetro | Valor propuesto |
|---|---:|
| CPU mínimas online | 2 |
| CPU máximas online | 4 |
| CPU permanentes previstas | CPU0 y CPU1 |
| CPU adicionales | CPU2 y CPU3 |
| Periodo nominal de evaluación | 100 ms |
| Ventana móvil de carga | 500 ms |
| Persistencia antes de conectar | 300 ms |
| Tiempo mínimo online antes de desconectar | 2 s |
| Enfriamiento después de conectar | 1.5 s |
| Cambios simultáneos | 1 CPU por operación |

La implementación deberá comprobar que CPU0 y CPU1 pueden mantenerse online de forma segura y que el kernel / plataforma soporta esta restricción. No se debe asumir que la topología del dispositivo garantiza por sí sola esa política.

## 3. Medición de carga

Se propone calcular la utilización por CPU mediante diferencias de tiempo ocupado y tiempo total:

```text
utilizacion_cpu = 100 * (delta_wall - delta_idle) / delta_wall
```

La carga agregada se define como la suma de utilización de las CPU online:

```text
carga_total = suma(utilizacion_cpu[i]) para cada CPU online
```

Ejemplo: dos CPU al 75 % representan una carga agregada de 150 %.

La decisión utilizará un promedio móvil de 500 ms. Deben descartarse muestras inválidas (delta_wall cero, delta_idle mayor que delta_wall, CPU recién online sin línea base válida). Los umbrales se expresan en puntos porcentuales agregados, no en porcentaje de una sola CPU.

## 4. Conexión de CPU

| Estado actual | Condición sobre promedio móvil | Acción |
|---|---:|---|
| 2 CPU online | carga total ≥ 140 % durante ≥ 300 ms | Solicitar CPU2 |
| 3 CPU online | carga total ≥ 210 % durante ≥ 300 ms | Solicitar CPU3 |
| 4 CPU online | — | Mantener máximo |

Tras cada conexión se aplicará un enfriamiento de 1.5 s antes de evaluar otra conexión. Solo se permitirá una operación de hotplug a la vez. La operación debe verificar estado online/offline, límites configurados y resultado de `cpu_up()`.

## 5. Desconexión de CPU

| Estado actual | Condición sobre promedio móvil | Acción |
|---|---:|---|
| 4 CPU online | carga total ≤ 90 % durante ≥ 1.5 s | Solicitar desconexión CPU3 |
| 3 CPU online | carga total ≤ 65 % durante ≥ 1.5 s | Solicitar desconexión CPU2 |
| 2 CPU online | cualquier carga | No desconectar |

Reglas:

- Nunca bajar de dos CPU online.
- No desconectar una CPU antes de que cumpla el tiempo mínimo online de 2 s.
- No desconectar durante el enfriamiento posterior a una conexión.
- Desconectar una CPU por operación.
- Verificar el estado de la CPU y el resultado de `cpu_down()`.
- Si la desconexión falla, registrar el error y aplicar un periodo de espera antes de reintentar.

## 6. Histéresis y seguridad

Los umbrales de conexión son deliberadamente mayores que los umbrales de desconexión. La persistencia temporal evita reaccionar a picos aislados.

La implementación final debe contemplar:

- sincronización para impedir operaciones concurrentes;
- inicialización y reinicialización de contadores al conectar una CPU;
- manejo de CPU suspend/resume;
- manejo de fallos de `cpu_up()` y `cpu_down()`;
- límites de temperatura y mecanismos de thermal throttling existentes;
- no interferir con cpufreq, cpuidle ni callbacks de energía;
- registro limitado para no generar excesivo I/O o ruido en kernel log.

La protección térmica del kernel debe tener prioridad sobre esta política. No se debe crear un mecanismo que impida al subsistema térmico reducir el rendimiento.

## 7. Relación con cpufreq

En la primera iteración se conservará el gobernador cpufreq `interactive` y sus valores originales. Hotplug y frecuencia son subsistemas distintos:

- cpufreq ajusta la frecuencia de las CPU activas;
- hotplug ajusta la cantidad de CPU online.

No modificar ambos a la vez durante la primera ronda de pruebas. Primero validar el hotplug con cpufreq sin cambios; después evaluar ajustes de frecuencia en una fase independiente.

## 8. Pseudocódigo conceptual

```c
every_100ms() {
    sample = read_per_cpu_utilization();
    if (!sample_is_valid(sample))
        return;

    total = moving_average(sum_online_cpu_load(sample), 500);

    if (hotplug_operation_in_progress())
        return;

    if (cooldown_active())
        return;

    if (online_cpus == 2 &&
        total >= 140 &&
        condition_persisted_for(300)) {
        request_cpu_up(2);
        return;
    }

    if (online_cpus == 3 &&
        total >= 210 &&
        condition_persisted_for(300)) {
        request_cpu_up(3);
        return;
    }

    if (online_cpus == 4 &&
        total <= 90 &&
        condition_persisted_for(1500) &&
        cpu_online_time(3) >= 2000) {
        request_cpu_down(3);
        return;
    }

    if (online_cpus == 3 &&
        total <= 65 &&
        condition_persisted_for(1500) &&
        cpu_online_time(2) >= 2000) {
        request_cpu_down(2);
        return;
    }
}
```

Este pseudocódigo describe la política, no es código listo para compilar. La implementación deberá usar APIs y mecanismos de sincronización disponibles en el kernel 3.10 objetivo.

## 9. Plan de validación

| Prueba | Resultado esperado |
|---|---|
| Reposo prolongado | 2 CPU online, sin ciclos repetitivos |
| Navegación ligera | Respuesta fluida, sin hotplug excesivo |
| Multitarea | CPU2 se conecta ante demanda sostenida |
| Carga alta | CPU3 se conecta ante demanda sostenida |
| Fin de carga | Regreso gradual a 2 CPU |
| Uso prolongado | Sin bloqueos, reinicios ni errores de hotplug |
| Temperatura elevada | Thermal framework conserva prioridad |

Registrar como mínimo: CPU online, utilización por CPU, frecuencia, temperatura disponible, errores de hotplug, duración de tareas y consumo cuando sea posible medirlo.

## 10. Criterios de aceptación

La política no se considerará lista hasta demostrar en el dispositivo:

1. Respeto del mínimo de dos CPU online.
2. Conexión y desconexión correctas de CPU2 y CPU3.
3. Ausencia de oscilaciones rápidas.
4. Ausencia de bloqueos, kernel panics y fallos de suspensión/reanudación.
5. Mejoría o neutralidad en autonomía sin degradación perceptible de fluidez.
6. Reversión sencilla a la configuración original.

## 11. Estado y siguientes pasos

1. Recuperar o identificar una fuente 3.10.103 compatible y legalmente utilizable.
2. Comparar la fuente con el kernel instalado y el árbol de dispositivo.
3. Identificar las APIs de hotplug, cpufreq, thermal y suspend/resume.
4. Implementar la política detrás de una opción de configuración, manteniendo una ruta de reversión.
5. Compilar y validar antes de cualquier instalación en el dispositivo.

**Importante:** no se ha modificado ni flasheado ningún kernel. Balanced v1.0 es una especificación preliminar pendiente de auditoría de la fuente y pruebas en hardware.
