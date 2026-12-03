# Plan del MVP, piloto y operación de zafra

- Fecha: 2026-12-01.
- Base revisada: [main `4c623e8`](https://github.com/agustinvallante/AgroFlow/tree/4c623e8b11aa3b2b4d5c3d40d45bab7be376a47d).
- Estado: planificación. El [cambio OpenSpec](../../openspec/changes/preparar-operacion-zafra/proposal.md) describe el comportamiento propuesto para revisión, contrato e implementación.

## Condiciones de la operación

El ingenio objetivo recibe caña las 24 horas, todos los días de zafra, incluida
la madrugada. Los relevos del personal y la medianoche cambian el turno de
trabajo o la fecha del registro. Los camiones siguen circulando y las ventanas
se reparten a lo largo del día para regular balanza, canchón y descarga. Se
contemplan turnos rotativos de ocho horas y cosecha nocturna como condiciones
de la operación; los equipos, horarios de relevo y reglas de cupo se confirman
con cada ingenio. Si la planta maneja cupos por cañero o frente de cosecha,
registrar esa política en el relevamiento antes de incorporarla a la asignación.

La llegada regular de caña sostiene el proceso industrial y reduce la necesidad
de paradas costosas. En los ingenios que usan bagazo para sus calderas, ese
abastecimiento también está relacionado con la generación de vapor y energía.
La demora desde el corte afecta la calidad y el valor de la materia prima.
Se toma **moler idealmente dentro de las 24 horas del corte** como objetivo
operativo a validar con el ingenio, sin usarlo como umbral automático de
rechazo. Para medir corte a molienda hace falta la hora real de molienda desde
el ingenio. El estado `FINALIZADO` del turno acredita el cierre de la descarga
en el sistema. [Cogeneración en ingenios tucumanos, EEAOC](https://publicaciones.eeaoc.gob.ar/index.php/riat/article/download/323/267/770) ·
[Estudio de demoras entre corte y recepción](https://www.scielo.org.mx/scielo.php?lng=en&pid=S1405-31952011000700008&script=sci_abstract)

El calendario regular de zafra es continuo. Lluvias intensas que detienen la
cosecha, averías graves y limpiezas programadas son ejemplos de excepciones a
registrar con alcance e intervalo. El tratamiento de turnos afectados sigue
[Interrupciones operativas](../../openspec/specs/interrupciones-operativas/spec.md)
y debe probarse antes de automatizar reprogramaciones. Una guardia que cambia
de personal no es una interrupción.

## Etapas de entrega

| Etapa | Alcance y condición de salida |
| --- | --- |
| MVP integrado | Completar las puertas de [aceptación](../product/mvp-acceptance.md) sobre el perfil protegido. Probar calendario continuo, reserva, estados y cancelación, cupos, contingencia y mensajes demorados con datos de prueba. La demo sigue disponible como referencia. |
| Piloto con un ingenio | Una recepción, operadores designados, transportistas y alcance acordados. PostgreSQL, acceso por rol e ingenio, WhatsApp oficial para el recorrido incluido y contingencia ensayada antes de operar con datos reales. Puede acotarse el grupo de usuarios o el período de seguimiento sin convertir esa decisión en un cierre nocturno del calendario de zafra. |
| Operación 24/7 en zafra | El ingenio puede depender de ZafraFlow de día y de noche cuando se cumplan los objetivos medidos de disponibilidad, recuperación, carga y continuidad en báscula. Requiere redundancia y guardia acordadas. Un piloto con un solo host no acredita esta etapa. |

La demo preserva turnos, cupos, estados e historial de conversaciones. Su
calendario siembra franjas de 08:00 a 18:00 para hoy y mañana al iniciar.
Evolution aporta una marca horaria de proveedor y la API guarda la hora de
persistencia; hoy la salida del turno toma la hora de la transición.
[Seed actual](../../backend/AgroFlow.Data/Appointments/AppointmentsSeeder.cs) ·
[Transición de turnos](../../backend/AgroFlow.Data/Appointments/EfAppointmentStore.cs) ·
[Diseño de conversaciones existente](../../openspec/changes/persistir-conversaciones-whatsapp/design.md)

## Plan priorizado

Los responsables se indican por área. Refinar las issues existentes según
[la hoja de ruta](implementation-roadmap.md) y acordar sus contratos antes de
implementar. `P0` identifica lo que desbloquea el primer recorrido integrado.
`P1` bloquea el piloto con datos reales. `P2` bloquea la operación de zafra
con el sistema como dependencia de recepción.

| Prioridad | Trabajo y área | Dependencia o referencia | Evidencia para cerrar |
| --- | --- | --- | --- |
| P0 | **Perfil seguro y base de pruebas.** Backend e infraestructura actualizan a .NET 10 LTS, usan un perfil con identidad y permisos por ingenio y preparan PostgreSQL con migraciones propias para el piloto. Frontend integra el acceso interno. | `B02–B05`, `B07`, `F01`, [ADR-006](../architecture/decisions/ADR-006-sqlite-para-persistencia-del-mvp.md). Puede avanzar en paralelo con el contrato de calendario. | Arranque limpio, migración reproducible, aislamiento entre dos ingenios y restauración inicial probada. |
| P0 | **Calendario continuo y cupos.** Backend y QA incorporan franjas de madrugada, horizonte renovable, generación repetible y transacciones para cupos e idempotencia del alta. Frontend muestra franjas y excepciones autorizadas. | `OD-003/004/006/012`, `B25–B29`, `B33–B34`, `B39`, `F06–F08`. Acordar calendario y contrato antes de ampliar las rutas. | 23:30 → 00:00 sin hueco de cierre; generación y reinicio sin duplicados; último cupo disputado y cancelación comprobados. |
| P0 | **Continuidad por dashboard.** Backend y frontend completan alta, consulta, estados y cancelación para el operador; QA prueba la operación con el bot caído. | Perfil seguro y reserva transaccional. `B25–B29`, `B38`, `F02–F06`. | La báscula registra un ingreso y el operador sigue gestionando turnos con el bot desconectado. |
| P1 | **Canal oficial y mensajes demorados.** Integración y backend preparan un número de prueba de WhatsApp Cloud API, un webhook firmado, una cola persistente y un worker .NET. Reutilizan la deduplicación e intención de respuesta. Primer corte: solicitar, confirmar, consultar, informar salida y registrar o derivar la llegada según el rol. | `B30–B32`, `B36–B37`, `OD-006/008/010/011`. El alta del número puede abrirse en paralelo; las mutaciones esperan al contrato de turnos. | Confirmación demorada o vencida, mensajes de modo avión, llegada fuera de orden y reinicio tras reservar, sin reasignar cupos ya comprometidos. |
| P1 | **Contingencia en báscula.** Operaciones y QA acuerdan cuándo se activa, qué se puede hacer sin red, quién registra y cómo se concilia. Infraestructura verifica la conectividad de respaldo disponible. | Continuidad por dashboard, permisos y acuerdo con el ingenio. | Corte de Internet simulado, ingresos registrados con su hora y conciliación por supervisor sin duplicar ni revertir un turno. |
| P1 | **Preparar y aceptar el piloto.** Acordar alcance, horarios de soporte, picos, responsable de turno, retención de datos, criterios de interrupción y reversión. Probar carga y restauración en un ambiente separado. | Cerrar P0 y P1 anteriores. `B06`, `G10–G12`. Si el piloto exige seguir digitalmente durante un corte de planta, adelantar la capacidad local de P2. | Evidencia fechada con versión, responsables, carga observada, restauración, ejercicio de báscula y límites acordados por el ingenio. |
| P2 | **Alta disponibilidad y guardia de zafra.** Réplicas de API en dominios de falla separados, workers recuperables, PostgreSQL con conmutación, despliegue escalonado, alertas externas y guardia por turnos. | Picos medidos en piloto y objetivos acordados por recorrido. | Bajar una réplica en plena reserva, conmutar la base, desplegar y restaurar bajo carga. Registrar tiempos observados y confirmar que no quedaron reservas duplicadas ni mensajes aceptados sin estado. |
| P2 | **Continuidad local avanzada si la planta la exige.** Definir con el ingenio si necesita realizar ingresos o nuevas reservas digitales con toda conexión externa caída. Diseñar autoridad de cupos, almacenamiento, sincronización y reconciliación antes de activarlo. | Resultados de contingencia del piloto y requisito de negocio. | Ensayar corte, operación en el alcance autorizado y regreso de la conexión. Ninguna escritura en conflicto cambia un turno confirmado ni compromete un cupo dos veces. |

**Primer trabajo del equipo.** Acordar con Operaciones el contrato de franjas
de zafra y el guion de contingencia en báscula mientras se prepara el perfil
seguro con PostgreSQL. Con esa base, integrar una reserva de principio a fin
desde la interfaz y añadir el canal oficial al mismo caso de uso.

## Evidencia y decisiones del ingenio

- **Agenda y reservas.** Medir el pico nocturno y a los relevos. Registrar duración,
  cupo, horizonte, regla de ausencia o llegada tarde y tratamiento de
  interrupciones. La política vigente de prioridad usa la fecha de recepción
  de la solicitud registrada por el backend como desempate final.
- **Disponibilidad.** Medir disponibilidad de reserva y recepción por separado
  de la disponibilidad de WhatsApp. Acordar tiempos máximos de
  recuperación (RTO) y pérdida tolerable de datos (RPO) para caída de proceso,
  host o base. Probar conmutación y restauración por separado.
- **Mensajes.** Medir latencia de procesamiento, antigüedad del pendiente más
  viejo y casos que quedan para revisión. Validar con un teléfono real en modo
  avión. Mantener como evidencia la hora del proveedor, de persistencia, del
  hecho declarado o verificado y de aplicación, según corresponda.
- **Báscula.** Definir qué puede aceptar cada guardia desde una lista local,
  cuándo deriva un camión y con quién concilia al volver. La evidencia del
  ensayo conserva las diferencias y su resolución sin datos personales.

[Diseño de calendario, canal y contingencia](../../openspec/changes/preparar-operacion-zafra/design.md) ·
[Objetivos de disponibilidad, RTO y RPO](https://learn.microsoft.com/en-us/azure/well-architected/reliability/metrics) ·
[Webhooks y reentregas de Meta](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/overview/)
