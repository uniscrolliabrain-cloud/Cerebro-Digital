# MT06 — Evaluación multidimensional de prompts

Padre: 441c7eeb18f5cbd46720e36d6341377ae67b3b2b. Fecha 2026-12-17.

## Evidencia
- engine/sop-executor.ts:1081–1180: generación real sin herramientas, fallback, timeout 120s, contexto JSON recortado a 20.000 caracteres y salida recortada a 20.000; system prompt fijo de Marcos. Configuración de tenant puede degradar a undefined.
- engine/execution/tool-executors.ts:180–192: llamada real, prefijo idem no acredita deduplicación, salida recortada y fallback de configuración.
- engine/model-chain.ts: resolución slow para tareas y fallback global; circuit breaker y bulkhead por proveedor, fallback antes de emitir salida. Al último proveedor se le permite continuar incluso con bulkhead saturado o circuito abierto: revisar como posible límite blando, no certificado de aislamiento de carga.
- engine/verification/llm-verifier.ts: verificador híbrido consultivo, veto determinista, timeout 45s; no sustituye validación de esquema de evaluación.
- MT04: llm_generate bloqueado en SOP estricto actual.

## Entregable declarativo
rubrics/prompt-evaluation-v1.json. Cada prompt conserva identidad y hash, contexto anterior, función, diez factores con score entero 0–10 o null, justificación, evidencia con offsets, cobertura y versión. Media normalizada solo sobre factores aplicables, no ranking transversal de funciones. Evaluación es juicio de modelo, no medición objetiva de inteligencia. Originalidad relativa al corpus, no afirmación universal.

## Gates
Validar esquema estricto, diez IDs únicos, rango, null justificado, referencias exactas y cálculo determinista. Rechazar respuesta parcial, prompt injection, atribución de ideas del asistente al usuario, proveedor no autorizado, coste excedido. Calibrar con muestras diversas; comparar dos evaluadores en una muestra y revisar discrepancias, no exigir consenso artificial. Registrar modelo efectivo y versión, contexto, hash, ejecución y coste si disponible. Reanudación sin duplicar derivados; no afirmar deduplicación de facturación externa sin prueba.

## Estado
AUDIT_STATIC_COMPLETE / IMPLEMENTATION_AND_LIVE_CERTIFICATION_PENDING. No se han evaluado prompts reales ni modificado el padre. Siguiente MT07: taxonomía emergente y relaciones semánticas.
