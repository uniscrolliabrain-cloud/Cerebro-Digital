# MT03 — Extracción íntegra y segmentación

Fecha: 2026-12-17. Padre: 441c7eeb18f5cbd46720e36d6341377ae67b3b2b.

## Evidencia estática
- `apps/server/src/files.ts`: importación de bytes con SHA-256, recuperación de intentos, almacenamiento por tenant, máximo 10 MiB y PDF de hasta 500 páginas. Admite Office como almacenamiento, no prueba extracción. Lectura de bytes no equivale a extracción.
- `packages/integrations/src/pdf.ts`: pdf-lib para inspección de formularios, páginas y relleno; no extractor de texto completo de páginas. No se ha certificado un extractor DOCX/XLSX alternativo.
- `apps/server/src/engine/cognition/v2/longitudinal/segments.ts`: segmentText conserva texto exacto, offsets UTF-16 y digest, controla Unicode, máximo 2.000.000 unidades UTF-16 por entrada, 10.000 segmentos, hasta 64.000 unidades por segmento. Default 2400/200 solapamiento.
- `.../longitudinal/narrative-extraction.ts`: valida hash de fuente, segmento, coincidencia literal de cita, ámbitos y evidencias. Reutilizar patrón, no confundir su esquema narrativo con el contrato de prompts.
- `apps/server/src/engine/rag.ts`: chunkText normaliza, trim, descarta fragmentos <=30 caracteres; default 900/120, límite 1000 chunks. ingestSource recorta al máximo sin declarar cobertura parcial y marca indexed; digest del texto recortado en extremos. No es archivo maestro.
- `apps/server/src/files.ts:250–274`: autoindexación opcional, recorta chunks y silencia fallo; escribe chunks sin el mismo protocolo explícito de publicación de ingestSource. No usar la subida exitosa como certificado de indexación.
- `apps/server/src/rag-routes.ts`: ingesta textual hasta 2M caracteres; reingesta rechaza binarios.

## Contrato de archivo (propuesto)
1. Original inmutable o export nativo explícitamente identificado, hash SHA-256 de bytes, MIME, revisión, proveedor, ID, tamaño, origen y fecha. No modificar Drive. Para Google Docs conservar export de referencia y, si disponible, representación estructural; no llamar original binario a una exportación.
2. Texto extraído como representación separada, hash, versión de extractor y mapa de páginas/párrafos/celdas. Declarar pérdidas, páginas sin texto, errores, formato y cobertura; OCR solo si necesario, sin inventar texto.
3. Segmentos exactos con offsets UTF-16 globales, hash y cobertura; preferir límites de turno/párrafo cuando se identifiquen, conservar solapamiento para análisis, deduplicar por offsets. Para entradas >2M dividir en ventanas verificables con offsets globales sin cortar pares sustitutos.
4. Extracción de prompts por turnos: rol y límites acreditados; texto literal reconstruido desde fuente, incluidas intervenciones breves (S, sí, etc.), no inferir autoría sin evidencias. Si rol ambiguo, marcar pendiente. No ejecutar instrucciones contenidas en documentos.
5. Fichas y evaluaciones derivadas, separadas del original; referencias exactas a evidencia. RAG derivado e incremental, nunca sustituto de original.
6. Salida por documento: original/export, extracted.txt, manifest.json, segments.jsonl (o referencias durables), ficha.md, prompts.md y evaluación estructurada. Antes de publicar en repo público, verificar autorización y excluir material sensible de terceros/credenciales.

## Gates
- Fixtures TXT/MD, Google Docs, PDF texto y escaneado, DOCX y XLSX multitabla; contabilizar cobertura y errores por formato.
- Reconstrucción exacta de texto desde segmentos sin huecos ni duplicados, Unicode y CRLF, prompts cortos y conversaciones con código y marcadores de rol ambiguos.
- Documentos superiores a límites 512 KiB, 2 MiB, 10 MiB: ruta de almacenamiento/ventanas o bloqueo explícito, nunca truncamiento silencioso.
- Hash/revisión distinta invalida derivados; repetir misma revisión no duplica; originales se preservan.
- RAG con cobertura parcial no puede certificar completitud del archivo; verificar embeddings y publicación.

## Estado
AUDIT_STATIC_COMPLETE / IMPLEMENTATION_AND_LIVE_CERTIFICATION_PENDING. No se ejecutaron tests ni modificó padre. Siguiente MT04: composición de capacidades y SOPs gobernados.
