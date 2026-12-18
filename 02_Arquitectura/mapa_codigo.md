---
resumen: "Dónde está cada cosa en app/: árbol comentado, módulos con su carpeta, endpoints y pantallas, piezas compartidas y a qué módulo pertenece cada pantalla de Financiera."
tipo: arquitectura
origen: "código de app/ al commit 415e787"
corte: "2026-12-17 · app 415e787"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Mapa del código

Nota de estado: dice cómo es hoy. Las rutas son relativas a `dccp/`. `Financiera/` abrevia `app/Nuevos_Proyectos/Financiera/` y `Comunicaciones/` abrevia `app/Nuevos_Proyectos/Comunicaciones/`.

## Árbol

```text
app/
├── server/                 → landing DCCP Web: servidor HTTP de Node sin framework (app.js), Prisma (db.js), SMTP (mailer.js)
├── public/                 → HTML, CSS y JS de la landing; public/corporate/calendar/ lo sirve Comunicaciones
├── prisma/                 → esquema de la landing: 1 modelo (ContactLead), 1 migración
├── scripts/                → build de producción, crear bases, migrar todo, arranque local (dev-local.mjs)
├── DCCPWebHookGit/         → webhook de despliegue (webhook/webhook.js) y deploy.sh
├── ecosystem.config.cjs    → PM2: las 7 apps, sus puertos y carpetas
├── .env.example            → nombres de todas las variables de entorno
├── docs/                   → documentos de Juan y Sergio (ver equivalencias)
├── outputs/plantilla-carga-contable/ → CSV y guía de la carga masiva
└── Nuevos_Proyectos/
    ├── Financiera/         → monorepo pnpm («Conta Cloud»)
    │   ├── apps/api/src/
    │   │   ├── app.ts            → monta plugins y rutas de Financiera (:4000)
    │   │   ├── identity-server.ts→ servidor de Identity (:4001), mismo código
    │   │   ├── server.ts         → arranque
    │   │   ├── config/env.ts     → variables de entorno validadas con Zod
    │   │   ├── middlewares/      → auth, rbac, tenant
    │   │   ├── plugins/          → manejo global de errores
    │   │   ├── lib/              → Prisma de cada base, auditoría, correo, TOTP, respaldos, sincronización
    │   │   ├── modules/          → 18 carpetas; casi todas son un solo *.routes.ts con rutas, validación y lógica
    │   │   └── scripts/          → semilla del administrador global de Identity
    │   ├── apps/api/tests/       → 6 archivos de pruebas Vitest
    │   ├── apps/web/src/
    │   │   ├── app/              → pantallas (Next.js App Router), una carpeta por ruta
    │   │   ├── components/       → layout (barra lateral, ventanas, tema), formularios de comprobantes, superadmin
    │   │   └── lib/              → cliente de la API (api.ts), sesión (auth-context), SSE (realtime), tema
    │   ├── packages/shared/src/  → catálogo de planes y permisos, esquemas Zod, tipos, PUC, tabla de retenciones,
    │   │                           municipios de Colombia, cálculo del DV
    │   ├── prisma/financiera/    → esquema contable: 49 modelos, 34 migraciones
    │   ├── prisma/identity/      → esquema de Identity: 12 modelos, 10 migraciones
    │   ├── prisma/seed.ts        → semilla demo de la base financiera
    │   ├── scripts/              → arranque conjunto, importar PUC y terceros desde Excel
    │   └── docs/                 → 6 documentos técnicos (ver equivalencias)
    ├── Comunicaciones/     → «ContaWeb» (:3001): Express
    │   ├── server.js             → casi todo: herramientas, causación, extensión, rutas de Corporate
    │   ├── server/               → chat corporativo, verificación del JWT global, Prisma, SSE
    │   ├── public/               → interfaz (index.html, app.js) y paquetes descargables de la extensión
    │   ├── prisma/               → 6 modelos (ToolRun y chat), 5 migraciones
    │   └── DescargadorFacturas/  → extensión de Chrome y host nativo de Windows en Go (NativeHost/)
    └── LICENSE_API/        → validador de licencias de la extensión (:3002): Express, un server.js
```

## Módulos

Endpoints de Financiera bajo `/api/v1/<prefijo>`; las rutas de la API están en `Financiera/apps/api/src/modules/` y las pantallas en `Financiera/apps/web/src/app/`.

