---
resumen: "Comandos para arrancar, probar y revisar cada proyecto de app/, qué cubren las pruebas y el resultado real de la última corrida en este PC (51 de 54 pruebas sin base pasan; las de contabilidad están rotas: 2 de 69 pasan)."
tipo: arquitectura
origen: "scripts de los package.json de app/ al commit 415e787; ejecución en el PC de Alejandro el 2026-12-17"
corte: "2026-12-18 · app 415e787 · Windows 10, Node 24.15, pnpm 9.15.4, PostgreSQL 18.4"
actualizado: 2026-12-18
revisado: 2026-12-18
verificado: false
---

# Pruebas y ejecución

Nota de estado. Cómo se corre: [pruebas](../09_Protocolos/pruebas.md) (`/probar`). Cómo está montado este PC: [entorno_local](entorno_local.md). `Financiera/` abrevia `app/Nuevos_Proyectos/Financiera/`.

## Comandos

| Proyecto (carpeta) | Arrancar | Revisar | Base de datos |
|---|---|---|---|
| Landing (`app/`) | `npm run dev` (`node --watch`), `npm start` | `npm run check` (`node --check` de 5 archivos) | `npm run db:generate`, `npm run db:init` (migra el esquema `landing`) |
| Todo junto en local (`app/`) | `npm run dev:local`: los 6 servicios en los puertos **3201 a 3211**, con `corepack pnpm` | — | `npm run db:provision` (crea bases y roles), `npm run db:migrate:all` (migra las cuatro) |
| Comunicaciones (`app/Nuevos_Proyectos/Comunicaciones/`) | `npm start` o `./start.sh dev`. `npm run dev` pide `nodemon`, que no está en las dependencias | `npm run check` | `npm run db:generate`, `npm run db:migrate` |
| API de licencias (`app/Nuevos_Proyectos/LICENSE_API/`) | `npm start` (necesita `CONTAWEB_INTERNAL_URL`) | `npm run check` | — |
| Financiera (`Financiera/`) | `pnpm dev` (API, Identity y web), o `pnpm dev:api`, `pnpm dev:identity`, `pnpm dev:web` | `pnpm typecheck`, `pnpm lint`, `pnpm test`, `pnpm build` | `pnpm db:generate`, `pnpm db:generate-identity`, `pnpm db:migrate`, `pnpm db:migrate-identity`, `pnpm db:seed` |

En Windows, `pnpm build` necesita Git Bash como shell de scripts, porque el build de la API usa `mkdir -p` y `cp -R`: `npm_config_script_shell="C:\Program Files\Git\bin\bash.exe" pnpm build`.

## Qué cubren las pruebas

Solo Financiera tiene pruebas: 6 archivos Vitest en `Financiera/apps/api/tests/`. Comunicaciones, LICENSE_API, la landing y la web no tienen ninguna.

| Archivo | Casos | ¿Base de datos? | Qué prueba |
|---|---|---|---|
| `accounting.test.ts` | 69 `it` | **Sí, real** (`financiera`; arranca la app con `buildApp()`) | Registro y login, aislamiento entre empresas, roles, PUC, terceros y DV, partida doble, anulación, periodos, reportes, conceptos y retenciones, 2FA, cupos de usuarios, superadmin |
| `plan-permissions.test.ts` | 42 | No (Prisma simulado con `vi.mock`) | Catálogo de permisos por plan, plantillas, sincronización de accesos, revocación de sesiones |
| `operations.calculations.test.ts` | 8 | No | Totales de factura, depreciación, nómina, costo promedio |
| `technology-provider.test.ts` | 2 | No | Cifrado de la clave del proveedor y adaptador pendiente |
| `payroll.outbox.test.ts` | 1 | No | Espera exponencial de reintentos |
| `reports.pdf.test.ts` | 1 | No | Generación de un PDF de reporte |

> [!CAUTION]
> `accounting.test.ts` **borra datos** al terminar: elimina de la base a la que apunte `DATABASE_URL` todas las empresas (con sus cuentas, comprobantes y terceros) salvo dos NIT fijos, y usa `SET session_replication_role`, que exige un rol administrador. Solo se corre contra una base local desechable, nunca contra una con datos reales. Ver [pendientes](../08_Estado/pendientes.md).

## Última corrida (2026-12-17 y 2026-12-18, este PC)

| Paso | Resultado |
|---|---|
| `npm ci` en la raíz, Comunicaciones y LICENSE_API | OK (10, 193 y 68 paquetes) |
| `pnpm install --frozen-lockfile` en Financiera | OK (1 min) |
| Generar los 4 clientes Prisma | OK |
| `npm run check` de landing, Comunicaciones y LICENSE_API | OK |
| `pnpm typecheck` | OK, sin errores |
| `pnpm lint` | OK: 0 errores, 21 avisos (dependencias de hooks de React, `<img>` sin optimizar) |
| `pnpm build` | Falla con el shell por defecto de Windows; **OK con Git Bash** (49 s, 31 rutas compiladas contando la de «no encontrado») |
| Pruebas sin base (5 archivos) | **51 de 54 pasan, 3 fallan**, todas en `plan-permissions.test.ts`: esperan un permiso menos porque son anteriores a que Corporate entrara a todos los planes (2026-10-30). Las pruebas están desactualizadas; el código no parece roto |
| Bases locales (2026-12-18) | `create-postgres-dbs.sh`: OK, tres bases y cinco roles. `npm run db:migrate:all`: las 50 migraciones (1 + 5 + 10 + 34) aplicadas; el script termina con error en su último paso, el build de la API, por P-32. Semilla de Identity: OK |
| Pruebas con base (`accounting.test.ts`, 2026-12-18) | **2 pasan, 42 fallan, 25 se omiten de 69.** Registro y login van a `/api/v1/auth`, que `buildApp()` de Financiera ya no monta (404), y lo demás depende de esa sesión. La limpieza final falla por permisos y no borra nada (P-22) |
| La app corriendo (2026-12-18) | Identity (4001) y Financiera API (4000) arrancan con `tsx` y responden `/health`. Con ellas se comprobaron P-01, A-09 y P-40 ([pendientes](../08_Estado/pendientes.md)). La web y Comunicaciones, sin arrancar |

> [!NOTE]
> `next build` y `next dev` reescriben `Financiera/apps/web/next-env.d.ts`, que está versionado. Después de correrlos: `git -C app checkout -- Nuevos_Proyectos/Financiera/apps/web/next-env.d.ts`.

## Ver también

- [pruebas](../09_Protocolos/pruebas.md) — el procedimiento y sus reglas
- [entorno_local](entorno_local.md) — qué tiene instalado este PC y cómo se crean las bases
- [lista_de_salida](../03_Reglas/lista_de_salida.md) — qué de esto se corre antes de dar algo por terminado
- [pendientes](../08_Estado/pendientes.md) — las fallas y riesgos anotados
- `app/Nuevos_Proyectos/Financiera/apps/api/tests/`
