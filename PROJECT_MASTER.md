# KBC Personal Hub — Master Control
Registro 003 | 2026-12-09

Objetivo: PWA personal bilingüe para iPhone, iPad y Windows, con Smart Notes AI y English Academy Web, autenticación e infraestructura compartidas y datos separados. Presupuesto objetivo USD 0/mes; no introducir servicios de pago sin autorización. No modificar proyectos ajenos.

## Fases y aceptación
| Fase | Responsable | Dependencias | Aceptación |
|---|---|---|---|
| F00 Dirección | 00 Master Control | Ninguna | Plan versionado y responsables definidos |
| F01 Infraestructura | 01 Infrastructure & Deployment | F00 | Backup independiente restaurado, entorno de desarrollo probado, producción intacta |
| F02 Datos y seguridad | 06 Database & Security | F01 | Auth, RLS, aislamiento, recuperación de datos probados |
| F03 UI y PWA | 02 UI/UX & Frontend | F01, F02 | Navegación bilingüe, responsive, WCAG AA, instalación y offline probados |
| F04 Motores IA | 03 AI Engine & API | F01, F02 | Transcripción, análisis, TTS, límites de costo y monitor probados con métricas reales |
| F05 Smart Notes | 04 Smart Notes AI | F02, F03, F04 | Captura, transcripción, organización, búsqueda, tareas, reportes, adjuntos, sincronización y exportación verificadas |
| F06 English Academy | 05 English Academy Web | F02, F03, F04, ZIP original | Matriz de funcionalidades originales, migración sin pérdidas no documentadas, aprendizaje A2-B2 y pruebas de progreso |
| F07 QA integral | 07 QA & Release Control | F05, F06 | Pruebas de seguridad, regresión, dispositivos, costo, sincronización y recuperación aprobadas |
| F08 Release | 01 + 07, aprobación 00 | F07 | Publicación validada, monitoreo y rollback preparados |

## Control
main: producción; backup/schedule-v1-2026-12-09: referencia histórica; develop: integración. Ramas por tarea, revisión previa a merge. No modificar main sin aceptación y autorización. No incluir secretos ni información personal en el repositorio público. Actualizar PROJECT_STATUS.md y CHANGELOG.md por fase. Evidencias en TEST_REPORT.md. Instrucciones completas del proyecto conservadas en Master Control; este documento establece el plan de ejecución, no reduce el alcance.
