# Registro acumulativo de defectos y carencias del padre

Base: agente@441c7eeb18f5cbd46720e36d6341377ae67b3b2b. Fecha: 2026-12-17. Actualizar cada macroturno. Distinguir defecto, limitación funcional y riesgo; ninguna reparación se considera certificada sin pruebas.

| ID | Prioridad | Tipo | Evidencia | Impacto y aceptación | Estado |
|---|---|---|---|---|---|
| CD-P001 | Alta | Limitación | packages/integrations/src/google.ts:946–967 | nextPageToken descartado; implementar paginación y probar >100 elementos | Abierto |
| CD-P002 | Alta | Limitación | google-read-package.ts, searchInput | Query no vacía obligatoria; selector de inventario y prueba completa | Abierto |
| CD-P003 | Alta | Limitación | google-read-package.ts; google.ts:985–1021 | Límites 512 KiB/2 MiB; lectura íntegra con referencias y cobertura | Abierto |
| CD-P004 | Alta | Limitación | google.ts:985–1021; integrations/src/pdf.ts; rag-routes.ts:106–116 | Binarios PDF/Office sin extracción en ruta examinada; fixtures y cobertura | Abierto |
| CD-P005 | Alta | Defecto estático | engine/rag.ts:324–390 | Recorte de chunks sin estado parcial; declarar cobertura y probar fuentes grandes | Abierto |
| CD-P006 | Alta | Riesgo estático | files.ts:250–274 | Autoindexación silencia fallos y usa vía distinta de publicación; unificar o reconciliar y probar errores | Abierto |
| CD-P007 | Crítica | Limitación demostrada | domain/src/sop.ts; engine/execution/sop-fence.ts | Drive moderno excluido del enum y de rutas gobernadas; adaptar y probar lectura autorizada | Abierto |
| CD-P008 | Crítica | Limitación demostrada | engine/execution/sop-fence.ts; engine/sop-executor.ts:311–319,421–485 | llm_generate no elegible para ruta estricta; adaptar invocación con contrato, presupuesto y evidencia | Abierto |
| CD-P009 | Alta | Riesgo | engine/execution/tool-executors.ts:75–86 | save_artifact limita datos a 64KB; usar referencias a artefactos y probar documentos largos | Abierto |
| CD-P010 | Media | Limitación de integración | domain/src/child-inventory.ts | Inventario cerrado de repos hijos, Cerebro-Digital ausente; determinar si requiere instalación o solo contenido declarativo | Abierto |
| CD-P011 | Alta | Riesgo operativo | admin-tenants.ts:141–173; capability-installations.ts | Alta tenant no aprovisiona membresías ni grants; certificar secuencia sin afectar otros tenants | Abierto |

| CD-P012 | Alta | Defecto estático | engine/sop-executor.ts:1125–1133,1179–1180; execution/tool-executors.ts:182–192 | Recorte silencioso de contexto y salida a 20.000 caracteres; presupuestos explícitos, segmentación y rechazo de JSON parcial | Abierto |
| CD-P013 | Media | Limitación | engine/sop-executor.ts:1140–1150 | System prompt fijo de Marcos en generación SOP; resolver prompt autorizado versionado según función | Abierto |
| CD-P014 | Alta | Riesgo estático | engine/sop-executor.ts:1107; execution/tool-executors.ts:188 | Fallo al resolver configuración tenant degradado a undefined; verificar política de fallback, no enviar datos a proveedor no autorizado | Abierto |
| CD-P015 | Alta | Riesgo estático | execution/tool-executors.ts:186–192 | Prefijo idem no demuestra deduplicación del proveedor; certificar claims y coste ante reanudación | Abierto |
| CD-P016 | Media | Limitación | threads-routes.ts:208 | Tope 1000 mensajes nativos; no reutilizar como archivo de conversaciones externas extensas | Abierto |

| CD-P017 | Alta | Limitación | apps/server/src/engine/cognition/v2/graph.ts:32–92 | Proyección de vecinos limitada a profundidad 3 y 50 nodos, solo verifica derived_from; no sirve como navegador completo de taxonomía de 6 niveles ni de relaciones semánticas. Añadir proyección paginada autorizada o conservar navegación en índice del hijo | Abierto |
| CD-P018 | Media | Limitación | packages/domain/src/ontology-instance-validation.ts:5–35 | Valida vocabulario, IDs y extremos dentro del lote, pero no invariantes de árbol (ciclos, padre único, profundidad). Reutilizar patrón de representation-ontology.ts y validar esquema documental específico | Abierto |
| CD-P019 | Media | Riesgo de integración | engine/model-chain.ts, rama bulkhead/circuito final | El último proveedor puede ejecutarse aunque el circuito esté abierto o se alcance el bulkhead; confirmar semántica y probar límites de carga antes de procesamiento masivo | Abierto |

| CD-P020 | Alta | Limitación | apps/server/src/code/tool-gateway.ts:13–23 | Consultas GitHub hardcodeadas a agente; no se localiza operación declarativa de escritura documental en este gateway. Certificar destino autorizado y publicación idempotente por lote | Abierto |

| CD-P021 | Alta | Limitación | engine/cognition/v2/rag.ts:64–88; engine/rag.ts:498–500 | Máximo 100 fuentes autorizadas por búsqueda preparada; selección jerárquica o consulta paginada con ranking global para corpus mayor | Abierto |
| CD-P022 | Alta | Riesgo de escala | engine/rag.ts:533–590 | Filtro multifuente evita pgvector y acumula candidatos en memoria tras recorrer chunks; medir latencia/memoria y añadir filtro SQL autorizado | Abierto |
| CD-P023 | Media | Defecto de observabilidad | engine/rag.ts:stats | Conteos limitados a 20.000 chunks sin indicador de aproximación en respuesta; conteo exacto o cobertura explícita | Abierto |
| CD-P024 | Alta | Riesgo | engine/embeddings.ts:8–36; engine/rag.ts:230–240 | Clave global de fallback y modelo/base URL globales; certificar autorización de proveedor y versionado del espacio vectorial | Abierto |

Referencias: docs/auditoria/MT01-tenant.md, MT02-ingesta-drive.md, MT03-extraccion-segmentacion.md y MT04-sops-gobernados.md. No se han ejecutado pruebas ni modificado el padre.
