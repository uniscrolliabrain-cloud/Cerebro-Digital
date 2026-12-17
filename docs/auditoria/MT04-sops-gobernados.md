# MT04 — Composición de SOPs gobernados

Padre: 441c7eeb18f5cbd46720e36d6341377ae67b3b2b. Fecha 2026-12-17.

## Evidencia
- packages/domain/src/sop.ts: enum cerrado de herramientas, máximo 50 pasos, allowedTools cerrado. search_drive_files/read_drive_file no admitidos.
- apps/server/src/engine/execution/sop-fence.ts: sopCapabilityFence exige sopCompatible y digest. directReadOnly solo ask_user, read_workspace, read_mail_thread, inspect_pdf, recall_memory, query_business, code_await. governedAdapters solo save_artifact y code_run con destinos específicos. governedSopPath devuelve null para llm_generate y Drive moderno.
- apps/server/src/engine/sop-executor.ts:311–319: assertCurrent exige adaptador gobernado o lectura directa elegible y verifica PDP; 421–485: ramas especiales runner solo code_run y save_artifact; no despacho genérico. llm_generate existe en switch legacy y tool-executors, no demuestra acceso SOP estricto.
- assignments/adapters/sop-adapter.ts proyecta metadatos de asignación, no es puente de ejecución.

## Reparación propuesta
Ampliar infraestructura transversal, no crear lógica específica de Cerebro-Digital: contrato versionado de referencia a capacidad publicada, parámetros validados, adaptadores explícitos de lectura y LLM, autorización y revalidación de principal y publicación, recibos y límites de coste/tiempo, salida estructurada no confiable validada antes de persistir, referencias a artefactos para datos extensos. Conservar deny-by-default; no habilitar despacho arbitrario ni usar legacy para eludir controles. Comprobar si existe otro circuito gobernado de planes reutilizable antes de implementar.

## Gates
SOP mínimo: leer documento autorizado -> invocar modelo con rúbrica -> validar JSON -> guardar ficha con evidencia. Rechazar tenant/rol no autorizado, revisión obsoleta, cancelación, prompt injection de documentos, modelo sin configurar, salida inválida, presupuesto excedido. Repetir tras interrupción sin duplicar resultado. Verificar recibos y auditoría. Prueba específica de lectura paginada y lote de 100 fuera del límite de 50 pasos por SOP mediante composición gobernada.

## Estado
AUDIT_STATIC_COMPLETE / IMPLEMENTATION_AND_LIVE_CERTIFICATION_PENDING. Bloqueos CD-P007, CD-P008. No se ejecutaron tests ni modificó padre. Siguiente MT05: identificación de interlocutores y extracción literal.
