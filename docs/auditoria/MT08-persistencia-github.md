# MT08 — Persistencia y escritura gobernada en GitHub

Fecha: 2026-12-18. Padre: 441c7eeb18f5cbd46720e36d6341377ae67b3b2b.

## Evidencia estática
- apps/server/src/code/tool-gateway.ts:13–23: github.repo.read, branches.read y prs.read fijan uniscrolliabrain-cloud/agente; no se localiza escritura documental declarativa en este gateway. Líneas 47–48: política deny por defecto, solicitudes y recibos por sesión.
- apps/server/src/engine/execution/code-run.ts:40–43,130,152: interfaz de aprobaciones y tratamiento conservador de efectos inciertos. No demuestra publicación documental idempotente.
- MT04 y MT06: save_artifact gobernado existe, pero tiene límites; no equivale a commit GitHub.

## Contrato propuesto
Reutilizar capacidad transversal de escritura si se localiza y certifica; si no, añadir adaptador mínimo gobernado, no lógica empresarial nueva. Destino explícito tenant/repo/ref, rutas permitidas, revisión esperada, manifiesto de lote con IDs y hashes, publicación atómica mediante commit de árbol cuando esté disponible, recibo con commit y verificación de lectura posterior. Reconciliar efecto incierto antes de repetir. No sobrescribir cambios concurrentes ni usar force push. Mantener identidad documental independiente de ruta taxonómica. Lotes lógicos de 100, subdividir commits según tamaño sin declarar lote completo hasta verificar todos. Originales grandes o binarios requieren ruta de almacenamiento autorizada y referencias verificables. Repo público: separar código/contratos de material sensible y revisar autorización de publicación de originales y derivados; no publicar credenciales ni datos privados de terceros.

## Gates
Prueba con archivos sintéticos: destino permitido y denegado, traversal, conflicto de revisión, interrupción antes/después del commit, reanudación, hashes, renombrado taxonómico, rechazo de secretos y verificación de cobertura. Confirmar autorización de escritura específica y no heredar credenciales globales sin política. No declarar éxito por salida de terminal sin verificar commit y contenido.

## Estado
AUDIT_STATIC_COMPLETE / IMPLEMENTATION_AND_LIVE_CERTIFICATION_PENDING. CD-P020 registrado. No se modificó padre ni se probó escritura desde runtime; los commits de esta auditoría usan el conector GitHub externo. Siguiente MT09: indexación RAG y recuperación.
