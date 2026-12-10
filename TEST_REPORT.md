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

## F07 — QA preliminar 2026-12-09
- PASS: main y backup idénticos (37ed520d24be1ef7e55085644333ec548f6b0a9f). develop +13/-0 antes de este registro.
- PASS infraestructura: 10 previews recientes READY; último commit evaluado 4a993045121cadc07b806366395a58cb23e2e4bd. GET autenticado de raíz HTTP 200, título Personal Project Dashboard V16.6 - Schedule Sections. FAIL aceptación Hub: sirve aplicación anterior, no Hub integrado.
- CI: cero workflows push devueltos para commit evaluado. SSO Vercel habilitado; no equivale a Auth del Hub.
- Revisión estática core.mjs: identidad depende de caller; duración de audio depende del caller; fallback limitado a HTTP 429/5xx, excepciones de red no continúan; fallo de record puede anular resultado. No se ejecutaron pruebas unitarias ni llamadas a proveedores.
- QA-01 bloqueada: UI/PWA, notas, English, Auth/RLS, offline/sync, exportación, rendimiento y restauración integral no ejecutados. ZIP original y cierre F01 pendientes. No publicar. No se modificó producción.

## F01 Registro 005 — 2026-12-09
- PASS: main sigue en 37ed520d24be1ef7e55085644333ec548f6b0a9f; último deployment production READY y rollback candidate coincide.
- FAIL: main sigue sin protección ni checks requeridos.
- BLOCKED: git clone --mirror falla DNS github.com (exit 128); descarga alternativa codeload no disponible. Script PowerShell local entregado en chat para bundle, fsck, restauración mirror, comparación refs y blob; no ejecutado en Windows.
- Vercel: equipo confirmado, respuesta sin billing/plan. Custom environments: cero, límite reportado cero. SSO habilitado. Documentación oficial confirma Hobby gratuito personal no comercial, restricciones de repos privados y autoría: https://vercel.com/docs/git ; https://vercel.com/docs/plans/hobby ; https://vercel.com/docs/deployments/environments . Aislamiento de datos no verificado.
- Supabase: único ScheduleApp INACTIVE, coincide con referencia del HTML anterior. No se reactivó ni modificó; exportación pendiente. Datos locales y Google Drive/Calendar no respaldados. No se creó nuevo proyecto.
- F01 NO-GO; ninguna modificación de main, producción, plan o visibilidad. Documentación en develop únicamente.

## F03 — comprobaciones aisladas 2026-12-09
8/8 aprobadas sobre las funciones incorporadas, ejecutadas con dependencias simuladas antes de commit cd82425c022f97bf60e9fc4db06e76b2554a4767: elegibilidad positiva, costo no cero rechazado, catálogo vencido rechazado, modalidad incorrecta rechazada, selección manual no autorizada rechazada, resultado sintético, registro de evento, rechazo de cuota agotada. No equivale a prueba del módulo completo ni de concurrencia persistente. No hubo llamadas reales, mediciones de latencia/precisión ni verificación de facturación.

## UI Preview V1.0
PASS: creación archivo hub/index.html en develop, commit be4f369c92aa3329664f2aada79bd099c76fca42; deployment dpl_AQJHsJCjXVwhNjShstqqaxpJhaBz READY, target no production; GET autenticado /hub/index.html 200 y título KBC Personal Hub — Preview. No se ejecutaron pruebas de interacción, accesibilidad WCAG, audio/TTS, iPhone/iPad ni integración API. Datos volátiles exclusivamente.

## Voice-first Preview
5/5 isolated guide checks passed: delivery category, first question, next question, retained answer, empty session. Preview dpl_FDvXpnhTa6arUb7v1ioUcFKYoZQU READY; GET /hub/index.html 200 and voice controls/guide/print markup present. Browser runtime, mic permission, TTS, print and iOS behavior not tested. No OpenRouter calls; no claim of full functional assistant.
