---
resumen: "Cómo se separan los datos entre empresas cliente y entre productos: de dónde sale la empresa activa, cómo la hace cumplir cada consulta, qué hace el superadministrador, qué prueba lo cubre y sus límites."
tipo: regla
origen: "código de app/ al commit 415e787: middlewares/tenant.middleware.ts, rbac.middleware.ts, módulos de la API, web/src/lib/api.ts, Comunicaciones/server/; app/Nuevos_Proyectos/Financiera/docs/architecture.md como pista"
actualizado: 2026-12-18
revisado: 2026-12-18
verificado: false
---

# Aislamiento

Una fuga entre empresas es el peor error posible en esta plataforma: un cliente vería la contabilidad de otro. Es la regla 6 de [restricciones](../01_Contexto/restricciones.md). `src/` abrevia `app/Nuevos_Proyectos/Financiera/apps/api/src/`.

## Por empresa, en Financiera

### Los datos

37 de los 49 modelos de la base `financiera` llevan `companyId`. Los otros 12 son `User`, `Company` y las líneas hijas (`InvoiceLine`, `PaymentAllocation`, `AssetDepreciation`…), que cuelgan de un padre que sí lo lleva. Las restricciones de único incluyen la empresa (un código de cuenta por empresa, un número de comprobante por empresa y tipo).

### De dónde sale la empresa activa

1. Al entrar, el usuario elige empresa (o la cambia con `/select-company`). La web la guarda en `localStorage` (`conta_active_company_id`).
2. La web la manda en el encabezado `x-company-id` en cada llamada a la API de Financiera, y solo a ella (`web/src/lib/api.ts:33-41`). El canal de eventos en tiempo real, que no puede mandar encabezados, la manda como `?companyId=` (`api.ts:6`); `requireTenant` acepta las dos formas (`src/middlewares/tenant.middleware.ts:55-57`).

### Quién la comprueba

`requireTenant` (`src/middlewares/tenant.middleware.ts`):

- Sin empresa: 400 `COMPANY_ID_REQUIRED`.
- La empresa debe estar entre las del **token** del usuario (`companies`); si no, 403.
- La empresa debe existir y estar activa; si no, 403.
- Deja en `request.tenant` la empresa, el rol, los permisos y los productos de esa membresía.

### Cómo la respeta cada consulta

El middleware solo dice cuál es la empresa: **cada ruta** tiene que filtrar por ella. El código usa tres formas, todas válidas:

| Forma | Ejemplo |
|---|---|
| Buscar con la empresa en el filtro y responder 404 si no aparece | `findFirst({ where: { id, companyId } })` en `modules/payroll/payroll.routes.ts:354` |
| Buscar por id y comparar la empresa | `findUnique({ where: { id } })` y luego `existing.companyId !== companyId` → 404, en `modules/third-parties/third-parties.routes.ts:198-201` |
| Actualizar con la empresa en el filtro y revisar cuántas filas cambió | `updateMany({ where: { id, companyId, … } })` y `count !== 1` → error, en `modules/payroll/payroll.routes.ts:421-422` |

- Las listas siempre filtran: `findMany({ where: { companyId, … } })`.
- Los IDs que llegan en el cuerpo (una cuenta, un tercero, un centro de costo) se comprueban contra la empresa antes de usarlos ([invariantes](invariantes.md), regla 4).
- Algo de otra empresa responde **404**, no 403.
- Los eventos en tiempo real se publican por empresa, y suscribirse exige `authenticate` y `requireTenant` (`modules/realtime/realtime.routes.ts:7`).

### El superadministrador

Entra a cualquier empresa existente, aunque no sea miembro, con el rol `OWNER` y **todos** los permisos (`tenant.middleware.ts:68-124`). Sirve para dar soporte. Dos cosas a tener en cuenta:

- La lista de «todos los permisos» está escrita a mano en `tenant.middleware.ts:49-85`. Hoy coincide con los 35 del catálogo; un permiso nuevo hay que agregarlo también ahí.
- Lo que hace queda en la auditoría con su usuario real.
- No puede crear comprobantes si no existe también en `financiera.users`: comprobado en local el 2026-12-18 (P-40).

### La prueba

`accounting.test.ts:188` («Aislamiento Multiempresa y Control de Roles») comprueba dos cosas: que un usuario no entra a una empresa de la que no es miembro (403, `:230`) y que un `VIEWER` lee cuentas pero no las crea (`:243`). **No** prueba el caso más fino: estar en la empresa propia y pedir por su id un registro de otra. Requiere la base local; sin ejecutar en este PC ([pruebas_y_ejecucion](../02_Arquitectura/pruebas_y_ejecucion.md)).

## Por producto

- Cada membresía dice a qué productos entra el usuario: `FINANCIERA`, `COMUNICACIONES` (`productAccess`).
- En Financiera, `requirePermission` rechaza con 403 `PRODUCT_NOT_LICENSED` a quien no tenga `FINANCIERA` (`src/middlewares/rbac.middleware.ts:17`).
- En Comunicaciones, `requireActiveSubscription` y `requireModule('<herramienta>')` hacen lo mismo con sus módulos (`Comunicaciones/server/global-auth.js:87-98`).

## Entre bases

Cada producto tiene su base ([datos](../02_Arquitectura/datos.md)). No hay llaves foráneas entre ellas: se guardan los UUID de Identity. La API de Financiera también lee la base de Identity para validar sesiones (`src/lib/identity-prisma.ts`).

## En Comunicaciones

- **Chat y calendario:** cada petición indica la organización y el servidor comprueba que esté entre las del token del usuario (`resolveOrganization`, `Comunicaciones/server/corporate-chat.js:77-80`); los espacios de chat se comprueban contra su organización.
- **Herramientas DIAN:** cada ejecución (`ToolRun`) se guarda con la **primera** empresa del usuario, no con la activa (`Comunicaciones/server.js:215`). Para quien trabaja con varias empresas, el registro puede quedar a nombre de otra `[sin verificar]` corriendo (P-20).

## Límites

- **Nada en la base lo hace cumplir:** PostgreSQL no tiene políticas por fila. Si una ruta nueva olvida filtrar por `companyId`, nada la detiene. Por eso es lo primero que se revisa en una ruta nueva ([lista_de_salida](lista_de_salida.md)).
- **Los permisos viven en el token**, calculados al iniciar sesión. Lo que revoca un acceso es subir `sessionVersion` (al cambiar los permisos de un plan, por ejemplo); `[sin verificar]` si cambiar el rol de un miembro también la sube.
- **La empresa activa es del navegador:** dos pestañas comparten la misma `localStorage`.

## Ver también

- [invariantes](invariantes.md) — el resto de lo que toda ruta respeta
- [empresas_y_usuarios](../05_Modulos/empresas_y_usuarios.md) — membresías, roles y elección de empresa
- [restricciones](../01_Contexto/restricciones.md) — por qué el aislamiento es una regla dura
- [datos](../02_Arquitectura/datos.md) — qué modelos llevan `companyId`
- `app/Nuevos_Proyectos/Financiera/apps/api/src/middlewares/`
