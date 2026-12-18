---
resumen: "Inventario de la migración de la documentación: punto de partida, ficha, código, documentos existentes y su destino."
tipo: estado
origen: "plan_documentacion_inteligente.md (C:/Users/Alejandro/Documents/00 Obsidian Alpha/05 CONOCIMIENTO/Sistema_Documentacion/), ejecutado desde 2026-12-17"
actualizado: 2026-12-18
revisado: 2026-12-17
---

# Inventario de la migración

> [!NOTE]
> Si un chat se corta, el siguiente agente lee *Estado de la ejecución* y retoma en la primera fase sin marcar. El plan vive en la bóveda de Alejandro, en la ruta de `origen`; su copia al terminar está en esta carpeta: `plan_documentacion_inteligente.md`.

## Estado de la ejecución

- [x] F0 Ficha (2026-12-17)
- [x] F1 Inventario (2026-12-17, veredictos y módulos aprobados por Alejandro)
- [x] F2 Esqueleto (2026-12-17, aprobado por Alejandro: [esqueleto](esqueleto.md))
- [x] F3 Routers (2026-12-17): `AGENTS.md`, `CLAUDE.md`, índice, `documentacion`, tres protocolos y sus comandos, plantillas, `Aprendizaje/` (README, ruta, plantillas), `.gitignore`, `.gitattributes`, `.obsidian/app.json`. Fuera del repo: `dccp/CLAUDE.md` y el enlace `dccp/.claude/commands`. Falta confirmar que los comandos aparecen en el menú `/` de Claude Code
- [x] F4 Arquitectura (2026-12-17): las 8 notas de `02_Arquitectura/`. Falta correr `accounting.test.ts` y la app, que esperan las bases locales (las crea Alejandro con la contraseña de `postgres`; ver `entorno_local.md`)
- [x] F5 Módulos (2026-12-17; estilo aprobado por Alejandro en la Parada 3): [x] comprobantes · plan_de_cuentas · terceros · conceptos_y_retenciones · periodos · reportes · tesoreria · carga_masiva · facturacion_y_cartera · bancos · inventarios · activos_fijos · presupuestos · impuestos · nomina · empresas_y_usuarios · planes_y_suscripciones · herramientas_dian · descargador_facturas · corporate
- [x] F6 Contexto, reglas, decisiones y estado (2026-12-17): `01_Contexto` (4), `03_Reglas` (6 nuevas), `04_Diseno/sistema_visual`, `06_Decisiones` (2), `08_Estado` (3). Numeró A-10 y P-17 a P-39, y puso el `P-NN` en las notas de módulo. Aprobada por Alejandro el 2026-12-18
- F7 README de código: **no aplica** (ver *Adaptaciones*)
- [x] F8 Archivo (2026-12-18): **adaptada**, no se mueve nada de `app/`; se escribió `equivalencias.md` (19 documentos, guías de Alejandro, nombres viejos, contradicciones e identificadores). Los pasos 4 y 5 del plan (corregir enlaces a rutas viejas y proponer un README raíz) no aplican: nada se movió y el README es de Juan (P-39)
- [x] F9 Verificación (2026-12-18): ver *Verificación* abajo
- [x] F10 Entrega (2026-12-18): plan copiado a esta carpeta, fila en la bitácora y resumen entregado en el chat. **Migración terminada**

## Adaptaciones al plan

Las cuatro primeras son obligatorias por la regla de Juan (ningún archivo de IA ni de esta documentación dentro de `app/`). Las demás las pidió Alejandro el 2026-12-17.

| Del plan | Aquí | Por qué |
|---|---|---|
| Router corto `AGENTS.md` en cada repositorio de código (anexo B) | No se crea | Nada de IA dentro de `app/` |
| F7: `README.md` en las carpetas de código | No se hace. Lo cubre `02_Arquitectura/mapa_codigo.md` | No se escribe en `app/` |
| F8: mover los documentos viejos con `git mv` | No se mueven. `equivalencias.md` apunta a su ruta en `app/` | Son de Juan y del resto del equipo |
| `CLAUDE.md` en la raíz del espacio de trabajo | `dccp/CLAUDE.md` con `@dccp_Documentacion/AGENTS.md`, sin versionar | `dccp/` no es un repositorio |
| Estructura 01 a 09 | Se agrega una carpeta de aprendizaje (conceptos, recorridos por el código, sesiones). Queda **escondida**: el router la pone en *Lo que no se lee salvo que te lo pidan* y solo se usa cuando Alejandro activa el protocolo de aprendizaje. El nombre y la ubicación se proponen en F2 | La documentación también sirve para que Alejandro aprenda, sin que un agente la lea en las tareas normales |
| Un protocolo (`actualizar_contexto`) | Varios protocolos, cada uno con su comando de Claude Code: actualizar la documentación, aprendizaje, pruebas y otro que Alejandro dirá después | Pedido de Alejandro |
| Sin commits durante el plan | Commits y push en `dccp_Documentacion` al cerrar cada fase. En `app/` nada | Es el repositorio de Alejandro y Sergio |

