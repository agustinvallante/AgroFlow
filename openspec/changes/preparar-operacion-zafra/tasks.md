## 1. Alcance y primer incremento del MVP

- [ ] Acordar con recepción las franjas nocturnas, interrupciones, cupos por ingenio y parámetros abiertos de `OD-004`.
- [ ] Actualizar el contrato de agenda, reserva y contingencia con las decisiones aprobadas.
- [ ] Implementar generación continua de franjas y pruebas de medianoche, interrupción, concurrencia y reinicio.
- [ ] Verificar que el operador puede trabajar desde la interfaz autenticada con el bot fuera de servicio.

## 2. Piloto

- [ ] Validar el perfil seguro y el proveedor PostgreSQL con migraciones, restauración y aislamiento.
- [ ] Integrar el canal oficial con recepción persistida y reprocesamiento idempotente.
- [ ] Probar avisos tardíos, duplicados y fuera de orden, confirmaciones vencidas y reinicio tras la reserva.
- [ ] Acordar e inspeccionar el guion de contingencia y ensayar conciliación en báscula.
- [ ] Registrar versión, responsables, horario, resultados y límites del piloto.

## 3. Operación de zafra

- [ ] Acordar objetivos medibles de servicio y recuperación más cobertura de guardia.
- [ ] Ensayar degradación del canal, caída de réplica, conmutación de base, despliegue y restauración bajo carga.
- [ ] Resolver y ensayar el modo local de continuidad digital si el ingenio lo necesita.
