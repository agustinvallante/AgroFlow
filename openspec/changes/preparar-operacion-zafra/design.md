# Diseño para el piloto y la operación de zafra

## Calendario y capacidad

En zafra, la configuración regular cubre todos los días y horas. Usar zona
IANA del ingenio para generar franjas y presentar fechas operativas. Persistir
instantes en UTC. La fecha del listado sigue el día local y un turno operativo
que cruza la medianoche conserva su identidad y permite continuar su ciclo.

El equipo debe acordar el horizonte con Operaciones. Generar las franjas con
anticipación mediante un proceso repetible que pueda ejecutarse sin reiniciar
la API. La generación concurrente o repetida conserva reservas y cupos
existentes mediante una identidad única por ingenio e inicio de ventana.
Alertar antes de agotar el horizonte. Mantener duración y cupo por ingenio en
su configuración inicial. Acordar cuándo empieza y termina la zafra, qué
calendario aplica fuera de ella, límites de anticipación y qué hacer si una
franja quedó atrás.

Lluvia, rotura o limpieza se registran como excepciones con autoridad, alcance
e intervalo y se tratan según
[Interrupciones operativas](../../specs/interrupciones-operativas/spec.md).
En el piloto, si el flujo de reprogramación aún no está homologado, el
procedimiento de contingencia debe impedir nuevas confirmaciones sobre cupos
afectados y derivar el tratamiento de reservas existentes al responsable de
recepción. Para producción, probar reprogramación por estado y avisos antes
de activar la automatización.

## Canal oficial y recuperación

Propuesta para el piloto: WhatsApp Cloud API, entrada por webhook firmado y
worker .NET con trabajo persistido en PostgreSQL. La misma API conserva las
reglas de asignación para dashboard y canal. Reusar la deduplicación, el
historial y la intención de respuesta de LocalDemo. El cambio de transporte
incluye la vinculación autorizada del identificador de WhatsApp y los
contratos del perfil comercial; n8n/Evolution de LocalDemo se mantienen
disponibles para el entorno académico.

Validar la firma, resolver el ingenio, persistir el mensaje y el trabajo
pendiente de forma atómica, y recién entonces confirmar la recepción HTTP.
Reusar una clave de operación estable en cada reintento. La reserva y el
resultado persistido se recuperan juntos para que un reinicio posterior al
alta devuelva el mismo turno. El trabajo de salida registra su intención antes
de enviar. Distinguir enviado o aceptado, entregado y fallido según el
proveedor; ante un resultado incierto conciliar o derivar y evitar reenvíos
automáticos a ciegas. Permitir concurrencia entre conversaciones y una
mutación en curso por conversación; backend y base protegen además la
competencia entre canales y camioneros por el último cupo.

Distinguir estas marcas horarias en UTC, presentadas en hora local del ingenio.

| Marca | Fuente y propósito |
| --- | --- |
| Marca del proveedor | Campo informado en el webhook. Conservar su procedencia para diagnóstico. |
| Recepción persistida | Reloj del backend al aceptar el mensaje. Sirve para trazabilidad. El desempate usa la recepción de la solicitud completa registrada por el backend, conforme al contrato de turnos. |
| Hora del hecho | Hora declarada por el transportista o verificada por recepción, con su fuente. Si falta o hay conflicto, pedir aclaración o derivar a revisión según el caso. |
| Aplicación | Reloj del backend al confirmar una mutación. Sirve para auditar qué estado se aplicó y cuándo. |

Si el teléfono pierde señal, ZafraFlow sólo puede observar el mensaje cuando lo
recibe. Una hora del hecho declarada debe conservar su naturaleza y pasar
validaciones acordadas. Para solicitudes y confirmaciones, validar vigencia
del borrador asociado y disponibilidad actual; evitar confirmar sobre una
franja vencida. Para salida o llegada, validar la identidad, el turno y la
transición actual. Un aviso antiguo puede enriquecer el historial, sin
retroceder el estado, reabrir un turno cerrado ni acreditar un ingreso que
requiera verificación de balanza. La llegada por chat se adapta a los permisos
y al procedimiento del ingenio.

## Contingencia en báscula

Si cae WhatsApp o el modelo y la API está sana, la báscula trabaja desde la
interfaz con la misma autoridad transaccional. Si se corta la conexión a la
API, usar la última lista operativa disponible con hora de actualización
visible y el medio local aprobado por el ingenio. Registrar como mínimo
patente, referencia del turno si existe, hora del hecho, actor y motivo.
Usar una referencia única para cada ingreso provisional. Ante una discrepancia
o una patente sin reserva comprobable, aplicar el protocolo autorizado por
Operaciones; el registro provisional no representa un turno confirmado.

Al volver, un supervisor coteja los registros con el estado vigente y
reconcilia cada entrada de manera idempotente. Una discrepancia de patente,
estado o cupo pasa a revisión con motivo y responsable. Conservar la hora
real declarada o verificada y la de carga en API. Si se requiere confirmar
reservas digitalmente durante un corte total, hay que acordar antes la
autoridad de los cupos y cómo se evita la escritura concurrente desde la nube.
El piloto usa la contingencia aquí definida mientras se valida esa necesidad.

## Decisiones por cerrar antes de implementar

- `OD-004/012`. Parámetros por ingenio, horizonte, política fuera de zafra,
  puntualidad, métricas y señalización de antigüedad de vistas.
- `OD-005/006/008/010`. Tolerancias temporales, caducidad de borradores,
  identidad del canal oficial, política de revisión, reintento y entrega.
- `OD-007/009/011`. Autoridad y responsable en báscula, alcance de datos
  locales, retención, objetivos de recuperación y servicios cubiertos.
- `OD-014`. Entorno y restauración de PostgreSQL para el primer cliente,
  siguiendo [ADR-006](../../../docs/architecture/decisions/ADR-006-sqlite-para-persistencia-del-mvp.md).