## Punto de partida (2026-12-17)

| Repositorio | Carpeta | Rama | Commit | Cambios sin commit |
|---|---|---|---|---|
| `contadordccp-ctrl/dccp_WebApp` | `app/` | `main` | `415e787` 2026-12-15 «Refine corporate and accounting interface» | Ninguno |
| `esteban-2002/dccp_Documentacion` | `dccp_Documentacion/` | `main` | Sin commits (repositorio vacío) | Este inventario |

En `app/`: 131 commits desde 2026-06-26 (`88edb1c` «Refactor Inicial»). Las ramas `Cambios10092026` y `cambios11092026` son de 2026-09-11 y ya están integradas en `main` (0 commits propios).

## Ficha

Cerrada el 2026-12-17. Alejandro aceptó lo deducido (**D**) y respondió el resto (**R**). Lo que sigue abierto (**P**) pasa a `06_Decisiones/abiertas.md` en F6.

| # | Dato | Respuesta de Alejandro (2026-12-17) |
|---|---|---|
| 1, 4, 7, 10, 13, 15 | Lo deducido | Aceptado tal cual (tabla de abajo) |
| 2 | Documentos fuera del repositorio | No hay |
| 5 | Equipo | Sergio Martinez es el socio de Alejandro y el autor de casi todo el código. Juan es el cliente y dueño del repositorio. Los otros desarrolladores no importan para la documentación. **P:** quién decide qué |
| 6 | Documentos vigentes | No lo sabe: el agente los juzga contra el código en F1 |
| 8 | Seguimiento | Hoy nada. Más adelante, un Notion o un Trello compartido entre Alejandro y Sergio. `08_Estado/trabajo.md` no se crea todavía |
| 9 | Git | `dccp_Documentacion`: commits y push permitidos. `app/`: solo lectura |
| 11 | IA | Alejandro usa Claude Code. No se sabe qué usa Sergio |
| 12 | Obsidian | Sí, Alejandro abrirá la documentación en Obsidian |
| 14 | Permisos | Puede instalar lo que haga falta para correr el proyecto y las pruebas. F7 y F8 no aplican |
| Aprendizaje | Quién la ve | Sergio puede verla. Debe quedar escondida para los agentes y usarse solo cuando Alejandro active el protocolo de aprendizaje |
| Aprendizaje | Qué primero | Contabilidad y stack a la vez, al ritmo de los módulos (valor por defecto aceptado) |

Borrador original de la Parada 0 (**D** = deducido · **P** = pregunta · **R** = respondido):

| # | Dato | Valor | Estado |
|---|---|---|---|
| 1 | Proyecto | Plataforma DCCP (`dccpsas.co`) para contadores y sus empresas cliente. Piezas: landing DCCP Web; **Financiera** («Conta Cloud»: contabilidad SaaS multiempresa para Colombia, PUC y NIIF); **Comunicaciones** («ContaWeb»: herramientas contables con archivos de la DIAN, cargas a World Office, chat corporativo); **Identity** (login, planes, suscripciones); **LICENSE_API** (licencias de la extensión de Chrome). Etapa: parece producción (servidor OCI, PM2, `login.dccpsas.co`) | D |
| 2 | Carpetas | Espacio de trabajo: `dccp/`. Código: `dccp/app/`. Documentación existente: 19 archivos dentro de `app/` (tabla *Documentos*). Falta saber si hay documentos fuera del repositorio (Word, PDF, Drive, Notion, WhatsApp) | D + P |
| 3 | Dónde vive la documentación nueva | Opción b: repositorio propio y privado `esteban-2002/dccp_Documentacion`, en `dccp/dccp_Documentacion/` | R (2026-12-17) |
| 4 | Idioma | Documentación en español. Código: identificadores en inglés (`journal-entries`, `third-parties`, `payroll`); interfaz, comentarios y README en español; commits mezclados. El glosario cruza ambos | D |
| 5 | Equipo | Autores en git: Sergio Martinez (109 commits, con dos nombres) y Juan (22 commits, con tres nombres). Falta: si Sergio Martinez es el socio de Alejandro, quiénes son los otros desarrolladores y quién decide | P |
| 6 | Documentos vigentes y muertos | — | P (obligatoria) |
| 7 | Lo que manda sobre todo | Normativa contable y tributaria colombiana: PUC, NIIF, DIAN (facturación y nómina electrónica, DV módulo 11), según los README. Falta saber si hay contrato o reglas de Juan que manden | D + P |
| 8 | Seguimiento del trabajo | Los commits no citan tickets ni historias | P |
| 9 | Git | `app/`: solo `main` está activa y los commits recientes van directo a `main`; la guía del proyecto pide ramas y PR. `dccp_Documentacion/`: sin commits durante el plan salvo que Alejandro lo pida | D + P |
| 10 | No se toca sin preguntar | Todo `app/` (solo lectura), `.env`, bases de datos, instalar dependencias | D |
| 11 | Herramientas de IA | Ningún archivo de IA en `app/`. Alejandro usa Claude Code. Falta saber si Sergio usará alguna herramienta que lea esta documentación | P |
| 12 | Obsidian | El plan vive en la bóveda de Obsidian de Alejandro. Falta saber si abrirá `dccp_Documentacion/` en Obsidian | P |
| 13 | Secretos | En `app/`: `.env` y `.env.*` (ignorados; hoy no existe ninguno), `*.pem`, `*.key`, `.backups/`, `Nuevos_Proyectos/Comunicaciones/Historico/` (ignorado: datos de ejemplo), adjuntos del chat. `Nuevos_Proyectos/Financiera/README.md` trae las credenciales demo de la semilla: no se copian | D (obligatoria) |
| 14 | Permisos | Ejecutar pruebas exige `pnpm` (no instalado) y `npm install`: por defecto quedan «sin ejecutar». F7 y F8 no aplican | P (obligatoria) |
| 15 | Tareas comunes | Deducidas de los últimos 40 commits: 1) crear o cambiar una pantalla de Financiera (facturas, comprobantes, barra lateral); 2) cambiar un módulo de la API de Financiera con su migración Prisma; 3) permisos por plan y pantalla (superadmin, Identity); 4) Comunicaciones: herramientas DIAN, chat, calendario; 5) la extensión de Chrome que descarga facturas; 6) despliegue: PM2, webhook, variables de entorno, versión de Node | D |

