## ADDED Requirements

### Requirement: Procesamiento seguro de mensajes demorados

En el canal del piloto, ZafraFlow SHALL conservar la marca de tiempo del
proveedor cuando exista, la recepción persistida y la hora de aplicación.
SHALL distinguir la hora del hecho declarada o verificada de las marcas del
canal. MUST persistir el trabajo antes de aceptar el webhook y aplicar como
máximo una vez la misma operación, incluso tras reentregas o reinicios.

#### Scenario: Confirmación recibida tarde

- **GIVEN** una confirmación de un borrador vencido o de una propuesta cuya franja ya no está disponible
- **WHEN** el canal entrega el mensaje después de la demora
- **THEN** ZafraFlow no confirma ese borrador y solicita confirmar una nueva propuesta según el cupo vigente

#### Scenario: Aviso fuera de orden

- **GIVEN** un turno cuyo estado registrado ya es posterior al de un aviso demorado
- **WHEN** el aviso se valida y se asocia al turno original
- **THEN** ZafraFlow conserva el hecho y su proveniencia en el historial sin revertir el estado vigente

#### Scenario: Reinicio tras confirmar una reserva

- **GIVEN** una reserva ya persistida cuyo trabajo de respuesta sigue pendiente
- **WHEN** el worker reinicia o el canal reenvía el mismo mensaje
- **THEN** ZafraFlow recupera el resultado original sin consumir otro cupo ni crear otro turno
