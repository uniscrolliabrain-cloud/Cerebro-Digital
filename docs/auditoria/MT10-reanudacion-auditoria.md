# MT10 — Reanudación, idempotencia y auditoría

Fecha 2026-12-18. Padre 441c7eeb18f5cbd46720e36d6341377ae67b3b2b.

## Evidencia
- engine/worker.ts:373–404 lease CAS y presupuesto de recuperación; 423–424 binding de tarea/SOP; 466–499 guard y checkpoint. DLQ ante agotamiento. Reutilizar.
- engine/execution/capability-runner.ts:116–135 recibos estructurados y lecturas; 182–211 claim y CAS obligatorios para efectos; 265–345 replay autorizado, digest, fencing, rechazo de accepted/outcome_unknown, reintento solo sin efecto probado. Claim antiguo reservado recuperable por CAS. Reutilizar sin bypass.
- engine/idempotency.ts:15,39–61 scopes y hash. No confundir clave local con garantía de deduplicación del proveedor.
- engine/events/consumers/audit.ts:26–33,62–64 observación del bus no equivale a auditoría encadenada; errores de proyección se registran en background. No usar observaciones como único recibo de publicación.

## Contrato de procesamiento
Estados por documento y revisión: inventoried, extracted, segmented, attributed, evaluated, classified, staged, published_verified, indexed_verified; estados alternativos blocked, retryable, reconciliation_required, quarantined. Cada fase registra tenant, docId, sourceRevision, sourceDigest, phase, SOP/version, inputDigest, outputDigest, receiptId, attempt, model efectivo si aplica, timestamps y errores. Identidad estable independiente de ruta. Cambio de fuente invalida derivados dependientes; cambio de rúbrica invalida evaluación y dependientes, no original. Persistir checkpoint después de verificar salida; CAS y lease fresco antes de efectos. Lote 100 es agrupación de seguimiento, no transacción de todas las llamadas. Conciliar GitHub por manifiesto y commit, no repetir publicación incierta. Para inferencias facturadas no prometer exactly-once externo; preservar recibos disponibles y presupuestos. No incluir contenido privado ni secretos en logs.

## Gates
Simular caída antes de dispatch, después de respuesta y antes de checkpoint, después de commit y antes de recibo; dos workers concurrentes, lease expirado, cambio de fuente/rúbrica, revocación, cuota, DLQ y reanudación. Verificar no duplicación de derivados, reconciliación de efectos inciertos, cobertura exacta y trazabilidad. Registrar costes desconocidos como desconocidos.

## Estado
AUDIT_STATIC_COMPLETE / IMPLEMENTATION_AND_LIVE_CERTIFICATION_PENDING. No se detecta nuevo defecto inequívoco en el núcleo de claims inspeccionado; CD-P015 sigue abierto. Observaciones del bus no son recibos, limitación explícita de diseño. Sin pruebas ejecutadas ni cambios en padre. MT11 y MT12 son certificaciones reales condicionadas a resolver bloqueos y aprovisionar tenant; no declarar PASS sin ejecución.
