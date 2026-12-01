## ADDED Requirements

### Requirement: Continuidad y conciliación en báscula

El piloto SHALL permitir el trabajo de recepción con la API disponible aunque
el canal de WhatsApp o el modelo fallen. Ante la pérdida de acceso a la API,
la báscula SHALL disponer de un procedimiento local que distinga la última
lista conocida de los ingresos provisionales y permita conciliarlos al
regresar la conexión. ZafraFlow MUST tratar cada conciliación una sola vez
y derivar a revisión los conflictos con el estado vigente.

#### Scenario: Canal fuera de servicio con API disponible

- **GIVEN** que el bot no responde y la API está disponible
- **WHEN** un operador autorizado registra un ingreso desde la interfaz interna
- **THEN** la mutación se valida y persiste con las reglas y permisos vigentes

#### Scenario: Corte de Internet durante un ingreso

- **GIVEN** que la báscula perdió acceso a la API y registra un ingreso provisional con un identificador local
- **WHEN** vuelve la conexión y el supervisor concilia ese registro
- **THEN** conserva la hora y el responsable del ingreso y la hora de conciliación
- **AND** cualquier conflicto se marca para revisión sin comprometer otro cupo ni alterar silenciosamente un turno confirmado
