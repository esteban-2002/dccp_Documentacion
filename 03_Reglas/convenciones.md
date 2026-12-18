---
resumen: "Convenciones del código de app/: idioma de cada cosa, nombres de archivos, rutas, modelos, permisos y errores, forma de los módulos, TypeScript y linters, migraciones, estilo de commits y lo que no se toca sin preguntar."
tipo: regla
origen: "código y configuración de app/ al commit 415e787 (tsconfig, .eslintrc.json, package.json, módulos); historial de git (últimos 40 commits)"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Convenciones

Son las que **se ven en el código**: nadie las escribió como norma. Al tocar un archivo se sigue el estilo que ya tiene, aunque no sea el ideal. `Financiera/` abrevia `app/Nuevos_Proyectos/Financiera/`.

## Idioma

| Qué | Idioma | Ejemplo |
|---|---|---|
| Modelos, campos, rutas, enums técnicos, variables | Inglés | `JournalEntry`, `companyId`, `/journal-entries` |
| Enums del dominio contable colombiano | Español en mayúsculas | `JournalEntryType.NOTA_CONTABLE`, `AccountGroup.RETENCION_FUENTE` |
| Textos de la interfaz, mensajes de error, comentarios | Español | `'Tercero no encontrado en esta empresa'` |
| Commits | Mezclado (ver abajo) | |

El cruce entre los dos idiomas está en el [glosario](../01_Contexto/glosario.md).

## Nombres

| Pieza | Forma | Ejemplo |
|---|---|---|
| Carpeta de módulo de la API | inglés, en plural, con guiones | `modules/third-parties/` |
| Archivo de rutas | `<módulo>.routes.ts` | `journal-entries.routes.ts` |
| Ayudantes de un módulo | `<módulo>.<tema>.ts` o un nombre propio | `reports.pdf.ts`, `operations.calculations.ts`, `fixed-assets.ts` |
| Ruta de la API | `/api/v1/<módulo>/...`, con guiones | `/api/v1/journal-entries/:id/void` |
| Pantalla de la web | `app/<ruta>/page.tsx` (Next.js App Router) | `web/src/app/journal-entries/page.tsx` |
| Componente | `PascalCase.tsx` | `SalesInvoiceForm.tsx`, `ColombiaLocationFields.tsx` |
| Esquema Zod | `<Acción><Cosa>Schema` | `CreateAccountSchema`, `UpdateThirdPartySchema` |
| Modelo Prisma | inglés, singular, `PascalCase`; la tabla va en plural con `@@map` | `JournalEntry` → `journal_entries` |
| Permiso | `<área>.<acción>`, con guion bajo dentro del área | `journal_entries.void`, `banking.write` |
| Código de error | `MAYÚSCULAS_CON_GUION_BAJO` | `UNBALANCED_JOURNAL_ENTRY` |
| Migración | número de cuatro cifras y descripción en inglés | `0032_employee_department` |

## Forma de un módulo

- **Sin capas.** Cada módulo de la API es casi siempre un solo archivo `*.routes.ts` con las rutas, la validación, las reglas de negocio y las consultas Prisma juntas. No hay servicios ni repositorios. Por eso no existe una nota `capas`.
- Los archivos crecen mucho: `operations.routes.ts` tiene 1.015 líneas con unos 70 endpoints de seis áreas; `reports.routes.ts`, 1.925; `Comunicaciones/server.js`, 2.187.
- La forma de una ruta (autenticación, empresa, permiso, Zod, transacción, auditoría) está en [invariantes](invariantes.md).
- Lo que comparten la API y la web vive en `Financiera/packages/shared` (`@conta-cloud/shared`): esquemas Zod, tipos, permisos, planes, el PUC, la tabla de retenciones y el cálculo del DV.

## TypeScript, JavaScript y linters

| Proyecto | Lenguaje | Revisión |
|---|---|---|
| Financiera (API, web, shared) | TypeScript con `strict: true`; la API compila a ES2022 con módulos `NodeNext`, así que los `import` locales llevan `.js` | `pnpm typecheck`; ESLint solo en la web (`next/core-web-vitals`) |
| Comunicaciones, LICENSE_API, landing | JavaScript con módulos ES (`"type": "module"`) | `npm run check` (`node --check`) |

- No hay Prettier, `.editorconfig` ni husky: el formato es el de cada archivo.
- En la web los imports usan el alias `@/` (`@/lib/utils`) y las clases se combinan con `cn()` (`clsx` + `tailwind-merge`).
- `pnpm lint` da 0 errores y 21 avisos ([pruebas_y_ejecucion](../02_Arquitectura/pruebas_y_ejecucion.md)): un cambio no debería sumar avisos nuevos.

## Base de datos

- Toda tabla nueva o cambio de columna va con su migración Prisma en la carpeta de su esquema ([datos](../02_Arquitectura/datos.md)) y se avisa al equipo ([trabajo_con_ia](trabajo_con_ia.md)).
- El dinero, en `Decimal(18,2)`; las cantidades y tasas, en `Decimal(18,4)` o `(18,6)`. Nunca `Float`.
- Un modelo de negocio lleva `companyId` y sus únicos incluyen la empresa ([aislamiento](aislamiento.md)).

## Commits

El historial mezcla tres estilos, sin regla escrita:

| Estilo | Ejemplos |
|---|---|
| Convencional, en inglés | `fix(financiera): use supported third-party name field`, `feat(extension): support custom Windows output folders` |
| Imperativo, en inglés | `Refine corporate and accounting interface`, `Pin PM2 apps to the active Node runtime` |
| Título corto en español | `Sistema De Ventanas`, `Mover título de comprobantes a la barra superior` |

Ninguno está acordado (A-10). Propuesta para los commits nuevos, mientras Alejandro no diga otra cosa: el convencional en inglés (`tipo(ámbito): qué cambia`), que es el que más usa Sergio en lo reciente. Si Juan o Sergio piden otro estilo, manda el suyo. Lo que no se discute: **sin emojis y sin ninguna marca de IA** ([git](git.md)).

## Lo que no se toca sin preguntar

- `ecosystem.config.cjs`, `scripts/`, `DCCPWebHookGit/` y todo lo del despliegue ([despliegue](../02_Arquitectura/despliegue.md)).
- `.env.example` y los nombres de variables de entorno.
- El catálogo de permisos, roles y planes (`Financiera/packages/shared/src/constants/`).
- Los esquemas Prisma y sus migraciones ya aplicadas (una migración aplicada no se edita: se crea otra).
- Los `package.json` y lockfiles: una dependencia nueva se pregunta.
- `Financiera/apps/web/next-env.d.ts`, que `next build` reescribe solo: se restaura antes de hacer commit.

## Ver también

- [invariantes](invariantes.md) — la forma de una ruta y lo que respeta
- [git](git.md) — ramas, PR y las condiciones de Juan
- [sistema_visual](../04_Diseno/sistema_visual.md) — las convenciones de la interfaz
- [lista_de_salida](lista_de_salida.md) — los comandos que se corren antes de entregar
- [glosario](../01_Contexto/glosario.md) — el cruce entre español e inglés
- `app/Nuevos_Proyectos/Financiera/`
