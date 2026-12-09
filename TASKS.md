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
