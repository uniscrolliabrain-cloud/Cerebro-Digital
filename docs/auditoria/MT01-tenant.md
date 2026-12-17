# MT01 — Tenant Cerebro-Digital

Fecha: 2026-12-17. Padre: uniscrolliabrain-cloud/agente, revisión 441c7eeb18f5cbd46720e36d6341377ae67b3b2b.

## Alcance
Archivo intelectual personal: 1.788 documentos inventariados; taxonomía temática de seis niveles, originales íntegros, fichas, highlights, prompts literales y evaluación de diez factores. No generalizar a producto multiempresa todavía.

## Evidencia estática
- `apps/server/src/admin-tenants.ts` líneas 141–173: POST registra tenant; membresías son operaciones separadas.
- `apps/server/src/tenant-scope.ts`: AsyncLocalStorage fija contexto inmutable.
- `apps/server/src/db-tenant.ts`: partición tenant:owner, guardas de ámbito y llamadas RLS; scans de workers conservan tenant.
- `apps/server/src/engine/tenant.ts`: membresías durables, suspensión y autorización SOP gobernada.
- `apps/server/src/tenant-principal.ts`: resolución de principal y rechazo de discrepancias.
- `apps/server/src/google-auth.ts`: credenciales con ámbito tenant, generación de conexión, revocación y scope drive.readonly.
- `apps/server/src/capability-installations.ts`: instalador nativo @agntia/google-drive-read; requiere pin confiable y modo gobernado live.
- `apps/server/src/index.ts`: composición de instalaciones desde CAPABILITY_PACKAGE_PINS.

## Gates pendientes
1. Crear tenant cerebro-digital y asignar owner explícito; no modificar membresías existentes.
2. Activar contexto de tenant y OAuth de cuenta fuente autorizada, mínimo privilegio.
3. Verificar pin, publicación y grants; instalación no equivale a autorización.
4. Configurar modelos y verificar lectura real y rechazo cruzado entre tenants.
5. Vincular repositorio de destino con autorización específica de escritura.
6. Verificar que worker conserva identidad y que revocación bloquea operaciones.
7. Antes de publicar contenido fuente en repo público, excluir credenciales, datos de terceros y documentación personal no autorizada para publicación; conservar originales en almacenamiento privado cuando corresponda.

## Estado
AUDIT_STATIC_COMPLETE / LIVE_CERTIFICATION_PENDING. No se creó tenant, no se cambió despliegue, no se ejecutaron tests ni se verificó OAuth real. Siguiente MT02: paginación Drive, checkpoints, cobertura y reintentos seguros.
