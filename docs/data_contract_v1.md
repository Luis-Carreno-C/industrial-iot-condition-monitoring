# Industrial IoT — Telemetry Data Contract

**Versión:** 1.0  
**Fecha:** 2026-12-03  
**Estado:** especificación inicial de diseño; implementación y pruebas pendientes.  
**Naturaleza:** datos sintéticos de portafolio; no son datos operacionales ni límites certificados.

## 1. Propósito y alcance

El productor (simulador Python) entrega telemetría al consumidor (Databricks). El producto de datos permite monitorear tendencias, condiciones fuera de umbral, cobertura y calidad de mediciones de tres bombas centrífugas de pulpa. No constituye un modelo predictivo ni un diagnóstico de fallas.

- Formato físico: NDJSON (JSON Lines), UTF-8, un objeto JSON por línea, sin arreglo envolvente.
- Formato lógico: Long Format.
- Grano: una medición por sensor e instante de muestreo.
- Business Key: `(sensor_id, event_time)`; se supone una medición por sensor e instante.
- Timestamps: UTC, ISO 8601 con sufijo `Z`, precisión de segundos en el MVP.
- Frecuencia nominal: 60 segundos por sensor; periodo inicial: siete días, intervalo semiabierto `[start_time, end_time)`.
- Volumen nominal: 6 eventos/minuto, 360/hora, 8.640/día, 60.480 en siete días antes de omisiones, errores y duplicados.
- La ausencia de mediciones no demuestra que un equipo esté detenido.

## 2. Inventario de equipos y sensores

Cada bomba tiene dos sensores, uno de temperatura y uno de vibración.

| equipment_id | sensor_id | sensor_type | unit |
|---|---|---|---|
| PUMP-001 | TEMP-001 | temperature | C |
| PUMP-001 | VIB-001 | vibration | mm/s |
| PUMP-002 | TEMP-002 | temperature | C |
| PUMP-002 | VIB-002 | vibration | mm/s |
| PUMP-003 | TEMP-003 | temperature | C |
| PUMP-003 | VIB-003 | vibration | mm/s |

Temperatura: temperatura de rodamiento. Vibración: velocidad RMS previamente calculada por el dispositivo simulado; no se simula una señal de alta frecuencia.

## 3. Esquema del productor

| Campo | Tipo lógico Databricks | Tipo JSON | Nullable | Semántica |
|---|---|---|---|---|
| event_id | STRING | string | No | Identificador técnico estable del evento |
| equipment_id | STRING | string | No | Equipo reconocido |
| sensor_id | STRING | string | No | Sensor reconocido y globalmente único |
| sensor_type | STRING | string | No | temperature o vibration |
| event_time | TIMESTAMP | string | No | Instante de medición en UTC |
| value | DOUBLE | number | No | Valor finito en la unidad declarada |
| unit | STRING | string | No | C o mm/s, según sensor |
| sensor_status | STRING | string | No | Estado reportado por el productor: OK o ERROR (propuesta inicial) |
| schema_version | STRING | string | No | 1.0 |

Los campos obligatorios deben existir y no ser nulos. Los identificadores no pueden estar vacíos. Los registros defectuosos se generan intencionalmente para comprobar el contrato, no porque este permita dichos defectos.

### Ejemplo NDJSON

```jsonl
{"event_id":"EVT-000001","equipment_id":"PUMP-001","sensor_id":"TEMP-001","sensor_type":"temperature","event_time":"2026-12-01T08:00:00Z","value":62.3,"unit":"C","sensor_status":"OK","schema_version":"1.0"}
{"event_id":"EVT-000002","equipment_id":"PUMP-001","sensor_id":"VIB-001","sensor_type":"vibration","event_time":"2026-12-01T08:00:00Z","value":2.4,"unit":"mm/s","sensor_status":"OK","schema_version":"1.0"}
```

Los identificadores del ejemplo son ilustrativos. Propuesta para la implementación: UUID v5 con un namespace fijo del productor y la Business Key normalizada, para que los reintentos de una misma medición conserven su identidad. El simulador podrá inyectar identificadores distintos deliberadamente para probar duplicados lógicos. La Business Key sigue siendo la clave de deduplicación; reutilizar un `event_id` para claves distintas constituye un conflicto de identidad que debe quedar trazable y fuera de Silver válida.

## 4. Metadatos y responsabilidades por capa

- Landing (Volume): conserva los archivos originales; no sobrescribir archivos ya entregados.
- Bronze: conserva todos los registros recibidos, con `ingest_time` (TIMESTAMP UTC, momento de ingestión) y `source_file` (STRING, ruta de origen). Preservar registros no interpretables o campos rescatados para su inspección.
- Silver: mediciones tipadas, válidas y únicas por Business Key; deriva `quality_status` (VALID), `quality_reason` (nulo para filas válidas) y `condition_status`.
- Cuarentena: registros inválidos y contradictorios con motivos de calidad y metadatos de origen. Los duplicados equivalentes también deben ser contabilizables desde Bronze o mediante un registro de auditoría.
- Gold: indicadores de cobertura, frescura, calidad y condición derivados de Silver y, cuando corresponda, Bronze/cuarentena e inventario esperado de sensores.

`event_time` pertenece al productor; `ingest_time` al consumidor. Su diferencia mide la antigüedad del evento al ser ingerido, que en una carga histórica sintética no equivale a latencia real de red.

## 5. Reglas de calidad y condición

