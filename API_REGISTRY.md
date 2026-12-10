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