## Código (vista rápida; el detalle es F1)

```text
app/
├── public/, server/        → landing DCCP Web: Node sin framework, formulario de contacto (puerto 3000)
├── prisma/                 → 1 modelo (contactos de la landing)
├── scripts/                → build de producción, creación de bases, migraciones
├── DCCPWebHookGit/         → webhook de despliegue desde GitHub
├── ecosystem.config.cjs    → PM2: 7 apps (dccp-web, comunicaciones-web, dccp-license-api,
│                             dccp-identity-api, financiera-api, financiera-web, dccp-webhook-deploy)
├── docs/                   → documentos de Juan (no confundir con este repositorio)
└── Nuevos_Proyectos/
    ├── Financiera/         → monorepo pnpm
    │   ├── apps/api/       → Fastify + TypeScript: Financiera (4000) e Identity (4001); 18 carpetas en src/modules
    │   ├── apps/web/       → Next.js 14 + Tailwind (3003)
    │   ├── packages/shared → esquemas Zod y PUC
    │   ├── prisma/         → financiera: 49 modelos, 34 migraciones · identity: 12 modelos, 10 migraciones
    │   └── docs/           → 6 documentos técnicos
    ├── Comunicaciones/     → Express (3001), chat corporativo, herramientas DIAN, Prisma (6 modelos, 5 migraciones)
    │   └── DescargadorFacturas/ → extensión de Chrome + host nativo en Go
    └── LICENSE_API/        → Express (3002), valida licencias de la extensión
```

- **Pruebas:** 6 archivos Vitest en `Financiera/apps/api/tests/`. No hay pruebas en Comunicaciones, LICENSE_API ni la landing.
- **Linter:** solo `.eslintrc.json` en `Financiera/apps/web/`.
- **Rutas:** cada carpeta de `apps/api/src/modules` es casi siempre **un solo archivo `*.routes.ts`** que contiene rutas, validación y lógica (no hay capas de servicio). `app.ts` las monta bajo `/api/v1/<módulo>` (líneas 133–158). `operations.routes.ts` concentra 70 endpoints de seis áreas distintas.

### Módulos candidatos (se agrupan en F2)

Un módulo es una capacidad que un usuario nombraría. Son 23 candidatos: el plan pide entre 5 y 20, así que en F2 se propone cómo agruparlos.

