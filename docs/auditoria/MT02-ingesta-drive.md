# MT02 — Ingesta masiva de Drive

Fecha 2026-12-17. Padre: `441c7eeb18f5cbd46720e36d6341377ae67b3b2b`.

## Evidencia
- `packages/integrations/src/google.ts:946–967`: solicita nextPageToken, lo valida y lo descarta al devolver array. Búsqueda por nombre/texto, excluye papelera; no distingue propiedad por defecto.
- `google.ts:985–1021`: texto nativo/export y texto plano; binarios devuelven nota; límite 2 MiB para texto plano. CSV no representa necesariamente todas las pestañas. Export textual no equivale a conservar original.
- `apps/server/src/engine/capabilities/google-read-package.ts`: query obligatorio, máximo 50, coverage single-page, 512 KiB serializados, retryable false; comprobación autorización y revisión antes/después.
- `apps/server/src/engine/retry.ts`: backoff con jitter, clasificación 408/429/5xx y red, veto de efectos inciertos, abort y presupuesto.
- `apps/server/src/engine/worker.ts`: leases, CAS, checkpoint, recuperación y DLQ; aprovecharlos, no crear otra cola.
- `apps/server/src/engine/execution/capability-runner.ts`: claims durables, CAS y revalidación; confirmar específicamente perfil de lectura y wiring antes de extender reintentos.

## Contrato propuesto (no implementado)
Añadir capacidad paginada versionada, conservando compatibilidad del buscador existente. Entradas: selector explícito owned/accessible, query opcional, pageSize <= 100, cursor opaco vinculado a tenant/actor/conexión/revisión/filtro. Salida: metadata, nextCursor nullable, incompleteSearch explícito si proveedor lo indica, procedencia. No exponer cursor sensible en logs. Excluir papelera; no confundir resultados vacíos con fin si hay cursor. No permitir filtros arbitrarios sin validación.

Checkpoint durable por job y página: identidad y versión fuente, filtro, cursor, lote, IDs únicos, contadores, estado, versión de contrato. Persistir página antes de avanzar cursor; si expira, reiniciar inventario deduplicando por ID; reconciliar cambios concurrentes. Lotes lógicos de 100; no confundir páginas API con lotes de trabajo. Estado por documento: discovered, acquired, parsed, classified, verified, archived, blocked. Identidad estable por proveedor/conexión/fileId/revisión o hash de contenido. Mantener variantes y procedencia, no borrar originales.

## Pruebas de aceptación
1. Cuenta fuente autorizada y exclusión de papelera y archivos ajenos según selector.
2. >100 elementos, páginas vacías intermedias, duplicados y cursor inválido.
3. Reinicio tras persistencia de página y antes de avanzar; no perder ni repetir documentos.
4. 429/5xx con backoff; 403 y revocación fail closed; cancelación y pérdida de lease.
5. Cambio de cuenta, tenant o filtro invalida cursor.
6. Reconciliación contra inventario de referencia: 1.788 documentos propios no eliminados en seis formatos (fecha 2026-12-17); diferencias se explican, no se fuerzan.
7. Metadata sin texto no cuenta como documento adquirido; registrar fallos de lectura y formatos binarios para MT03.

## Estado
AUDIT_STATIC_COMPLETE / IMPLEMENTATION_AND_LIVE_CERTIFICATION_PENDING. No se modificó el padre, ni se ejecutaron tests ni se certificó el conector en producción. Siguiente MT03: extracción íntegra y segmentación, con preservación de originales.
