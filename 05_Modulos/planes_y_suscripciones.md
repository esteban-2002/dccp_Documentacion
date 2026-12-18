---
resumen: "Planes comerciales, permisos por plan, suscripción de cada empresa (productos, módulos, cupos de usuarios) y la consola del superadministrador para clientes, planes y administradores globales."
tipo: modulo
modulo: superadmin, subscription
codigo: ["app/Nuevos_Proyectos/Financiera/apps/api/src/modules/superadmin/superadmin.routes.ts", "app/Nuevos_Proyectos/Financiera/apps/api/src/modules/identity/organization-members.routes.ts", "app/Nuevos_Proyectos/Financiera/apps/api/src/lib/plan-access.ts", "app/Nuevos_Proyectos/Financiera/packages/shared/src/constants/"]
origen: "código de app/ al commit 415e787; app/docs/REVISION_PERMISOS_PLANES_SUPERADMIN.md (vigente) y GESTION_PERMISOS_PLANES_SUPERADMIN.md (histórico)"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Planes y suscripciones

En esta nota, `superadmin.ts` es `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/superadmin/superadmin.routes.ts`, `members.ts` es `…/modules/identity/organization-members.routes.ts` y `constants/` es `Financiera/packages/shared/src/constants/`.

## Para qué existe

Así gana dinero DCCP: cada empresa cliente contrata un plan que define qué productos y módulos puede usar y cuántos usuarios incluye. El superadministrador (la gente de DCCP) crea los clientes, ajusta planes y cupos y ve el estado de la plataforma.

## Reglas de negocio

1. **Catálogo de planes con código de dos dígitos** (`01` a `99`; la base lo exige con `plans_code_numeric_check`). Los tres por defecto en el código (`constants/index.ts:204-275`): `01` Emprendedor, $59.000 al mes, 1 usuario, $35.000 por usuario extra; `02` Profesional, $129.000, 3 usuarios, $30.000; `03` Empresarial, $249.000, 10 usuarios, $25.000. El catálogo real vive en la base y lo edita el superadministrador `[sin verificar]` cuánto difiere.
2. **No existe un plan Básico**, aunque el documento comercial lo menciona (A-05).
3. **Permisos por plan:** cada plan guarda la lista de permisos que habilita; los efectivos de un usuario son los de su rol recortados por los del plan ([empresas_y_usuarios](empresas_y_usuarios.md), regla 5). `permissionPolicyVersion = 0` conserva los accesos de antes; guardar permisos explícitos pasa a 1 (`lib/plan-access.ts`). Plantillas Básico, Emprendedor y Empresarial en `constants/plan-permissions.ts` (18, 30 y 39 permisos según la revisión).
4. **Tres permisos de administración siempre incluidos:** `companies.read`, `companies.update`, `users.manage` (`PLAN_ADMIN_PERMISSIONS`).
5. **Módulos de Comunicaciones por plan:** `tool.organize-dian`, `tool.organize-zip`, `tool.download-facturas`, `tool.causacion-xml`, `tool.corporate` → filas de `ProductEntitlement`. Corporate está en todos los planes desde el 2026-10-30 (D-04).
6. **Cambiar los permisos de un plan** actualiza los accesos de sus suscripciones y revoca las sesiones de sus usuarios (suben `sessionVersion`): deben volver a entrar.
7. **No se desactiva ni borra un plan con suscripciones activas** (`superadmin.ts:167`, `:192`).
8. **Cupos:** comprar usuarios extra (`/subscription/buy-users`) suma licencias con su propia fecha de vencimiento. **Bajar de plan** cuando sobran usuarios obliga a elegir: pagar licencias para conservarlos o elegir exactamente cuáles desactivar (`members.ts:595-612`).
9. **Clientes desde el superadministrador:** NIT único (`superadmin.ts:244`), administrador con contraseña inicial, reenvío del correo de bienvenida, cambio de estado y borrado completo. Debe quedar al menos un administrador global activo (`superadmin.ts:383`).
10. **Acceso:** las rutas de `superadmin.ts` exigen ser administrador global (`superadmin.ts:89-90`).

## Cómo está construido

**Pantallas:** `/superadmin` (clientes y tablero, 1762 líneas), `/superadmin/plans` (editor con `PlanPermissionsEditor.tsx`), `/superadmin/audit`, y `/subscription` (`SubscriptionContent.tsx`) para la empresa.

| Método | Ruta | Qué hace | Quién |
|---|---|---|---|
| GET, POST, PATCH, DELETE | `/api/v1/superadmin/plans…` | Catálogo de planes | administrador global |
| GET | `/api/v1/superadmin/dashboard`, `/clients`, `/subscriptions`, `/audit` | Tablero, clientes, suscripciones, auditoría | igual |
| POST, PUT, PATCH, DELETE | `/api/v1/superadmin/clients…` | Alta, edición, plan, contraseña del administrador, estado, borrado | igual |
| POST, PATCH | `/api/v1/superadmin/global-admins…` | Administradores globales | igual |
| GET, PATCH, POST | `/api/v1/organizations/:id/subscription`, `/products`, `/buy-users`, `/change-plan` | La suscripción de una empresa | administrador de la empresa |

Pruebas: `tests/plan-permissions.test.ts` (42, con **3 que fallan** por estar desactualizadas, ver [pruebas_y_ejecucion](../02_Arquitectura/pruebas_y_ejecucion.md)) y `accounting.test.ts:1446-1594` y `:1595` en adelante.

## Lo que falta o no está claro

- A-05: ¿existe comercialmente el plan Básico? A-06: el PDF comercial de los paquetes no está en el repositorio.
- **P-15:** Los permisos `concepts.read` y `concepts.write` están en las plantillas pero ninguna ruta los revisa ([conceptos_y_retenciones](conceptos_y_retenciones.md)).
- **P-28:** No hay pasarela de pago: comprar licencias o cambiar de plan no cobra nada `[sin verificar]`.

## Ver también

- [empresas_y_usuarios](empresas_y_usuarios.md) — roles, permisos efectivos y miembros
- [tomadas](../06_Decisiones/tomadas.md) — D-03 (permisos por plan) y D-04 (Corporate)
- [herramientas_dian](herramientas_dian.md) — los módulos de Comunicaciones que habilita el plan
- [invariantes](../03_Reglas/invariantes.md) — cómo se revisa un permiso en cada ruta
- `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/superadmin/`
