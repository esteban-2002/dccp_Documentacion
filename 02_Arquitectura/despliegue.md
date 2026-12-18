---
resumen: "Cómo llega el código a producción: servidor Ubuntu en OCI, PM2, Cloudflared, el webhook automático (que no compila Financiera) y el build manual seguro con respaldo y migraciones."
tipo: arquitectura
origen: "código de app/ al commit 415e787 (ecosystem.config.cjs, DCCPWebHookGit/, scripts/); app/docs/SETUP-POSTGRES-OCI.md, INSTALACION_LINUX_OCI.md, DCCPWebHookGit/README.md y Comunicaciones/DEPLOY_LINUX.md como apoyo"
actualizado: 2026-12-18
revisado: 2026-12-18
verificado: false
---

# Despliegue

> [!IMPORTANT]
> Alejandro y Sergio no despliegan desde aquí. Esta nota explica cómo funciona para entender el sistema y no romperlo con un cambio. Lo que pasa en el servidor no se comprobó: sale del código y de los documentos `[sin verificar]` en producción.

## El servidor

- Ubuntu en Oracle Cloud (OCI). La app vive en `/home/dccp/Documents/DCCP` (`app/INSTALACION_LINUX_OCI.md`).
- **PM2** corre las 7 apps de `app/ecosystem.config.cjs`. En producción Financiera API e Identity corren compiladas (`dist/server.js`, `dist/identity-server.js`) y la web con `next start`. En desarrollo PM2 vigila cambios (`watch`).
- **Node 20** (D-06): `app/.nvmrc` dice `20` y PM2 arranca cada app con el Node que lo ejecuta (`interpreter: process.execPath`, `app/ecosystem.config.cjs:101`). Cambiar de versión es cambiar el Node del servidor, el `.nvmrc` y los `engines` de los `package.json` ([stack](stack.md)).
- **Un solo `.env`**, en la raíz de `app/`, para todos los proyectos. `ecosystem.config.cjs` lo carga con `dotenv` y se detiene si falta un puerto. Está ignorado por Git.
- **PostgreSQL** local del servidor con tres bases y un rol por servicio: `dccp_identity_app`, `dccp_financiera_app` y `dccp_comunicaciones_app` para correr, `dccp_migrator` solo para migrar y `dccp_owner` sin login como dueño. Se crean con `app/scripts/create-postgres-dbs.sh`.
- **Cloudflared** publica los subdominios sin abrir puertos. PostgreSQL y las API internas quedan en `127.0.0.1`.

| Dirección pública | Va a |
|---|---|
| `login.dccpsas.co` (y `/api/v1/*`) | `financiera-web` :3003 (e Identity :4001) |
| `financiera.dccpsas.co` | `financiera-api` :4000 |
| `comunicaciones.dccpsas.co` | `comunicaciones-web` :3001 |
| `dccpsas.co` | `dccp-web` :3000 |

Fuente de la tabla: `app/docs/SETUP-POSTGRES-OCI.md` §8. La configuración real del túnel no está en el repositorio.

## Dos maneras de desplegar

### 1. Automática: el webhook

`push` a `main` en GitHub → `POST /deploy` al webhook (:9001), que valida la firma → `app/DCCPWebHookGit/deploy.sh`:

1. `git fetch`, `git reset --hard origin/main` y `git clean -fd` (conserva `Nuevos_Proyectos/Comunicaciones/uploads/`). El servidor queda idéntico a GitHub; un cambio hecho a mano en el servidor se pierde.
2. `npm install` en la raíz y en Comunicaciones; `npm run check` y `node --check` de Comunicaciones.
3. Reinicia con PM2 seis apps: todas menos el propio webhook.

> [!WARNING]
> El webhook **no instala dependencias de Financiera, no la compila y no aplica migraciones**. Como PM2 corre Financiera desde `dist/` y `.next/`, un `push` que cambie Financiera reinicia el código viejo. Ver [abiertas](../06_Decisiones/abiertas.md), A-03.

### 2. Manual y completa: `build-production.sh`

`app/scripts/build-production.sh` (última versión: `cb4965c`, 2026-12-04). No hace `git pull`: el código ya debe estar actualizado. En orden:

1. Valida herramientas, el `.env` y que los DSN apunten a las tres bases autorizadas.
2. **Respalda las tres bases** con `pg_dump` en `.backups/pre-build/<fecha>/` (no se versiona).
3. Instala dependencias, genera Prisma y compila: `shared`, `api` y `web` de Financiera.
4. Aplica las migraciones pendientes con el rol migrador.
5. Reinicia PM2 y comprueba que cada proceso quedó registrado.

## Migraciones

- Cada base tiene su carpeta y nunca se mezclan: `app/prisma/migrations` (landing), `Comunicaciones/prisma/migrations`, `Financiera/prisma/identity/migrations` y `Financiera/prisma/financiera/migrations`.
- Se aplican con `prisma migrate deploy` (sin base *shadow*), siempre con los DSN `*_MIGRATOR_DATABASE_URL`, nunca con los de la app.
- `npm run db:migrate:all` (raíz, `scripts/migrate-all.sh`) aplica las cuatro en orden y compila `shared` y `api`.
- Un cambio de esquema necesita **las dos cosas**: la migración y regenerar el cliente Prisma antes de arrancar la API.

## Orden de arranque

Identity antes que Financiera y Comunicaciones, porque ambas le preguntan. Luego Financiera API, Comunicaciones, landing y la web (`app/docs/SETUP-POSTGRES-OCI.md` §7).

## Ver también

- [vision_general](vision_general.md) — qué hace cada una de las 7 apps
- [datos](datos.md) — las bases y sus esquemas
- [integraciones](integraciones.md) — los secretos y variables que necesita cada servicio
- [entorno_local](entorno_local.md) — cómo se monta lo mismo en este PC
- [pendientes](../08_Estado/pendientes.md) — riesgos del despliegue anotados
- `app/scripts/`, `app/DCCPWebHookGit/`