| # | Candidato | API (`Financiera/apps/api/src/modules/` salvo que diga otra cosa) | Pantallas o UI | Endpoints |
|---|---|---|---|---|
| 1 | Plan de cuentas (PUC) | `accounts/`, `lib/puc-seeder.ts`, PUC en `packages/shared` | `/accounts`, `AccountCombobox.tsx` | 6 |
| 2 | Comprobantes | `journal-entries/` | `/journal-entries/*`, `components/journal-entries/` | 8 |
| 3 | Terceros | `third-parties/` | `/third-parties`, `ColombiaLocationFields.tsx` | 4 |
| 4 | Conceptos contables (retenciones) | `concepts/` | `/concepts` | 6 |
| 5 | Periodos | `periods/`, `lib/periods.ts` | `/periods` | 4 |
| 6 | Reportes | `reports/` (`reports.routes.ts` 2292 líneas con `reports.pdf.ts`) | `/reports`, `/dashboard` | 20 |
| 7 | Tesorería | `treasury/` | `/treasury` | 9 |
| 8 | Carga masiva | `masivos/` + `outputs/plantilla-carga-contable/` | `/masivos`, `/masivos/importar` | 3 |
| 9 | Auditoría | `audit/`, `lib/audit.ts` | `/audit` | 1 |
| 10 | Facturación y cartera | `operations/` (facturas, pagos, acuerdos, cartera, documentos electrónicos, proveedor tecnológico, centros de costo) | `/operations`, `SalesInvoiceForm.tsx` | 24 |
| 11 | Bancos y conciliación | `operations/` (cuentas, movimientos, conciliación) | pestaña `banking` | 7 |
| 12 | Inventario | `operations/` (productos, bodegas, movimientos, traslados, conteos) | pestaña `inventory` | 11 |
| 13 | Activos fijos | `operations/` + `fixed-assets.ts` | pestaña `assets` | 11 |
| 14 | Presupuestos | `operations/` | pestaña `budgets` | 3 |
| 15 | Impuestos | `operations/` (periodos tributarios, resumen, exógena) | pestaña `taxes` | 6 |
| 16 | Nómina | `payroll/` (27) **y** parte de `operations/` (empleados, periodos, liquidaciones) | pestaña `payroll` | 33 |
| 17 | Empresas, usuarios y suscripciones | `companies/`, `identity/`, `auth/` (registro, invitaciones) | `/company/settings`, `/users`, `/subscription`, `/register`, `/accept-invitation` | ≈30 |
| 18 | Superadmin y planes | `superadmin/`, catálogo en `packages/shared/src/constants` | `/superadmin`, `/superadmin/plans`, `/superadmin/audit` | 17 |
| 19 | Notificaciones push | `notifications/` | `NotificationPreferences.tsx` | 6 |
| 20 | Herramientas contables DIAN | `Comunicaciones/server.js` (`/api/tools/*`, `/api/causacion/*`) | `Comunicaciones/public/` | 6 |
| 21 | Descargador de facturas | `Comunicaciones/DescargadorFacturas/` (extensión + host en Go), `LICENSE_API/`, `/api/extension/*` | extensión de Chrome | 4 |
| 22 | Corporate (chat y calendario) | `Comunicaciones/server/corporate-chat.js` | `/corporate`, `/corporate/calendar` | — |
| 23 | Landing | `server/`, `public/`, `prisma/` (raíz) | `dccpsas.co` | 2 |

Pantallas sin ubicar todavía: `/accounting`, `/billing`, `/portal`, `/profile`, `/journal-entries/new_v1` y la raíz `app/page.tsx`.

### Piezas compartidas (no son módulos)

- **Autenticación y permisos:** `middlewares/auth.middleware.ts` (JWT por `Authorization: Bearer` o cookie `token`), `rbac.middleware.ts` (`requirePermission`), `tenant.middleware.ts` (`requireTenant`, empresa activa por `x-company-id`).
- **Errores:** `plugins/error-handler.plugin.ts` y `AppError`.
- **Tiempo real:** `realtime/` en Financiera y `server/realtime.js` en Comunicaciones (SSE).
- **Entre servicios:** `internal/` (aprovisionamiento y sincronización con Identity, protegido por `IDENTITY_SERVICE_SECRET`).
- **Librerías:** `lib/` (Prisma de cada base, correo, TOTP, contraseñas, respaldos con `pg_dump`, sincronización financiera).
- **Despliegue:** `ecosystem.config.cjs`, `scripts/`, `DCCPWebHookGit/`.

## Documentos

Veredicto contra el código al commit `415e787`. Ningún documento trae secretos reales; dos traen datos que no se copian (marcados con ⚠).

