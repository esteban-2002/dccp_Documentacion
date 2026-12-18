---
resumen: "Lo que toda ruta nueva respeta y cómo lo hace este código: autenticación, empresa activa, permisos, validación con Zod, formato de errores, transacciones, dinero, auditoría, aviso en tiempo real, borrado y seguridad general; y lo equivalente en Comunicaciones."
tipo: regla
origen: "código de app/ al commit 415e787: Financiera/apps/api/src/app.ts, middlewares/, plugins/error-handler.plugin.ts, lib/audit.ts, modules/*; Comunicaciones/server/global-auth.js"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Invariantes

`src/` abrevia `app/Nuevos_Proyectos/Financiera/apps/api/src/`. Antes de crear o cambiar un endpoint, se copia el patrón de un módulo vecino que ya lo cumple: `modules/journal-entries/journal-entries.routes.ts` es el más completo.

## La forma de una ruta de Financiera

Cada módulo es un plugin de Fastify en un solo archivo `*.routes.ts`, registrado en `src/app.ts:144-158` con el prefijo `/api/v1/<módulo>`. Al empezar el plugin:

```text
fastify.addHook('preHandler', authenticate)     → ¿quién es?
fastify.addHook('preHandler', requireTenant)     → ¿en qué empresa?
ruta: { preHandler: [requirePermission('x.y')] } → ¿puede hacerlo?
cuerpo: Schema.parse(request.body) → reglas de negocio → transacción → logAudit
```

Las excepciones (rutas sin empresa, como el login o el superadministrador) están en `modules/auth/`, `modules/identity/`, `modules/superadmin/` y `modules/internal/`.

## 1. Autenticación

`src/middlewares/auth.middleware.ts`:

- El token llega en `Authorization: Bearer …` o en la cookie `token`. Lo firma Identity con `JWT_SECRET` y dura 7 días.
- **En cada petición** se pregunta a la base de Identity si el usuario sigue activo y si su `sessionVersion` coincide con la del token. Subir `sessionVersion` cierra todas sus sesiones: así se revocan accesos al cambiar los permisos de un plan.
- Si falla: 401 con un mensaje en español.
- Financiera **no** comprueba el emisor ni la audiencia del token (`JWT_ISSUER` y `JWT_AUDIENCE` existen en `src/config/env.ts:47-48`, pero nada los usa); Comunicaciones sí. Ver P-17.

## 2. Empresa activa

`requireTenant` (`src/middlewares/tenant.middleware.ts`) exige `x-company-id` y deja la empresa, el rol y los permisos en `request.tenant`. Toda consulta filtra por `request.tenant.companyId`. Cómo y con qué límites: [aislamiento](aislamiento.md).

## 3. Permisos

`requirePermission('<área>.<acción>')` (`src/middlewares/rbac.middleware.ts`):

1. El superadministrador pasa siempre.
2. Si la empresa del usuario no tiene el producto `FINANCIERA`: 403 `PRODUCT_NOT_LICENSED`.
3. Si el permiso no está en `request.tenant.permissions`: 403 `INSUFFICIENT_PERMISSIONS`.

Los permisos salen **del token**, calculados al iniciar sesión: (rol + personalizados) ∩ plan ([empresas_y_usuarios](../05_Modulos/empresas_y_usuarios.md)). El catálogo está en `packages/shared/src/constants/index.ts`. Un permiso nuevo se agrega ahí, a los roles y a las plantillas de plan, y es una decisión del equipo ([trabajo_con_ia](trabajo_con_ia.md)).

Hay una excepción: reabrir un periodo comprueba el **rol** dentro de la ruta, no un permiso (A-09).

## 4. Validación

- Todo cuerpo y toda consulta se validan con Zod: `XSchema.parse(request.body)` al empezar la ruta.
- Los esquemas que comparte la web están en `packages/shared/src/schemas/index.ts`; los demás, al principio del archivo de rutas.
- Un `ZodError` se convierte solo en un 400 con la lista `errors: [{ field, message }]`.
- Los IDs que llegan en el cuerpo (cuenta, tercero, centro de costo) se comprueban contra la empresa activa antes de usarlos (por ejemplo, `assertCompanyReferences` en `modules/payroll/payroll.routes.ts:182`).

## 5. Errores

Se lanza `new AppError(mensaje, status, CODIGO, details?)` (`src/plugins/error-handler.plugin.ts`). El manejador global responde siempre con esta forma:

```json
{ "statusCode": 400, "error": "Bad Request", "code": "UNBALANCED_JOURNAL_ENTRY", "message": "…", "details": {} }
```

- **Mensaje** en español, para el usuario. **Código** en `MAYÚSCULAS_CON_GUION_BAJO`, para la web.
- Algo de otra empresa responde **404**, no 403: no se revela que existe.
- Errores de Prisma: único repetido (`P2002`) → 409; no encontrado (`P2025`) → 404; llave foránea (`P2003`) → 400; tabla o columna inexistente (`P2021`, `P2022`) → 503 `SERVICE_SCHEMA_UNAVAILABLE`, que casi siempre es una migración sin aplicar.
- Los 5xx se registran con su traza y responden un mensaje genérico; los 4xx solo dejan una línea informativa.

