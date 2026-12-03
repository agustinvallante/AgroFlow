# ZafraFlow

[![CI](https://github.com/agustinvallante/ZafraFlow/actions/workflows/ci.yml/badge.svg)](https://github.com/agustinvallante/ZafraFlow/actions/workflows/ci.yml)

Proyecto académico de **Administración de Sistemas** para coordinar turnos y operaciones logísticas de la zafra azucarera. El objetivo es construir una aplicación funcional con una API .NET, un frontend web y una integración controlada con WhatsApp mediante n8n. El prototipo visual es material de referencia y no constituye una implementación ni una fuente normativa.

## Organización del repositorio

```text
ZafraFlow/
|- openspec/   Especificaciones normativas y cambios propuestos
|- docs/       Producto, arquitectura, contratos y guías
|- backend/    API y persistencia
|- frontend/   Aplicación web
|- chatbot/    Workflow de WhatsApp/n8n
`- infra/      Compose y muestra de entorno para la demo local
```

OpenSpec no reemplaza las carpetas de código. `backend/` y `frontend/` permanecen separados para que cada equipo trabaje con claridad, mientras `openspec/specs/` define el comportamiento común que ambos deben respetar.

## Organización del trabajo

El código y las issues viven en este monorepo. La planificación por área se sigue en [ZafraFlow — Backend](https://github.com/users/agustinvallante/projects/2) y [ZafraFlow — Frontend](https://github.com/users/agustinvallante/projects/1). Las issues del MVP parten del código integrado. Antes de ampliar rutas o consumidores, consultar [B00](https://github.com/agustinvallante/ZafraFlow/issues/7), las decisiones pendientes, OpenSpec y OpenAPI.

## Fuente de verdad

La jerarquía documental del proyecto es:

1. [`openspec/specs/`](openspec/specs/) para comportamiento y criterios verificables.
2. [`docs/contracts/`](docs/contracts/) para contratos técnicos compartidos.
3. [`docs/architecture/decisions/`](docs/architecture/decisions/) para decisiones y sus motivos.
4. [`docs/`](docs/) para contexto, diseño, planificación y guías.
5. Los README de cada componente para instalación y operación local.

Los documentos académicos originales son fuentes históricas. Una vez incorporado un requisito a OpenSpec, la especificación versionada es la referencia vigente.

## Cómo empezar

- Leer la [guía de incorporación](docs/onboarding/getting-started.md).
- Ejecutar la [demo local integrada](docs/development/local-demo.md) y consultar el [componente chatbot](chatbot/README.md).
- Probar el [mapa simulado de presentación](docs/development/mapa-simulado-presentacion.md) con datos ficticios cargados manualmente.
- Consultar la [visión y alcance del MVP](docs/product/vision-and-scope.md).
- Usar la [guía de aceptación del MVP](docs/product/mvp-acceptance.md) para saber qué resultado es suficiente y qué evidencia conservar.
- Leer la [replanificación tras la demo](docs/planning/mvp-replan-2026-09-29.md) y la [hoja de ruta](docs/planning/implementation-roadmap.md) para distinguir lo integrado de lo pendiente.
- Consultar el [plan priorizado del MVP, piloto y operación de zafra](docs/planning/mvp-piloto-y-operacion-zafra.md), con calendario continuo, mensajes demorados y contingencia en báscula.
- Revisar el [catálogo de casos de uso](docs/product/use-case-catalog.md).
- Consultar la [matriz de 61 reglas de negocio](docs/product/business-rules.md).
- Leer las [políticas operativas del MVP](docs/architecture/decisions/ADR-004-politicas-operativas-del-mvp.md) y distinguirlas de los detalles todavía abiertos.
- Aplicar la [decisión React/Vite](docs/architecture/decisions/ADR-005-continuidad-react-vite-para-el-mvp.md) para el frontend del MVP.
- Aplicar la [decisión SQLite](docs/architecture/decisions/ADR-006-sqlite-para-persistencia-del-mvp.md) para el MVP; WAL queda condicionado a pruebas.
- Resolver las [decisiones abiertas](docs/planning/open-decisions.md) antes de implementar los puntos bloqueados.
- Leer el [flujo de trabajo del equipo](docs/development/team-workflow.md).
- Antes de cambiar comportamiento, crear un cambio en `openspec/changes/`.

## Estado técnico

- El backend parte de una copia independiente de [ICS2026-backend](https://github.com/agustinvallante/ICS2026-backend), commit `dc40f7cfa515a1425f8709c73ae917e9c004266a`.
- El frontend React/Vite importado desde [AgroFlow-Dashboard](https://github.com/GabrielBurieque/AgroFlow-Dashboard) está en `frontend/`. La cola, los camiones en curso, los transportistas y las conversaciones usan la API de ZafraFlow. El [mapa de presentación](docs/development/mapa-simulado-presentacion.md) usa las fincas y los turnos activos de la API para simular viajes en el navegador. Las demás secciones sin endpoint conservan su diseño, sin datos. La arquitectura se registra en [ADR-005](docs/architecture/decisions/ADR-005-continuidad-react-vite-para-el-mvp.md).
- La solución backend `AgroFlow.sln` conserva `LocalDemo` y habilita en el perfil MVP el login interno y las dos lecturas de turnos con SQLite, Identity y ámbito por ingenio. Consultar el [arranque del backend](backend/README.md#probar-las-lecturas-internas-del-mvp).
- Los contratos HTTP distinguen ambos perfiles. El contrato MVP documenta el listado paginado y el detalle autenticado. [Contratos compartidos](docs/contracts/README.md)
- Las instalaciones actuales usan identificadores técnicos como `AgroFlow.sln`, `AGROFLOW_API_URL`, `X-AgroFlow-*` y los volúmenes de Docker documentados en la [guía de LocalDemo](docs/development/local-demo.md). Se conservan para que las configuraciones y los datos existentes sigan siendo utilizables.
- Si ya existe una SQLite de la demo anterior, aplicar la [transición con respaldo y selección explícita](docs/development/local-demo-runbook.md#actualización-desde-la-demo-anterior-sin-perder-turnos) antes de iniciar la API renombrada; Git no mueve esos archivos ignorados.

## Seguridad

No se deben versionar claves, credenciales ni datos personales. La clave JWT debe configurarse mediante variables de entorno o secretos de usuario de .NET.