| Ruta (en `app/`) | Fecha | Tema | Veredicto | Evidencia | Destino |
|---|---|---|---|---|---|
| `README.md` | 2026-10-06 | Landing, PM2, build de producción | Parcial | Sí: `/health` y `/api/contact` (`server/app.js:185,195`), `scripts/build-production.sh`. No: dice que PM2 levanta dos apps; son siete | `despliegue`, `pruebas_y_ejecucion`, módulo Landing |
| `INSTALACION_LINUX_OCI.md` | 2026-09-10 | Preparar el servidor Ubuntu | Parcial | Sí: Node 20, PM2. No: crea `dccp_user`/`dccp_db` (hoy son tres bases con roles); dice que `db:init` crea la tabla, pero `scripts/init-db.js` solo verifica la conexión. ⚠ trae el correo personal de Juan en un ejemplo | `despliegue` |
| `DCCPWebHookGit/README.md` | 2026-09-10 | Webhook de despliegue | Parcial | Sí: puerto 9001 (`webhook.js:16`), `git reset --hard`, `npm install`, `npm run check`. No dice que `deploy.sh` también hace `git clean -fd` ni que **no compila Financiera** | `despliegue` |
| `docs/API-PROVEEDOR-TECNOLOGICO.md` | 2026-09-10 | Contrato con el proveedor de facturación electrónica | Vigente | Los 7 endpoints existen en `operations.routes.ts`; `PendingTechnologyProviderAdapter` en `technology-provider.ts:55` | Módulo Facturación, `integraciones` |
| `docs/GESTION_PERMISOS_PLANES_SUPERADMIN.md` | 2026-10-30 | Propuesta de permisos por plan | Histórico | La corrige y reemplaza `REVISION_...`; usa códigos de plan viejos (`PLAN_EMPRENDEDOR`); hoy son `01`–`03` (`packages/shared/src/constants/index.ts:204`). Su fuente es un PDF comercial que no está en el repositorio | `tomadas`; la matriz plan ↔ módulos, a `01_Contexto` con `[sin verificar]` |
| `docs/PROPUESTA-UNIFICACION-DB-AUTENTICACION.md` | 2026-09-21 | Por qué tres bases y un login global | Histórico | Implementada casi entera: tablas de `dccp_identity` existen (`prisma/identity/schema.prisma`), Comunicaciones responde 410 a su login viejo (`server.js:236`). Lo que no se hizo: ver contradicción 2 | `vision_general`, `tomadas` |
| `docs/REVISION_PERMISOS_PLANES_SUPERADMIN.md` | 2026-10-30 | Registro de la implementación de permisos por plan | Vigente | `permissionPolicyVersion` (`identity/schema.prisma:106`), migraciones `0007`–`0009` de Identity, códigos `01`–`03`. Desactualizado en un punto: dice que el chat usa datos de demostración en memoria | Módulo Superadmin y planes, `tomadas` |
| `docs/SETUP-POSTGRES-OCI.md` | 2026-09-21 | Crear las tres bases, roles y migraciones | Vigente | `scripts/create-postgres-dbs.sh`, `db:migrate:all`, `prisma:seed:identity`, `pnpm@9.15.4` existen. El paso 7 tiene un párrafo metido en medio de la lista | `despliegue`, `entorno_local` |
| `outputs/plantilla-carga-contable/GUIA_CARGA_CONTABLE_PLANO.md` | 2026-09-16 | Formato del CSV de carga masiva | Vigente | La plantilla CSV existe a su lado; `masivos.routes.ts` procesa `registro_tipo` y `ACTIVO_FIJO`; endpoints `import/template`, `preview`, `commit` | Módulo Carga masiva |
| `Nuevos_Proyectos/Financiera/README.md` | 2026-11-06 | Visión general de Financiera | Parcial | Sí: stack, puertos, comandos `pnpm`. No: la estructura dice `prisma/schema.prisma` (hoy hay dos esquemas) y lista 8 módulos (hay 18). ⚠ trae credenciales demo de la semilla | `stack`, `vision_general`, `pruebas_y_ejecucion` |
| `Nuevos_Proyectos/Financiera/docs/accounting-rules.md` | 2026-08-26 | Reglas contables | Parcial | Sí: clases del PUC (`enum AccountType`), reapertura solo OWNER/ADMIN (`periods.routes.ts:163`), partida doble (pruebas). No: contradicción 1 | Módulos Comprobantes, Plan de cuentas, Periodos; aprendizaje |
| `Nuevos_Proyectos/Financiera/docs/api.md` | 2026-08-28 | Endpoints | Parcial | Sí: cuentas, terceros, comprobantes, periodos. No: `POST /companies` no existe; no menciona la cookie `token`; documenta unos 25 de los ≈230 endpoints de la API | Tablas de endpoints de cada módulo |
| `Nuevos_Proyectos/Financiera/docs/architecture.md` | 2026-09-16 | Multiempresa, roles, consecutivos | Parcial | Sí: `requireTenant` con `x-company-id` (`tenant.middleware.ts:20`), `VoucherSequence` por empresa, tipo y año. No: lista 5 roles (el `enum Role` tiene 8) y 10 permisos (hay 34) | `aislamiento`, `invariantes` |
| `Nuevos_Proyectos/Financiera/docs/database.md` | 2026-12-04 | Tablas contables | Parcial | Sí: campos de las tablas que describe. Solo cubre 11 de los 49 modelos | `datos` |
| `Nuevos_Proyectos/Financiera/docs/payroll-architecture.md` | 2026-09-16 | Decisión de arquitectura de nómina | Vigente | Migración `0025_payroll_hrms_foundation`, modelo `OutboxEvent`, 27 endpoints en `/payroll` | Módulo Nómina, `tomadas` |
| `Nuevos_Proyectos/Financiera/docs/roadmap.md` | 2026-08-26 | Hoja de ruta | Obsoleto | Marca como pendientes fases que el código ya tiene: facturas, cartera, conciliación, inventario, nómina, activos (`operations.routes.ts`) | Lo que sigue pendiente (transmisión real a la DIAN), a `pendientes` |
| `Nuevos_Proyectos/Comunicaciones/README.md` | 2026-12-04 | Visión general de Comunicaciones | Vigente | Las 7 herramientas existen como endpoints; login local retirado con 410; tablas `Corporate*` en su esquema | Módulos Herramientas DIAN, Descargador, Corporate |
| `Nuevos_Proyectos/Comunicaciones/DEPLOY_LINUX.md` | 2026-11-11 | Despliegue de Comunicaciones | Parcial | Sí: puertos 3001/3002, secretos de licencia, tabla de endpoints. No: dice «4 apps» (son 7); secciones 7 y 8 repetidas | `despliegue` |
| `Nuevos_Proyectos/Comunicaciones/DescargadorFacturas/NativeHost/README.txt` | 2026-11-11 | Instalar el host nativo | Parcial | Sí: `Install.cmd`, `Uninstall.cmd`. No: dice extensión 1.3.0; `manifest.json` dice 1.3.1 | Módulo Descargador |

