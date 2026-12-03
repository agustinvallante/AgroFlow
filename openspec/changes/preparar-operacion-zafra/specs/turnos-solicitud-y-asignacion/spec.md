## ADDED Requirements

### Requirement: Recepción continua durante la zafra

El MVP SHALL ofrecer franjas a lo largo de las 24 horas de cada día de zafra en
la zona del ingenio, con cupo por franja y excepciones operativas autorizadas.
SHALL renovar el horizonte de franjas sin reiniciar la API y MUST preservar
las reservas al generar ventanas nuevas o repetir la generación.

#### Scenario: Capacidad después de medianoche

- **GIVEN** una solicitud elegible para un ingenio que recibe caña antes y después de la medianoche local
- **WHEN** se agota la última franja del día y existe una primera franja del día siguiente con cupo
- **THEN** el backend asigna la próxima franja compatible con su fecha local correcta
- **AND** los turnos en curso conservan su estado e identidad al cambiar de día

#### Scenario: Generación repetida durante la operación

- **GIVEN** ventanas ya persistidas y turnos asignados
- **WHEN** dos ejecuciones del generador intentan renovar el horizonte
- **THEN** cada franja existe una sola vez y las reservas conservan sus cupos
