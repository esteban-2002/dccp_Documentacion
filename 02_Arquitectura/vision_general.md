---
resumen: "Las piezas de la plataforma en ejecución: 7 procesos PM2, 3 bases, el login global de Identity, cómo se llaman entre sí y cómo llega un usuario a cada producto. Incluye la landing."
tipo: arquitectura
origen: "código de app/ al commit 415e787 (ecosystem.config.cjs, app.ts, identity-server.ts, lib/, server.js de Comunicaciones y LICENSE_API, next.config.mjs); app/docs/SETUP-POSTGRES-OCI.md §8 para las rutas públicas"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Visión general

## Los productos

| Producto | Qué es | Proceso PM2 | Puerto | Base |
|---|---|---|---|---|
| **Identity** | Login único, 2FA, empresas (organizaciones), miembros, planes, suscripciones, notificaciones. Emite el JWT que usan todos | `dccp-identity-api` | 4001 | `dccp_identity` |
| **Financiera** («Conta Cloud») | La contabilidad multiempresa: API y web | `financiera-api`, `financiera-web` | 4000, 3003 | `financiera` |
| **Comunicaciones** («ContaWeb») | Herramientas contables con archivos de la DIAN, chat y calendario corporativo | `comunicaciones-web` | 3001 | `dccp_comunicaciones` |
| **API de licencias** | Valida que la extensión de Chrome esté autorizada | `dccp-license-api` | 3002 | ninguna (pregunta a Comunicaciones) |
| **Landing** | Sitio público de DCCP y formulario de contacto | `dccp-web` | 3000 | `dccp_comunicaciones`, esquema `landing` |
| **Webhook** | Recibe el aviso de GitHub y despliega | `dccp-webhook-deploy` | 9001 | — |

Identity y Financiera son **el mismo código** (`app/Nuevos_Proyectos/Financiera/apps/api/`): `buildApp({ identityOnly: true })` monta solo las rutas de identidad y no abre la base contable (`src/app.ts:131-141`, `src/identity-server.ts`).

## Cómo se conectan

```mermaid
flowchart LR
  U[Navegador] --> CF[Cloudflared]
  CF -->|login.dccpsas.co| WEB[financiera-web :3003]
  CF -->|financiera.dccpsas.co| FIN[financiera-api :4000]
  CF -->|comunicaciones.dccpsas.co| COM[comunicaciones-web :3001]
  CF -->|dccpsas.co| LAN[dccp-web :3000]
  WEB -->|/identity-api/v1| IDN[dccp-identity-api :4001]
  WEB -->|/finance-api/v1| FIN
  IDN -->|internal: provisión y sincronización| FIN
  COM -->|internal: permisos, miembros, eventos| IDN
  LIC[dccp-license-api :3002] -->|internal: licencia| COM
  EXT[Extensión de Chrome] --> LIC
  EXT --> COM
  IDN --- DBI[(dccp_identity)]
  FIN --- DBF[(financiera)]
  COM --- DBC[(dccp_comunicaciones)]
  LAN --- DBC
```

- **El navegador no habla con las API directamente en `login.dccpsas.co`:** Next.js reescribe `/identity-api/v1/*` hacia el puerto 4001 y `/finance-api/v1/*` hacia el 4000 (`Financiera/apps/web/next.config.mjs`). El cliente de la web vive en `Financiera/apps/web/src/lib/api.ts`.
- **Identity → Financiera:** cuando se crea una empresa, cambia una suscripción o un miembro, Identity llama a `/api/v1/internal/organizations/*` de Financiera, que mantiene una copia de empresas y miembros para sus relaciones contables (`lib/finance-provision.ts`, `lib/financial-sync.ts`).
- **Comunicaciones → Identity:** pregunta los permisos de un usuario (`/api/v1/auth/internal/entitlement`), el directorio de miembros para el chat y reenvía los eventos en vivo de Identity (`Comunicaciones/server.js:144`, `server/corporate-chat.js:105`).
- **LICENSE_API → Comunicaciones:** en cada validación de la extensión pregunta a `/api/internal/extension/entitlement` (`LICENSE_API/server.js:70`).
- Las llamadas internas se protegen con secretos compartidos (`IDENTITY_SERVICE_SECRET`, `LICENSE_SERVICE_SECRET`). Entre bases **no hay llaves foráneas**: los productos se refieren a usuarios y empresas por su UUID.

## El login global

1. El usuario entra por `login.dccpsas.co` (pantalla `/login` de la web).
2. Identity valida la contraseña y, si la tiene, el código 2FA (TOTP).
3. Identity firma un JWT con emisor `dccp-identity` y audiencia `dccp-products`, y lo guarda en la cookie `token` (`modules/auth/global-auth.routes.ts:212,252`).
4. Cada producto verifica ese JWT con el mismo `JWT_SECRET`: Financiera en `middlewares/auth.middleware.ts`, Comunicaciones en `server/global-auth.js`. Si el producto o el módulo no está en la suscripción, responde 403.
5. Cambiar permisos o desactivar un usuario sube su `sessionVersion` y obliga a iniciar sesión de nuevo.

Comunicaciones ya no tiene login propio: sus rutas viejas responden 410 (`Comunicaciones/server.js:236`). Ver [tomadas](../06_Decisiones/tomadas.md), D-01.

## Eventos en vivo

Las pantallas abren conexiones SSE (`EventSource`) y reciben solo avisos de «algo cambió», sin datos; luego vuelven a pedir la información. Financiera publica por empresa después de cada escritura exitosa (`app.ts`, gancho `onResponse`); Identity, los cambios de acceso; Comunicaciones, el inicio y fin de cada herramienta y el chat.

## La landing

`app/server/app.js` sirve `app/public/` y atiende dos rutas: `GET /health` y `POST /api/contact`, que guarda el mensaje en `landing.contact_leads` y lo envía por correo a `CONTACT_EMAIL_TO` (`server/db.js`, `server/mailer.js`).

## Ver también

- [mapa_codigo](mapa_codigo.md) — dónde está cada pieza en `app/`
- [datos](datos.md) — qué guarda cada base
- [integraciones](integraciones.md) — servicios externos: DIAN, correo, push, extensión
- [despliegue](despliegue.md) — cómo llegan estas piezas al servidor
- [aislamiento](../03_Reglas/aislamiento.md) — cómo se separan los datos por empresa
- `app/ecosystem.config.cjs`