**Resumen:** 6 vigentes, 10 parciales, 1 obsoleto, 2 históricos. Ninguno se mueve (adaptación de F8).

## Contradicciones

| # | El documento dice | El código dice | Dónde | Propuesta | Quedó |
|---|---|---|---|---|---|
| 1 | Un comprobante asentado (`POSTED`) es inmutable: no se edita ni se elimina; si hay error, se anula (`accounting-rules.md` §3). La propuesta de permisos describe `journal_entries.edit` como «editar comprobantes en borrador» | `PUT /journal-entries/:id` solo rechaza los anulados, y `DELETE` borra comprobantes en cualquier estado si el periodo está abierto. Las pruebas solo editan y borran borradores: nada prueba qué pasa con uno asentado | `journal-entries.routes.ts:593` y `:815-850`; `tests/accounting.test.ts:582-680` | No se sabe: es una regla de negocio. Va a `abiertas` | A-01 |
| 2 | Después del corte, ninguna base de dominio guarda contraseñas (`PROPUESTA-...` §8) | `financiera.users` conserva `passwordHash` y la API lo usa en 7 archivos | `prisma/financiera/schema.prisma:347` | No se sabe. Va a `abiertas` | A-02 |
| 3 | El webhook actualiza la app con cada push a `main` | `deploy.sh` instala dependencias de la raíz y de Comunicaciones y reinicia todo, pero no compila Financiera ni aplica migraciones; PM2 corre `financiera-api` desde `dist/` | `DCCPWebHookGit/deploy.sh:62-100`, `ecosystem.config.cjs` | Falta en el código o es así a propósito (el README raíz pide `build-production.sh`). Va a `abiertas` | A-03 |
| 4 | Nómina vive en `/api/v1/payroll` (`payroll-architecture.md`) | También hay empleados, periodos y liquidaciones de nómina en `/api/v1/operations` | `operations.routes.ts`, `payroll.routes.ts` | No se sabe cuál es la vigente. Va a `abiertas` | A-04 |
| 5 | Credenciales demo `admin@contacloud.co` (README de Financiera) frente a «no existen credenciales demo» (`SETUP-POSTGRES-OCI.md`) | La semilla crea ese usuario solo en la base `financiera`; el login vive en `dccp_identity` | `prisma/seed.ts:12` | `[sin verificar]` hasta correr el proyecto en F4 | `[sin verificar]` en `pendientes`, *Lo que espera correr la app* |
| 6 | Cinco roles (`architecture.md`, `roadmap.md`) | El `enum Role` tiene ocho: suma `GLOBAL_ADMIN`, `CLIENT_ADMIN`, `CLIENT_USER` | `prisma/financiera/schema.prisma:14` | Documento viejo | Las notas dicen lo que hace el código; el documento queda en `equivalencias` (F8) |
| 7 | `POST /companies` crea empresas (`api.md`) | No existe; las empresas nacen en el registro o desde Superadmin | `companies.routes.ts` | Documento viejo | Las notas dicen lo que hace el código; el documento queda en `equivalencias` (F8) |
| 8 | Base `dccp_db` con `dccp_user`, y `db:init` crea la tabla (`INSTALACION_LINUX_OCI.md`) | Tres bases con roles por servicio; `init-db.js` solo verifica | `scripts/create-postgres-dbs.sh`, `scripts/init-db.js` | Documento viejo | Las notas dicen lo que hace el código; el documento queda en `equivalencias` (F8) |
| 9 | Cuatro apps en PM2 (`DEPLOY_LINUX.md`) | Siete | `ecosystem.config.cjs` | Documento viejo | Las notas dicen lo que hace el código; el documento queda en `equivalencias` (F8) |
| 10 | Fases 2 a 6 pendientes (`roadmap.md`) | Implementadas en buena parte | `operations.routes.ts`, `payroll/` | Documento viejo | Las notas dicen lo que hace el código; el documento queda en `equivalencias` (F8) |
| 11 | Chat con datos de demostración y calendario «próximo sprint» (`REVISION_...` §9) | Chat persistente en tablas `Corporate*`; el calendario se integró el 2026-12-03 (`8adf424`) | `Comunicaciones/prisma/schema.prisma` | Documento viejo | Las notas dicen lo que hace el código; el documento queda en `equivalencias` (F8) |

### Errores vistos en el código (van a `pendientes`, no se arreglan)

- `Comunicaciones/server.js`: entre las líneas ≈300 y ≈1230 queda código del login y la administración viejos, que llama 30 veces a `readDB()`, una función que ya no está definida. Las rutas que lo usan no se ejecutan: las de login y `/api/admin` quedan detrás del 410 de la línea 236, y `/api/me`, `/api/logout`, `/api/extension/authorize` y `/api/internal/extension/entitlement` están repetidas (la primera definición, en las líneas 240–271, es la que responde). `[sin verificar]` en ejecución.
- ~~Hay una pantalla `/journal-entries/new_v1` que parece una versión vieja.~~ Corregido en F4: es la vigente; `/journal-entries/new` redirige a ella.