| Variable | Unidad | Dominio admisible (inclusive) | Banda habitual de generación | Warning desde | Critical desde |
|---|---|---|---|---|---|
| Temperatura | C | -20 a 150 | 45 a 65 | 75 | 85 |
| Vibración RMS | mm/s | 0 a 50 | 1 a 3 | 4,5 | 7 |

Supuestos de simulación, no especificaciones OEM o ISO. Para una medición válida: CRITICAL si alcanza el umbral crítico; WARNING si alcanza el umbral de advertencia sin alcanzar el crítico; NORMAL si no alcanza el umbral de advertencia (clasificación simplificada por umbral superior, no certificación de condición segura). La banda habitual de generación no equivale al dominio admisible.

Validaciones iniciales:

- Campos obligatorios no nulos; tipos y timestamp válidos; valor numérico finito.
- Equipo, sensor, tipo y unidad coinciden con el inventario.
- Valor dentro del dominio admisible; versión de esquema soportada.
- Propuesta: sensor_status en OK/ERROR; ERROR no certifica una lectura confiable, por lo que se envía a cuarentena con motivo SENSOR_ERROR. La ausencia de eventos se detecta por cobertura, no mediante filas ficticias con cero.
- Separar estado del sensor, calidad y condición operacional.

## 6. Política de deduplicación

Validar antes de deduplicar. Comparar la Business Key normalizada y el contenido semántico (equipo, tipo, valor, unidad, estado, versión); ignorar identificadores técnicos y metadatos de ingestión al decidir equivalencia.

| Caso | Acción |
|---|---|
| Registros válidos equivalentes | Conservar uno mediante orden determinista; contabilizar los duplicados |
| Registro válido y registro inválido con igual clave | Conservar el válido y enviar el inválido a cuarentena |
| Registros válidos contradictorios con igual clave | Cuarentena para todos los candidatos de la clave, exclusión de Silver válida y KPIs de condición hasta resolver |

La política también aplica a conflictos descubiertos en archivos o ejecuciones posteriores. Si la clave ya estaba en Silver, debe retirarse o marcarse como no consumible y recalcular los KPIs afectados. Los conflictos permanecen abiertos hasta una resolución explícita; un reintento no los resuelve por sí mismo. No se elige automáticamente el valor mayor, menor o último recibido.

Propuesta de desempate entre equivalentes: `ingest_time`, `source_file`, `event_id` en orden ascendente, preservando el primer representante conocido. El mecanismo exacto de persistencia y reconciliación se definirá en la fase 3. Auto Loader/checkpoint controla progreso de archivos; la lógica de Silver controla identidad de mediciones.

## 7. Pruebas de aceptación (pendientes)

| Caso | Entrada ilustrativa | Resultado esperado |
|---|---|---|
| Normal | 62,3 C | Una medición válida NORMAL |
| Límite warning | 75 C | Válida WARNING |
| Límite crítico | 85 C | Válida CRITICAL |
| Crítico admisible | 95 C | Válida CRITICAL |
| Límite admisible | 150 C | Válida CRITICAL |
| Fuera de dominio | 999 C | Cuarentena |
| Nulo | value: null | Cuarentena |
| Unidad/sensor incorrecto | temperatura en mm/s, sensor desconocido | Cuarentena |
| Duplicado equivalente | 62,3 C dos veces, misma clave | Una medición válida y duplicado contabilizado |
| Válido e inválido | 62,3 y 999 C, misma clave | Una válida y una en cuarentena |
| Conflicto | 62,3 y 95 C, misma clave | Ambos en cuarentena, ninguna medición válida para esa clave |
| Conflicto tardío | 95 C llega después de publicar 62,3 C | Retirar clave de Silver válida y actualizar indicadores |
| Conflicto de identidad (caso propuesto) | Dos registros por lo demás válidos con el mismo `event_id` y dos Business Keys distintas | Excluir ambos registros de Silver válida y conservar en cuarentena el `event_id`, ambas claves, el motivo y los metadatos de origen para trazabilidad |
| Ausencia | Falta una medición programada | Brecha de cobertura; no imputar cero |
| Reintento | Reprocesar los mismos archivos o eventos | Mismo resultado lógico, sin multiplicar mediciones ni cuarentena lógica |

Criterio general: conciliar registros de Bronze con sus disposiciones (válidos canónicos, duplicados equivalentes, inválidos o contradictorios), sin pérdidas silenciosas ni doble conteo de disposiciones. Definir métricas y conciliación detallada en la fase 3. Cobertura y frescura usarán una ventana de evaluación explícita y el calendario esperado por sensor; los conflictos se reflejarán en KPIs de calidad.

## 8. Versionado y límites

`schema_version` identifica el contrato del productor. Cambios de campos obligatorios, significado, tipos o identidad requieren revisión de compatibilidad y una nueva versión según su impacto. Incorporar otro sensor con el esquema existente requiere actualizar el inventario y sus reglas, no necesariamente cambiar el esquema.

Decisiones aprobadas para el MVP: tres bombas centrífugas de pulpa con dos sensores por bomba, Long Format, NDJSON en UTF-8, muestreo cada 60 segundos por sensor durante siete días y 60.480 mediciones nominales antes de defectos. Se aprueban los timestamps UTC, la Business Key compuesta `(sensor_id, event_time)`, la validación previa a la deduplicación y la política de la sección 6 para registros equivalentes, inválidos y contradictorios.

Propuestas pendientes de validación y revisión: UUID v5, el valor de su namespace, la serialización exacta de la Business Key, los dominios físicos de validación, los umbrales operacionales, el manejo de `sensor_status` y el desempate entre equivalentes. No se han ejecutado pruebas ni confirmado Volumes/Auto Loader en la cuenta concreta.