| Módulo | Código | Endpoints | Pantallas | Nota |
|---|---|---|---|---|
| Comprobantes | `modules/journal-entries/` | 8 en `/journal-entries` | `/accounting`, `/journal-entries`, `/journal-entries/[id]`, `/[id]/edit`, `/new` (redirige a `/new_v1`, la vigente) | [comprobantes](../05_Modulos/comprobantes.md) |
| Plan de cuentas | `modules/accounts/` | 6 en `/accounts` | `/accounts` | [plan_de_cuentas](../05_Modulos/plan_de_cuentas.md) |
| Terceros | `modules/third-parties/` | 4 en `/third-parties` | `/third-parties` | [terceros](../05_Modulos/terceros.md) |
| Conceptos y retenciones | `modules/concepts/` | 6 en `/concepts` | `/concepts` | [conceptos_y_retenciones](../05_Modulos/conceptos_y_retenciones.md) |
| Periodos | `modules/periods/` | 4 en `/periods` | `/periods` | [periodos](../05_Modulos/periodos.md) |
| Reportes | `modules/reports/` | 20 en `/reports` | `/reports`, `/dashboard` | [reportes](../05_Modulos/reportes.md) |
| Tesorería | `modules/treasury/` | 9 en `/treasury` | `/treasury` | [tesoreria](../05_Modulos/tesoreria.md) |
| Carga masiva | `modules/masivos/` | 3 en `/masivos` | `/masivos`, `/masivos/importar` | [carga_masiva](../05_Modulos/carga_masiva.md) |
| Facturación y cartera | `modules/operations/` (`technology-provider.ts`) | 22 en `/operations` | `/billing`, `/operations` | [facturacion_y_cartera](../05_Modulos/facturacion_y_cartera.md) |
| Bancos | `modules/operations/` | 7 en `/operations` | pestaña `banking` de `/operations` | [bancos](../05_Modulos/bancos.md) |
| Inventarios | `modules/operations/` | 11 en `/operations` | pestaña `inventory` | [inventarios](../05_Modulos/inventarios.md) |
| Activos fijos | `modules/operations/` (`fixed-assets.ts`) | 11 en `/operations` | pestaña `assets` | [activos_fijos](../05_Modulos/activos_fijos.md) |
| Presupuestos | `modules/operations/` | 5 en `/operations` (con centros de costo) | pestaña `budgets` | [presupuestos](../05_Modulos/presupuestos.md) |
| Impuestos | `modules/operations/` | 6 en `/operations` | pestaña `taxes` | [impuestos](../05_Modulos/impuestos.md) |
| Nómina | `modules/payroll/` y `modules/operations/` | 27 en `/payroll` y 6 en `/operations` | pestaña `payroll` | [nomina](../05_Modulos/nomina.md) |
| Empresas y usuarios | `modules/companies/`, `modules/identity/`, `modules/auth/` | `/companies`, `/organizations`, `/auth` | `/login`, `/register`, `/accept-invitation`, `/portal`, `/users`, `/company/settings`, `/profile` | [empresas_y_usuarios](../05_Modulos/empresas_y_usuarios.md) |
| Planes y suscripciones | `modules/superadmin/`, `packages/shared/src/constants/` | 17 en `/superadmin` y los de suscripción | `/superadmin`, `/superadmin/plans`, `/superadmin/audit`, `/subscription` | [planes_y_suscripciones](../05_Modulos/planes_y_suscripciones.md) |
| Herramientas DIAN | `Comunicaciones/server.js` | 6: `/api/tools/*`, `/api/causacion/*` | `Comunicaciones/public/` | [herramientas_dian](../05_Modulos/herramientas_dian.md) |
| Descargador de facturas | `Comunicaciones/DescargadorFacturas/`, `app/Nuevos_Proyectos/LICENSE_API/` | `/api/extension/*` en Comunicaciones; `/v1/extension/*` en LICENSE_API | extensión de Chrome | [descargador_facturas](../05_Modulos/descargador_facturas.md) |
| Corporate (chat y calendario) | `Comunicaciones/server/corporate-chat.js`, `app/public/corporate/calendar/` | `/api/corporate/*` | `/corporate`, `/corporate/chat`, `/corporate/calendar` | [corporate](../05_Modulos/corporate.md) |

La landing de `dccpsas.co` (`app/server/`, `POST /api/contact`, `GET /health`) no es un módulo: la describe [vision_general](vision_general.md).

## Piezas compartidas

| Pieza | Dónde | Nota |
|---|---|---|
| Autenticación (JWT por `Authorization: Bearer` o cookie `token`) | `Financiera/apps/api/src/middlewares/auth.middleware.ts`; en Comunicaciones, `Comunicaciones/server/global-auth.js` | [invariantes](../03_Reglas/invariantes.md) |
| Empresa activa (`x-company-id`) | `middlewares/tenant.middleware.ts` | [aislamiento](../03_Reglas/aislamiento.md) |
| Permisos (`requirePermission`) | `middlewares/rbac.middleware.ts`, `lib/plan-access.ts` | [invariantes](../03_Reglas/invariantes.md) |
| Errores (`AppError`) | `plugins/error-handler.plugin.ts` | [invariantes](../03_Reglas/invariantes.md) |
| Auditoría | `lib/audit.ts`, `lib/auth-audit.ts`, `modules/audit/` (`GET /audit-logs`, pantalla `/audit`) | [invariantes](../03_Reglas/invariantes.md) |
| Tiempo real (SSE) | `modules/realtime/`, `lib/realtime.ts`; `Comunicaciones/server/realtime.js`; `web/src/lib/realtime.tsx` | [vision_general](vision_general.md) |
| Notificaciones push | `modules/notifications/`, `components/NotificationPreferences.tsx` | [integraciones](integraciones.md) |
| Entre servicios | `modules/internal/` (protegido por `IDENTITY_SERVICE_SECRET`) | [vision_general](vision_general.md) |
| Respaldos `pg_dump` | `lib/database-backup.ts`, `GET`/`POST /operations/backups` | [integraciones](integraciones.md) |
| Cliente de la API en la web | `web/src/lib/api.ts` (`/finance-api/v1` e `/identity-api/v1`, reescritos por `next.config.mjs`) | [vision_general](vision_general.md) |
| Diseño | `web/src/app/globals.css`, `web/tailwind.config.js`, `components/layout/` | [sistema_visual](../04_Diseno/sistema_visual.md) |

## Ver también

- [vision_general](vision_general.md) — cómo se hablan estas piezas en ejecución
- [datos](datos.md) — los modelos de los cuatro esquemas Prisma
- [pruebas_y_ejecucion](pruebas_y_ejecucion.md) — cómo se arranca cada proyecto
- [convenciones](../03_Reglas/convenciones.md) — por qué cada módulo es un solo archivo de rutas
- `app/`