## 6. Transacciones y consecutivos

Lo que escribe en varias tablas va en `prisma.$transaction(async (tx) => …)`. El consecutivo se toma dentro de esa transacción con un incremento atómico de `VoucherSequence` (`modules/journal-entries/journal-entries.routes.ts:349-370`). Cuidado con P-01: el número no incluye el año.

## 7. Dinero

La base guarda todo el dinero en `Decimal(18,2)`. El patrón correcto es el de comprobantes y conceptos: sumar y comparar con `Decimal`, no con `Number`. Hoy varios módulos convierten a números de JavaScript y redondean a centavos ([restricciones](../01_Contexto/restricciones.md), regla 4). En la web, los montos se muestran con `formatCurrency` (`web/src/lib/utils.ts`, pesos colombianos, `es-CO`).

## 8. Auditoría

Después de cada escritura: `logAudit({ companyId, userId, action, entity, entityId, previousValues, newValues })` (`src/lib/audit.ts`).

- `action` y `entity` son enums de la base (`AuditAction`: `CREATE`, `UPDATE`, `POST`, `VOID`, `DELETE`, `CLOSE_PERIOD`, `REOPEN_PERIOD`…; `AuditEntity`: `JOURNAL_ENTRY`, `INVOICE`, `PAYROLL`…). Una entidad nueva necesita migración.
- Los campos que parecen sensibles (`password`, `token`, `secret`, `key`, `certificate`…) se guardan como `***REDACTED***`.
- Se escribe **fuera** de la transacción y, si falla, solo queda un mensaje en la consola (P-02).
- Se consulta en `GET /api/v1/audit-logs` (permiso `audit.read`, pantalla `/audit`) y, para toda la plataforma, en `/superadmin/audit`.

## 9. Aviso en tiempo real

No se llama a mano. Un gancho `onResponse` (`src/app.ts:96-118`) publica un evento por SSE después de todo `POST`, `PUT`, `PATCH` o `DELETE` que responda 2xx. El evento solo lleva la empresa, la ruta y la hora: cada pantalla vuelve a pedir sus datos.

## 10. Borrado

- No hay borrado lógico (ningún `deletedAt`). Lo que se quiere conservar se desactiva con `isActive` (21 modelos lo tienen) o se anula (`VOIDED`).
- Lo que sí se borra, se borra de verdad. La base frena borrar una cuenta con movimientos (`Restrict`); el resto lo decide el código de cada ruta ([datos](../02_Arquitectura/datos.md)).
- Borrar datos es una decisión del equipo antes de programarlo ([trabajo_con_ia](trabajo_con_ia.md)).

## 11. Seguridad general

En `src/app.ts:30-91`, para toda la API: `helmet` (con política de contenido solo en producción), CORS limitado a `CORS_ORIGIN` (más `localhost:3000` y `3003` en desarrollo) con cookies y el encabezado `x-company-id`, límite de 300 peticiones por minuto, cuerpos de hasta 5 MB y un JSON vacío tratado como `{}`. `text/csv` y `text/plain` llegan como texto (carga masiva, extractos).

## Comunicaciones

`app/Nuevos_Proyectos/Comunicaciones/server/global-auth.js`:

- Verifica el mismo JWT, incluidos el emisor y la audiencia, y pregunta a Identity si la sesión sigue viva (`/api/v1/auth/internal/session`, con 2 segundos de espera). Si Identity no responde, el usuario queda sin sesión.
- Protege las rutas con `requireGlobalAuth`, `requireActiveSubscription` y `requireModule('<herramienta>')`.
- Sus errores tienen otra forma: `{ "error": "mensaje" }`.

## Entre servicios

Las rutas internas no usan el JWT, sino un secreto compartido en un encabezado, y hay dos nombres distintos:

- `/api/v1/internal/*` de Financiera exige `x-identity-service-secret` con el valor de `IDENTITY_SERVICE_SECRET` (`modules/internal/internal.routes.ts:60`).
- `/api/v1/auth/internal/*` de Identity, que llama Comunicaciones, exige `x-identity-internal-secret` (`modules/auth/global-auth.routes.ts:448`, `:480`).

Detalle de quién llama a quién: [integraciones](../02_Arquitectura/integraciones.md).

## Ver también

- [aislamiento](aislamiento.md) — la separación por empresa, en detalle
- [restricciones](../01_Contexto/restricciones.md) — las reglas contables que estas piezas deben sostener
- [convenciones](convenciones.md) — nombres y forma de los archivos
- [planes_y_suscripciones](../05_Modulos/planes_y_suscripciones.md) — el catálogo de permisos y planes
- [pendientes](../08_Estado/pendientes.md) — P-01, P-02 y P-17
- `app/Nuevos_Proyectos/Financiera/apps/api/src/`