### Hallazgos de F4 (corrida del 2026-12-17; van a `pendientes` en F6)

- `plan-permissions.test.ts`: 3 pruebas desactualizadas desde que Corporate entró a todos los planes (2026-10-30): esperan un permiso menos.
- `accounting.test.ts` borra datos de la base a la que apunte (todas las empresas salvo dos NIT), exige un rol administrador (`SET session_replication_role`) y usa `/api/v1/auth`, que `buildApp()` sin `identityOnly` ya no monta: `[sin verificar]` que pase.
- El build de la API (`mkdir -p`, `cp -R`) no corre con el shell por defecto de Windows.
- `next build` y `next dev` reescriben `apps/web/next-env.d.ts`, que está versionado (el commit apunta a `.next-dev/`).
- Comunicaciones: `npm run dev` usa `nodemon`, que no está en sus dependencias.
- `.env.example` no trae `CONTAWEB_INTERNAL_URL`, `SMTP_*` ni `PUSH_VAPID_*`, y llama `FINANCIERA_APP_PASSWORD` e `IDENTITY_APP_PASSWORD` a lo que `create-postgres-dbs.sh` pide como `DCCP_FINANCIERA_APP_PASSWORD` y `DCCP_IDENTITY_APP_PASSWORD`.
- El README de Financiera dice Next.js 14; el código usa 15.5.
- La base no hace cumplir ninguna regla contable (una sola restricción `CHECK` en todo el proyecto): todo depende del código de la API.
- `pnpm lint`: 21 avisos, 0 errores.

### Identificadores ya usados en las notas (F6 los crea con este número)

- **A-01** comprobantes asentados: ¿se editan y borran, o solo se anulan? (citada en `comprobantes`).
- **P-01** numeración: `VoucherSequence` se reinicia cada año y `JournalEntry` es único por empresa, tipo y número sin año; el primer comprobante de cada tipo en 2027 chocaría con el de 2026 (7 lugares del código). `[sin verificar]` corriendo.
- **P-02** auditoría fuera de la transacción; si falla, solo se escribe en consola (`lib/audit.ts:46`).
- **P-03** ninguna prueba cubre editar o borrar un asentado ni el cambio de año.

Encontrados en F5 (las notas los describen sin número; F6 los numera así):

- **A-09** periodos: solo `OWNER` y `ADMIN` reabren, pero las empresas nuevas usan `CLIENT_ADMIN` (`periodos`).
- **P-04** editar una cuenta no revisa si tiene movimientos (`plan_de_cuentas`).
- **P-05** el DV enviado no se compara con el calculado (`terceros`).
- **P-06** tabla de retenciones y UVT de 2026 fijas en el código (`conceptos_y_retenciones`).
- **P-07** anular una factura no revisa periodo cerrado ni pagos aplicados (`facturacion_y_cartera`).
- **P-08** `/operations/third-parties/:id/statement` sin permiso propio (`facturacion_y_cartera`).
- **P-09** la carga masiva deja cargar comprobantes con solo `assets.write` (`carga_masiva`).
- **P-10** la nómina nueva no contabiliza (nadie procesa el Outbox) ni calcula aportes de ley (`nomina`).
- **P-11** el calendario de Corporate guarda en `localStorage` (`corporate`).
- **P-12** subidas de Comunicaciones sin límite de tamaño (`herramientas_dian`).
- **P-13** LICENSE_API guarda tokens en memoria (`descargador_facturas`).
- **P-14** dos carteras por edades con fuentes distintas (`tesoreria`, `facturacion_y_cartera`).
- **P-15** permisos `concepts.*` en el catálogo sin uso en ninguna ruta (`conceptos_y_retenciones`, `planes_y_suscripciones`).
- **P-16** `/companies/:id/members` y `/subscription` de Financiera solo los usan las pruebas (`empresas_y_usuarios`; ligado a A-02).

Creados en F6 (2026-12-17): **A-10** estilo de commits y nombres de rama. **P-17** a **P-39**: los hallazgos de F1 y F4 de este inventario, lo que las notas de módulo decían sin número y tres nuevos de F6: P-17 (Financiera no verifica emisor ni audiencia del JWT), P-18 (falta la prueba de pedir por id un registro de otra empresa) y P-20 (las herramientas DIAN guardan la primera empresa del usuario). La lista completa vive en `08_Estado/pendientes.md`.

## Verificación (F9, 2026-12-18)

### Antes: correr lo que faltaba

Alejandro dio la contraseña del administrador de PostgreSQL para este paso (no se guardó en ningún archivo). Se crearon las tres bases y sus roles, se aplicaron las 50 migraciones y se sembró el superadministrador de prueba. Resultados:

- `accounting.test.ts`: 2 pasan, 42 fallan, 25 se omiten de 69 (P-22).
- Con las APIs de Identity y Financiera corriendo en `127.0.0.1`: **P-01 comprobada** (un comprobante de 2027 de un tipo usado en 2026 responde 409 en cada intento; un tipo nuevo entra), **A-09 comprobada** (`CLIENT_ADMIN` recibe 403 al reabrir) y un hallazgo nuevo, **P-40** (el superadministrador no puede crear comprobantes porque no existe en `financiera.users`).
- `app/` quedó sin cambios.

