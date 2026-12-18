# MT09 — RAG y recuperación

Fecha 2026-12-18. Padre 441c7eeb18f5cbd46720e36d6341377ae67b3b2b.

## Evidencia
- engine/rag.ts:79–100,356–358: chunks normalizados y recortados; CD-P005 ya registrado. 273–308: pgvector con filtro de owner antes de LIMIT y dimensión. 495–590: máximo 100 sourceIds; filtro multifuente fuerza recorrido paginado y acumula candidatos; ranking híbrido 0.7 coseno/0.3 BM25. stats limita a 20.000 chunks sin marcar aproximación.
- engine/cognition/v2/rag.ts:30–125: publicación autorizada y pins versionados, máximo 100 fuentes y 5 hits, exclusión de obsoletos, revalidación y revocación, memoria privada. Evidencia a versión de fuente, no sustituye offsets literales del archivo.
- engine/embeddings.ts:8–36: fallback clave global, modelo y URL globales, recorte 10.000 caracteres, timeout 15s, null ante fallo. Verificar identidad de modelo y proveedor por tenant y evitar mezcla de espacios vectoriales.

## Diseño declarativo
Indexar derivados separados: segmentos literales, fichas, prompts, conceptos y relaciones; cada entrada referencia docId, sourceDigest, offsets, autoría declarada, revisión de taxonomía y tipo de contenido. Identidad de embedding incluye proveedor/modelo/dimensión y revisión. Recuperación en dos fases: seleccionar ramas/conceptos/fuentes autorizadas, buscar dentro de ellas y combinar ranking con evidencia; ampliar por lotes si es necesario, declarar cobertura. No confundir respuestas del asistente con ideas del fundador. Mantener original fuera del índice, regenerar derivados sin perder fuente. Reutilizar RAG preparado y revocación existentes; no afirmar que ya soportan todo el corpus.

## Gates
Pruebas de más de 100 fuentes y 20.000 chunks, recall de citas conocidas, recuperación literal, filtros antes de ranking, aislamiento, revocación, actualización de fuente, cambio de modelo, búsqueda degradada y coste/latencia/memoria. Medir cobertura por documento y segmento. No usar métricas aproximadas como certificación. No enviar datos a proveedor no autorizado. CD-P021–024 registrados.

## Estado
AUDIT_STATIC_COMPLETE / IMPLEMENTATION_AND_LIVE_CERTIFICATION_PENDING. Sin indexación real, tests ni cambios en padre. Siguiente MT10: reanudación, idempotencia y auditoría.
