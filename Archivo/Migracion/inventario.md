---
resumen: "Inventario de la migración de la documentación: punto de partida, ficha, código, documentos existentes y su destino."
tipo: estado
origen: "plan_documentacion_inteligente.md (C:/Users/Alejandro/Documents/00 Obsidian Alpha/05 CONOCIMIENTO/Sistema_Documentacion/), ejecutado desde 2026-12-17"
actualizado: 2026-12-17
revisado: 2026-12-17
---

# Inventario de la migración

> [!NOTE]
> Si un chat se corta, el siguiente agente lee *Estado de la ejecución* y retoma en la primera fase sin marcar. El plan vive fuera de este repositorio, en la ruta de `origen`; al terminar (F10) se copia a esta carpeta.

## Estado de la ejecución

- [x] F0 Ficha (2026-12-17)
- [ ] F1 Inventario · - [ ] F2 Esqueleto · - [ ] F3 Routers · - [ ] F4 Arquitectura
- [ ] F5 Módulos: se listan al cerrar F1
- [ ] F6 Contexto, reglas, decisiones y estado
- F7 README de código: **no aplica** (ver *Adaptaciones*)
- [ ] F8 Archivo: **adaptada**, no se mueve nada de `app/`; solo se escribe `equivalencias.md`
- [ ] F9 Verificación · - [ ] F10 Entrega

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
- **Carpetas de `apps/api/src/modules`:** accounts, audit, auth, companies, concepts, identity, internal, journal-entries, masivos, notifications, operations, payroll, periods, realtime, reports, superadmin, third-parties, treasury. En F1 se separan los módulos de negocio de la infraestructura.

## Documentos (el veredicto se pone en F1)

| Ruta (en `app/`) | Fecha | Líneas | Tema | Veredicto | Evidencia | Destino |
|---|---|---|---|---|---|---|
| `README.md` | 2026-10-06 | 104 | Landing, PM2, build de producción, correo | | | |
| `INSTALACION_LINUX_OCI.md` | 2026-09-10 | 210 | Preparar el servidor | | | |
| `DCCPWebHookGit/README.md` | 2026-09-10 | 117 | Webhook de despliegue | | | |
| `docs/API-PROVEEDOR-TECNOLOGICO.md` | 2026-09-10 | 50 | API para proveedor tecnológico | | | |
| `docs/GESTION_PERMISOS_PLANES_SUPERADMIN.md` | 2026-10-30 | 355 | Permisos, planes, superadmin | | | |
| `docs/PROPUESTA-UNIFICACION-DB-AUTENTICACION.md` | 2026-09-21 | 282 | Propuesta: unificar bases y autenticación | | | |
| `docs/REVISION_PERMISOS_PLANES_SUPERADMIN.md` | 2026-10-30 | 173 | Revisión de permisos y planes | | | |
| `docs/SETUP-POSTGRES-OCI.md` | 2026-09-21 | 299 | Instalar las tres bases en OCI | | | |
| `outputs/plantilla-carga-contable/GUIA_CARGA_CONTABLE_PLANO.md` | 2026-09-16 | 100 | Plantilla de carga contable | | | |
| `Nuevos_Proyectos/Financiera/README.md` | 2026-11-06 | 205 | Visión general de Financiera | | Trae credenciales demo | |
| `Nuevos_Proyectos/Financiera/docs/accounting-rules.md` | 2026-08-26 | 76 | Reglas contables | | | |
| `Nuevos_Proyectos/Financiera/docs/api.md` | 2026-08-28 | 135 | API | | | |
| `Nuevos_Proyectos/Financiera/docs/architecture.md` | 2026-09-16 | 73 | Arquitectura | | | |
| `Nuevos_Proyectos/Financiera/docs/database.md` | 2026-12-04 | 101 | Base de datos | | | |
| `Nuevos_Proyectos/Financiera/docs/payroll-architecture.md` | 2026-09-16 | 88 | Nómina | | | |
| `Nuevos_Proyectos/Financiera/docs/roadmap.md` | 2026-08-26 | 55 | Hoja de ruta | | | |
| `Nuevos_Proyectos/Comunicaciones/README.md` | 2026-12-04 | 200 | Visión general de Comunicaciones | | | |
| `Nuevos_Proyectos/Comunicaciones/DEPLOY_LINUX.md` | 2026-11-11 | 258 | Despliegue de Comunicaciones | | | |
| `Nuevos_Proyectos/Comunicaciones/DescargadorFacturas/NativeHost/README.txt` | 2026-11-11 | 23 | Host nativo de la extensión | | | |

## Contradicciones

<!-- Se llena en F1c. -->

## Preguntas

De la ficha:

- Quién decide qué entre Juan, Sergio y Alejandro.
- El cuarto protocolo que Alejandro quiere (lo dirá después).
