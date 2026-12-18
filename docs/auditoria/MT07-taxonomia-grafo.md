# MT07 — Taxonomía emergente y relaciones semánticas

Fecha: 2026-12-18. Padre: 441c7eeb18f5cbd46720e36d6341377ae67b3b2b.

## Evidencia
- packages/domain/src/taxonomy.ts: 15 familias operativas de capacidades; no representa taxonomía documental.
- packages/domain/src/ontology.ts: bundle versionado por tenant y validación de vocabulario, reutilizable como metamodelo; no sustituye árbol temático.
- packages/domain/src/ontology-instance-validation.ts: 10.000 entidades y 20.000 relaciones por lote cerrado; valida tenant, tipos, IDs, extremos; no valida ciclos ni padre único o profundidad.
- packages/domain/src/representation-ontology.ts: comprobación topológica iterativa de ciclos, identidades y relaciones; patrón reutilizable, no su vocabulario de UX.
- apps/server/src/engine/cognition/v2/graph.ts: vecinos profundidad 0–3, máximo 50 nodos, solo derived_from verificado, restantes marcados como truncados; no usar como prueba de grafo documental completo. Respeta evidencias y autorización, conservar.
- apps/server/src/engine/cognition/chromatic/ontology-registry.ts: aprobación y versiones inmutables de ontología cromática; patrón de publicación, no usar directamente como almacén temático.

## Contrato del hijo
 taxonomy/taxonomy-contract-v0.1.json define seis niveles, IDs estables, árbol canónico, asignaciones múltiples por referencia, relaciones semánticas con evidencia y revisión. No forzar seis niveles antes de estudiar corpus. El grafo semántico editorial no concede autoridad de ejecución.

## Método
Muestra estratificada de 100 documentos: conversaciones, textos personales, proyectos, producción, libros y documentos ambiguos. Extraer conceptos, distinguir afirmaciones del autor y del modelo, proponer categorías, contrastar y consolidar. Procesar lotes de 100, revisar categorías nuevas y ambiguas. Mantener historial de migraciones. Taxonomía nace del contenido; títulos son hipótesis. No fijar todavía nombres definitivos de las ramas.

## Gates
Validar IDs, padre único, ausencia de ciclos, niveles consecutivos, rutas de máximo seis, extremos existentes, revisiones y evidencias. No duplicar original al reclasificar. Probar migración reversible, categorías fusionadas y divididas, sinónimos, relaciones contradictorias, paginación y aislamiento. Medir cobertura y tasa de asignaciones ambiguas; revisión humana de muestra. No declarar completo grafo de 50 nodos. Verificar corpus real antes de congelar v1.

## Estado
AUDIT_STATIC_COMPLETE / IMPLEMENTATION_AND_LIVE_CERTIFICATION_PENDING. No se han leído documentos reales en MT07, ni ejecutado tests ni modificado padre. CD-P017/018 añadidos al registro y CD-P019 recupera riesgo de MT06. Siguiente MT08: persistencia y escritura gobernada en GitHub.
