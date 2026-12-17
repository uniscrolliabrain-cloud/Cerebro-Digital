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

Referencias: docs/auditoria/MT01-tenant.md, MT02-ingesta-drive.md, MT03-extraccion-segmentacion.md y MT04-sops-gobernados.md. No se han ejecutado pruebas ni modificado el padre.
