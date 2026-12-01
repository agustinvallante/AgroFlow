# Preparar la operación de zafra

## Why

El ingenio objetivo recibe camiones día y noche durante toda la zafra. Hay que
mantener la agenda después de medianoche, recibir avisos demorados por falta
de cobertura y sostener la recepción si cae el canal o la conexión en planta.

## What Changes

- Definir el comportamiento propuesto del calendario continuo de recepción
  y la reposición de franjas futuras.
- Definir el tratamiento propuesto de mensajes demorados y confirmaciones
  vencidas, con trazabilidad de fechas y protección de turnos y cupos.
- Definir la operación de contingencia en báscula y la conciliación al recuperar
  conexión. Establecer evidencia separada para el piloto y para operar 24/7.

## Impact

Afecta solicitud y asignación, canal conversacional y plataforma. El
[plan del MVP](../../../docs/planning/mvp-piloto-y-operacion-zafra.md) prioriza
dependencias y entregas. Este cambio registra una propuesta de comportamiento
y trabajo pendiente. El contrato HTTP, la implementación, las pruebas de
aceptación y la puesta en operación se completan en los incrementos de
[tareas](tasks.md). El recorrido académico de LocalDemo se mantiene como
referencia independiente del canal comercial.
