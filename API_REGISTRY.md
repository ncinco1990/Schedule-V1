# Registro de APIs — propuesta, no configurada
| Motor | Proveedor candidato | Estado |
|---|---|---|
| Transcripción | Groq Whisper Large V3 Turbo | Pendiente verificar modelo, cuota, privacidad y latencia |
| Análisis | OpenRouter / Groq | Pendiente verificar modelos gratuitos, cuota y privacidad |
| Pronunciación | Web Speech / TTS dispositivo | Pendiente pruebas iOS, iPadOS, Windows |
| Datos | Supabase | Pendiente inventario y configuración |

No registrar claves, tokens ni valores de variables. Validar documentación oficial y aplicar política fail-closed: no ejecutar modelos de pago ni fallback de pago sin autorización. Monitor sin métricas inventadas.

## F03 — 2026-12-09
Prototype: ai-engine/core.mjs. Groq Whisper Turbo/V3 and GPT-OSS 20B/120B; Qwen candidate requires account verification. OpenRouter free router only; zero price and ZDR routing required. Free tier OpenRouter 20 RPM/50 RPD without purchased credits; Groq limits depend on model/account. Official sources: https://console.groq.com/docs/rate-limits and https://openrouter.ai/docs/api-reference/limits . No credentials configured. Groq free account and retention settings must be verified before enabling. No external benchmarks executed.

## Política AI Engine Monitor aprobada — 2026-12-09
OpenRouter proveedor principal; Groq alternativa únicamente si se verifica costo cero y privacidad. Todos los motores habilitados en modo auto. El router debe filtrar por capacidad, disponibilidad, privacidad y costo total cero (incluyendo plugins/OCR/audio), no solo por etiqueta free. No fallback de pago; ante ausencia de candidato válido, devolver error explícito. No se han seleccionado IDs ni validado disponibilidad real.

| Motor | Modo | Capacidad requerida |
|---|---|---|
| Análisis PDF | auto | extracción texto/documento y contexto; OCR solo si gratuito |
| Asistente de voz | auto | conversación de baja latencia |
| Transcripción | auto | entrada audio y STT ES/EN |
| Smart Notes | auto | clasificación y salida estructurada |
| English Teacher | auto | diálogo y corrección pedagógica |
| Vision AI | auto | entrada imagen |
| Traducción | auto | ES/EN |
| Razonamiento | auto | razonamiento complejo |

Límite global: 50 solicitudes diarias sumadas entre motores y proveedores (incluidos reintentos y fallback); reservar cupo atómicamente antes de cada llamada externa. Política de implementación propuesta: ventana UTC, persistente server-side, límite adicional por proveedor según cuenta, fallo cerrado si contador/costo no verificable. TTS local fuera del contador de llamadas API. Presupuesto $0; no comprar créditos. OPENROUTER_API_KEY solo servidor. Configuración aprobada y documentada, todavía no aplicada a runtime.