### Comprobaciones automáticas

| Comprobación | Resultado |
|---|---|
| Frontmatter completo, *Ver también*, menos de 250 líneas | 49 notas, 0 problemas |
| Toda nota en el índice | Sí |
| Enlaces relativos rotos | 0 |
| Secretos | Ninguno. La contraseña de PostgreSQL no aparece. Correos: el administrador de prueba local (`@dccp.test`) y, solo en este inventario, el usuario demo de la semilla, sin su contraseña |
| Marcas `[sin verificar]` | 34 reales en 22 notas (más 7 que solo explican cómo usarlas, en `AGENTS`, `documentacion`, la plantilla de módulo y `pendientes`) |
| `verificado` | `false` en todas: Alejandro no ha comprobado ninguna |

### Muestreo: 10 afirmaciones en 10 notas

| Nota | Afirmación | Resultado |
|---|---|---|
| `datos` | 73 campos `Decimal(18,2)` y ningún `Float` | Correcta |
| `stack` | Fastify 5, Next.js 15.5, React 18.3, Prisma 5.22 | Correcta |
| `vision_general` | `buildApp({ identityOnly: true })` monta solo las rutas de identidad (`app.ts:130-139`) | Correcta; las líneas eran 131-141, corregidas |
| `mapa_codigo` | 27 endpoints en `/payroll` | Correcta |
| `terceros` | El DV se calcula en `routes.ts:89` y `:214` | Correcta |
| `plan_de_cuentas` | El PUC trae 3.141 cuentas | Correcta |
| `empresas_y_usuarios` | La invitación vence a las 72 horas (`members.ts:236`) | Correcta |
| `herramientas_dian` | `multer` sin límite de tamaño (`server.js:62`) | Correcta |
| `reportes` | Los totales se redondean con `money` (`routes.ts:21`) | Correcta |
| `despliegue` | El webhook hace `reset --hard` y `clean -fd` sin tocar `uploads/`, y reinicia seis apps | Correcta |

10 de 10. Ninguna nota necesitó revisión completa.

### Prueba de recorrido

Lecturas desde `AGENTS.md` hasta el archivo de código correcto, para cada tarea común de la ficha (punto 15):

| Tarea | Ejemplo | Camino | Lecturas |
|---|---|---|---|
| 1. Pantalla de Financiera | Agregar un campo a la factura de venta | `AGENTS` → `README` → `facturacion_y_cartera` → `SalesInvoiceForm.tsx` | 3 |
| | Cambiar la barra lateral | `AGENTS` → `README` → `sistema_visual` → `components/layout/Sidebar.tsx` | 3 |
| 2. API con migración | Agregar un campo a los terceros | `AGENTS` → `README` → `datos` → `terceros` → `third-parties.routes.ts` y `schema.prisma` | 4 |
| 3. Permisos por plan | Dar a un plan un permiso nuevo | `AGENTS` → `README` → `planes_y_suscripciones` → `packages/shared/src/constants/` | 3 |
| 4. Comunicaciones | Cambiar la causación XML, el chat o el calendario | `AGENTS` → `README` → `herramientas_dian` o `corporate` → `server.js`, `corporate-chat.js` o `public/corporate/calendar/` | 3 |
| 5. Extensión de Chrome | Cambiar la carpeta de descarga | `AGENTS` → `README` → `descargador_facturas` → `DescargadorFacturas/` | 3 |
| 6. Despliegue | Que el webhook compile Financiera | `AGENTS` → `README` → `despliegue` → `DCCPWebHookGit/deploy.sh` | 3 |
| | Subir la versión de Node | Antes: `despliegue` → `entorno_local` → `stack` (5). **Corregido:** fila nueva en el router hacia `stack` y `despliegue` ahora cita `.nvmrc` | 3 |

Las notas que el router agrega después (por ejemplo `sistema_visual` y `convenciones` para una pantalla) sirven para hacer la tarea, no para encontrar el archivo.

## Preguntas

Casi todas se le pueden hacer a Sergio:

1. ¿Un comprobante asentado se puede editar o borrar, o solo anular? (contradicción 1)
2. ¿`financiera.users.passwordHash` es un resto de antes del corte? (contradicción 2)
3. ¿Cómo se despliega Financiera hoy: webhook o `build-production.sh` a mano? (contradicción 3)
4. ¿Cuál es la nómina vigente: `/payroll` u `/operations`? (contradicción 4)
5. ¿Existe comercialmente el Plan Básico? Hoy hay tres planes (`01`, `02`, `03`) y ninguno es Básico.
6. El PDF comercial «FUNCIONES SEGUN PAQUETES» define planes y módulos. ¿Lo puede compartir Sergio?
7. Quién decide qué entre Juan, Sergio y Alejandro (de la ficha).
8. El cuarto protocolo que Alejandro quiere (lo dirá después).
