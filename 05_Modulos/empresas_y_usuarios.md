---
resumen: "Empresas (organizaciones), usuarios y miembros: registro, login con 2FA, invitaciones, roles y permisos efectivos, productos por usuario, datos de la empresa y el portal. Vive en Identity; Financiera guarda una copia."
tipo: modulo
modulo: auth, identity, companies
codigo: ["app/Nuevos_Proyectos/Financiera/apps/api/src/modules/auth/global-auth.routes.ts", "app/Nuevos_Proyectos/Financiera/apps/api/src/modules/identity/organization-members.routes.ts", "app/Nuevos_Proyectos/Financiera/apps/api/src/modules/companies/companies.routes.ts", "app/Nuevos_Proyectos/Financiera/apps/web/src/components/company-settings/CompanySettingsPageView.tsx"]
origen: "código de app/ al commit 415e787; app/docs/PROPUESTA-UNIFICACION-DB-AUTENTICACION.md como apoyo"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Empresas y usuarios

En esta nota, `auth.ts` es `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/auth/global-auth.routes.ts`, `members.ts` es `…/modules/identity/organization-members.routes.ts`, `companies.ts` es `…/modules/companies/companies.routes.ts` y `test` es `Financiera/apps/api/tests/accounting.test.ts`.

## Para qué existe

Para que cada empresa cliente tenga sus usuarios, cada uno con su rol, sus permisos y los productos que puede usar, y entren todos por un solo login. Lo administra el administrador de cada empresa; por encima está el superadministrador ([planes_y_suscripciones](planes_y_suscripciones.md)).

## Reglas de negocio

1. **Un correo, una cuenta** en toda la plataforma (`auth.ts:289`). El registro crea el usuario, la organización y su membresía como `CLIENT_ADMIN` (`auth.ts:285-335`, `:307`) y la aprovisiona en Financiera con el PUC y los periodos.
2. **Login:** contraseña con bcrypt; si tiene 2FA, un token temporal de 5 minutos y luego el código TOTP o un código de respaldo (`auth.ts:336-375`). La sesión dura **7 días** (JWT y cookie `token`, `auth.ts:68`, `:223`). Pruebas `test:1189-1445`.
3. **2FA:** al activarlo se generan una clave, un código QR y **8 códigos de respaldo**; desactivarlo pide la contraseña (`auth.ts:417-446`).
4. **Roles de cliente:** `CLIENT_ADMIN` (administrador de usuarios) y `CLIENT_USER`; desde la empresa solo se crean esos dos (`members.ts:256`, `:362`). La empresa debe conservar al menos un administrador activo (`members.ts:379`, `:612`), y el propietario no se cambia ni se desactiva (`members.ts:359`). Los roles viejos (`OWNER`, `ADMIN`, `ACCOUNTANT`, `ASSISTANT`, `VIEWER`) siguen existiendo.
5. **Permisos efectivos** = (los del rol + los personalizados de la membresía) ∩ los del plan de la empresa; el superadministrador y `GLOBAL_ADMIN` los tienen todos — `auth.ts:119-132`.
6. **Productos por usuario:** cada membresía dice a qué productos entra (Financiera, Comunicaciones), y nunca más de los que contrató la empresa (`members.ts:218`, `:284`, `:372`; `auth.ts:133-140`).
7. **Cupos:** sin suscripción activa no se invita ni crea a nadie; sin cupo libre tampoco, hasta comprar licencias (`members.ts:213-232`, `:262-294`). Pruebas `test:1446-1594`.
8. **Invitaciones** por enlace, que vence a las 72 horas (`members.ts:236`); la plataforma devuelve el enlace para que el administrador lo entregue. Se acepta con una contraseña inicial (`auth.ts:258-284`).
9. **La empresa activa** se elige al entrar o con `/select-company`; cada llamada contable la envía en `x-company-id` ([aislamiento](../03_Reglas/aislamiento.md)).
10. **Contraseña inicial y cambio:** mínimo 8 caracteres (`companies.ts:325`, `:498`).

## Cómo está construido

**Dónde vive:** las rutas de `auth.ts` y `members.ts` corren en **Identity** (:4001). Las de `companies.ts` corren en Financiera; la web solo usa de ellas `PATCH /companies/:id` (datos de la empresa). Miembros y suscripción los pide a `/organizations/*` de Identity.

**Pantallas:** `/login`, `/register`, `/accept-invitation`, `/portal` (elegir producto y preferencias de notificación), `/users` (consola de acceso: superadministrador o administrador de cliente), `/company/settings` y `/profile` (ambas con `CompanySettingsPageView.tsx`, 1917 líneas).

| Método | Ruta | Qué hace | Permiso |
|---|---|---|---|
| POST | `/api/v1/auth/register`, `/login`, `/verify-2fa`, `/logout`, `/select-company` | Registro, entrada y salida | sesión |
| POST | `/api/v1/auth/change-password`, `/2fa/setup`, `/2fa/enable`, `/2fa/disable` | Seguridad de la cuenta | sesión |
| POST | `/api/v1/auth/invitations/accept` | Aceptar una invitación | enlace |
| GET | `/api/v1/auth/me`, `/internal/entitlement`, `/internal/session` | Sesión actual y consultas internas | sesión o secreto interno |
| GET, POST, PATCH | `/api/v1/organizations/:id/members…`, `/invitations`, `/set-password` | Miembros de la empresa | `users.manage` (revisado dentro, `members.ts:92`) |
| PATCH | `/api/v1/companies/:id` | Datos de la empresa | `companies.update` |

## Lo que falta o no está claro

- **P-16:** `companies.ts` repite miembros y suscripción sobre la copia de Financiera (`/companies/:id/members`, `/subscription…`), que **solo usan las pruebas**; la web usa las de Identity. Tiene que ver con A-02 (`passwordHash` en `financiera.users`). Ver [abiertas](../06_Decisiones/abiertas.md).
- **P-22:** Las pruebas de login y registro usan `/api/v1/auth` sobre la app de Financiera, que ya no monta esas rutas ([pruebas_y_ejecucion](../02_Arquitectura/pruebas_y_ejecucion.md)).

## Ver también

- [planes_y_suscripciones](planes_y_suscripciones.md) — planes, cupos, superadministrador
- [vision_general](../02_Arquitectura/vision_general.md) — el login global y cómo lo verifican los productos
- [invariantes](../03_Reglas/invariantes.md) — autenticación y permisos en cada ruta
- [datos](../02_Arquitectura/datos.md) — las tablas de `dccp_identity`
- [periodos](periodos.md) — un efecto del rol `CLIENT_ADMIN` (A-09)
- `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/identity/`
