# Tareas y dependencias
| ID | Responsable | Estado | Evidencia / salida |
|---|---|---|---|
| INF-01 | 01 | Verificada | Repositorio, main, deployment y árbol consultados |
| INF-02 | 01 | Verificada | Rama backup existente, archivo recuperado idéntico |
| INF-03 | 01 | Verificada | develop existente, base original |
| INF-04 | 01 | Bloqueada | Copia Git independiente y prueba de recuperación funcional |
| INF-05 | 01 | Pendiente | Confirmar plan, acceso, settings y flujo Preview sin modificar producción |
| INF-06 | 01 + 06 | Pendiente | Inventario de datos e integraciones, exportación segura, revisión de seguridad |
| DB-01 | 06 | Pendiente INF-04/05 | Diseño Auth/RLS, migraciones, pruebas |
| UI-01 | 02 | Pendiente DB-01 | Shell y PWA |
| AI-01 | 03 | Pendiente DB-01 | Registro de modelos, pruebas y límites |
| NOTES-01 | 04 | Pendiente UI-01/AI-01 | Módulo Smart Notes |
| ENG-00 | 05 | Bloqueada por ZIP | Inventario de funciones existentes |
| ENG-01 | 05 | Pendiente ENG-00/UI-01/AI-01 | Migración English Academy |
| QA-01 | 07 | Pendiente módulos | Pruebas integrales |
| REL-01 | 01+07 | Bloqueada QA-01 | Release autorizado por 00 |

## AI-01 — criterios añadidos por aprobación del propietario (2026-12-09)
- [ ] AI-01a: validar catálogo, modalidades, costos totales y privacidad para las ocho rutas auto; OpenRouter principal, Groq alternativo gratuito.
- [ ] AI-01b: adaptar motor existente, persistir configuración, autenticar endpoints y aplicar cuota atómica global 50 solicitudes/día, incluidos reintentos/fallback; bloquear cualquier costo.
- [ ] AI-01c: integrar monitor y probar límites concurrentes, rechazo de modelos de pago, falta de candidatos, fallos de proveedor, PDF/audio/visión y métricas reales.
- [ ] AI-01d: configurar credenciales únicamente en servidor de entorno aislado; ejecutar pruebas reales sin cargos. Mantener dependencias y gate de release.

## F03 avance 2026-12-09
AI-01a parcial: catálogo público consultado, candidatos documentados, faltan comprobación runtime, IDs exactos y privacidad/costo de endpoints. AI-01b parcial: orquestador y contrato de cuota incorporados; faltan adaptadores reales, configuración persistente, validación media y endpoints autenticados. AI-01c parcial: 8 comprobaciones aisladas con dependencias simuladas aprobadas; UI monitor, concurrencia y pruebas de integración pendientes. AI-01d pendiente credenciales y pruebas reales. No habilitar producción.

## UI-01 — Preview V1.0
Parcial: shell aislado hub/index.html desplegado Preview y verificado HTTP 200. Pendientes prueba de interacción/dispositivos, i18n, PWA, Auth/RLS, offline/sync, IA, PDF y migración English. No habilitar datos reales.

## NOTES-01 — voice-first priority
Partial: local guide and voice controls in Preview. Pending approved avatar asset, real audio capture and bilingual STT, authenticated AI conversation, persistent memory and consent, automatic summary/translation, daily PDF generation and Google Drive OAuth/idempotent upload, device QA. Keep 50 global requests/day and no paid models. No real data until security verified.
