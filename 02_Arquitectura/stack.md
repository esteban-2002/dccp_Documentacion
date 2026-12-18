---
resumen: "Tecnologías y versiones reales de cada proyecto de app/ (Node, Fastify, Next.js, Express, Prisma, PostgreSQL, pnpm, Go) y por qué se eligieron cuando se sabe."
tipo: arquitectura
origen: "package.json, lockfiles, .nvmrc, go.mod y manifest.json de app/ al commit 415e787; docs/PROPUESTA-UNIFICACION-DB-AUTENTICACION.md y Financiera/docs/payroll-architecture.md para los porqués"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Stack

Versiones declaradas en los `package.json` (el `^` acepta versiones menores más nuevas; las exactas quedan en los lockfiles). `Financiera/` abrevia `app/Nuevos_Proyectos/Financiera/`.

## Común

| Pieza | Versión | Dónde se fija |
|---|---|---|
| Node.js | 20 o superior. Producción fijada en 20 (commit `fb319f0`, 2026-12-07) | `app/.nvmrc`, `engines` de `app/package.json` y de `Financiera/apps/api/package.json` |
| PostgreSQL | Tres bases y un esquema extra (ver [datos](datos.md)). La versión del servidor de producción no está en el repositorio `[sin verificar]` | `app/docs/SETUP-POSTGRES-OCI.md` |
| Prisma (ORM) | 5.22 en los cuatro esquemas | cada `package.json` |
| Gestor de paquetes | npm en la raíz, Comunicaciones y LICENSE_API (`package-lock.json`); **pnpm 9.15.4** en Financiera (`pnpm-lock.yaml`, workspaces) | campo `packageManager` de `Financiera/package.json` |
| Procesos en producción | PM2, con las 7 apps de `app/ecosystem.config.cjs` | ver [despliegue](despliegue.md) |

## Por proyecto

| Proyecto | Tecnología | Dependencias clave |
|---|---|---|
| **Financiera API e Identity API** (`Financiera/apps/api/`) | TypeScript 5.7 estricto (`target` ES2022, módulos NodeNext) sobre **Fastify 5** | `@fastify/jwt`, `cookie`, `helmet`, `cors`, `rate-limit`; Prisma con dos clientes (contable e Identity, este generado en `src/generated/identity`); **Zod 4**; `bcryptjs`; `nodemailer` 10; `web-push` 4; `exceljs`; `qrcode`. Desarrollo con `tsx`; pruebas con **Vitest 4** |
| **Financiera web** (`Financiera/apps/web/`) | **Next.js 15.5** (App Router) con React 18.3 | Tailwind CSS 3.4, `lucide-react` (iconos), `clsx` y `tailwind-merge`; ESLint 8 con `eslint-config-next` |
| **Paquete compartido** (`Financiera/packages/shared/`) | TypeScript | Zod; catálogo de planes y permisos, PUC, tabla de retenciones, municipios, cálculo del DV |
| **Comunicaciones** (`app/Nuevos_Proyectos/Comunicaciones/`) | JavaScript (ESM) sobre **Express 4** | `exceljs`, `fast-xml-parser` 5 (XML UBL de la DIAN), `adm-zip`, `multer` (subida de archivos), Prisma |
| **API de licencias** (`app/Nuevos_Proyectos/LICENSE_API/`) | JavaScript sobre Express 4 | ninguna más |
| **Landing** (`app/server/`) | Servidor `http` de Node, sin framework | Prisma, `nodemailer` 10, `dotenv` y `dotenv-expand` |
| **Extensión de Chrome** (`Comunicaciones/DescargadorFacturas/`) | Manifest V3, versión 1.3.1 | — |
| **Host nativo de la extensión** (`DescargadorFacturas/NativeHost/`) | **Go 1.22**, para Windows | — |

> [!WARNING]
> El README de Financiera dice Next.js 14; el `package.json` dice 15.5.29. Manda el código.

## Por qué se eligió (lo que se sabe)

- **Prisma y PostgreSQL** para los tres productos: consultas parametrizadas (menos riesgo de inyección SQL), transacciones, restricciones únicas y concurrencia. Reemplazaron los archivos JSON que usaba Comunicaciones (`app/docs/PROPUESTA-UNIFICACION-DB-AUTENTICACION.md` §3). Ver [tomadas](../06_Decisiones/tomadas.md), D-01.
- **Monolito modular** en Financiera, con una cola Outbox para lo asíncrono, en vez de microservicios: conserva las transacciones ACID y reduce la complejidad operativa (`Financiera/docs/payroll-architecture.md`). D-02.
- **Node 20 fijo en producción:** el commit `fb319f0` lo fijó junto con PM2. El motivo exacto no está escrito `[sin verificar]`.
- Las demás elecciones (Fastify frente a Express, Next.js, Tailwind) no tienen el porqué documentado.

## Ver también

- [entorno_local](entorno_local.md) — las versiones de este PC y en qué difieren
- [pruebas_y_ejecucion](pruebas_y_ejecucion.md) — con qué comandos se corre cada proyecto
- [vision_general](vision_general.md) — cómo se conectan estas piezas
- [convenciones](../03_Reglas/convenciones.md) — lenguaje y estilo de cada proyecto
- `app/package.json`, `app/Nuevos_Proyectos/Financiera/package.json`
