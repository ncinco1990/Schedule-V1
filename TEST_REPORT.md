# Evidencias de auditoría — Registro 003
Fecha: 2026-12-09. Alcance: lectura de GitHub/Vercel; no se realizaron pruebas activas de explotación ni cambios de producción.

| Prueba | Resultado |
|---|---|
| Acceso GitHub y metadatos | PASS |
| Acceso Vercel y deployments | PASS |
| SHA main vs último deployment | PASS: 37ed520d24be1ef7e55085644333ec548f6b0a9f |
| Lectura del archivo original desde backup | PASS |
| Comparación exacta de main, backup y develop antes de documentación | PASS: blob 4e6a28b3411ed0ecabd8b09a980f55a97c2fdc29 |
| Copia independiente git clone --mirror | BLOQUEADA: DNS del entorno |
| Restauración funcional aislada | NO EJECUTADA |
| Acceso URL producción | NO VERIFICADO: herramienta no pudo acceder |
| Seguridad completa y datos | NO EJECUTADA |

## Inventario y configuración
Árbol original: index.html.html (790789 bytes), título Personal Project Dashboard V16.6 - Schedule Sections. HTML monolítico con scripts externos y referencias a almacenamiento local, Supabase, Drive y Calendar; no se verificó operatividad. No hay archivos de configuración independientes en árbol original. Vercel: framework no identificado, Node 24.x, tres deployments registrados, dos candidatos a rollback; consulta de variables sin resultados. Último deployment READY vinculado a main. READY no equivale a prueba funcional. Revisar protección de ramas, autenticación, dependencias externas, exposición de secretos y sanitización de entradas antes de release. No guardar hallazgos sensibles ni credenciales en este repositorio público.

Documentación de compatibilidad: https://vercel.com/docs/git y https://vercel.com/docs/git/vercel-for-github. Plan actual y vinculación de propietario pendientes de confirmar. No cambiar visibilidad ni contratar servicios sin evaluación.

## Revalidación de infraestructura — Registro 004 (2026-12-09)
- PASS: main y backup/schedule-v1-2026-12-09 apuntan a 37ed520d24be1ef7e55085644333ec548f6b0a9f.
- PASS: develop un commit por delante y cero por detrás de main antes de esta actualización.
- PASS: árbol main no truncado, un archivo index.html.html, blob 4e6a28b3411ed0ecabd8b09a980f55a97c2fdc29, 790789 bytes.
- Vercel: último registro production READY y candidato a rollback, coincide con main; no prueba funcional. Variables: cero visibles y cero ocultas reportadas.
- Seguridad: main sin protección ni checks requeridos. Búsqueda estática preliminar sin coincidencias de patrones JWT, claves Google estándar o claves privadas RSA/EC. No equivale a escaneo integral. CSP no encontrada en HTML; encabezados HTTP, historial, RLS y autenticación pendientes.
- Reintento de git clone --mirror bloqueado por DNS. No existe bundle externo verificado ni prueba de restauración.
- No se modificó main, backup, configuración Vercel ni producción. Documentación únicamente en develop; puede disparar preview automático.

## UI preview — 2026-12-09
Prueba local: node --check sobre JavaScript extraído del prototipo HTML, exit 0. No se ejecutaron pruebas de navegador, iPhone/iPad, WCAG, TTS, PWA ni integración. No se certifica F03.
