---
resumen: "Esqueleto propuesto en F2: árbol de la documentación, cada nota con su resumen y sus fuentes, módulos, aprendizaje, protocolos y tabla de tareas."
tipo: plan
origen: "plan_documentacion_inteligente.md F2 + inventario.md + guía «Forma de trabajo y aprendizaje» de Alejandro (2026-12-16)"
actualizado: 2026-12-17
revisado: 2026-12-17
---

# Esqueleto de la documentación (F2)

Estado: **aprobado por Alejandro el 2026-12-17 (Parada 2)**. Lo que ya está escrito se marca en `inventario.md`.

## 1. Árbol

```text
dccp/                               ← espacio de trabajo (no es repositorio)
├── CLAUDE.md                       ← local, sin versionar: @dccp_Documentacion/AGENTS.md
├── .claude/commands/  →  enlace (junction) a dccp_Documentacion/.claude/commands/
├── app/                            ← repo de Juan: solo lectura, nada de IA
└── dccp_Documentacion/
    ├── AGENTS.md  CLAUDE.md  README.md  equivalencias.md
    ├── .gitignore  .gitattributes  .claude/commands/
    ├── 01_Contexto/      que_es_dccp, equipo, restricciones, glosario
    ├── 02_Arquitectura/  mapa_codigo, vision_general, stack, datos, integraciones,
    │                     despliegue, pruebas_y_ejecucion, entorno_local
    ├── 03_Reglas/        invariantes, aislamiento, convenciones, git, trabajo_con_ia,
    │                     lista_de_salida, documentacion
    ├── 04_Diseno/        sistema_visual
    ├── 05_Modulos/       20 notas (sección 3)
    ├── 06_Decisiones/    abiertas, tomadas
    ├── 08_Estado/        estado_actual, pendientes, bitacora
    ├── 09_Protocolos/    actualizar_documentacion, aprendizaje, pruebas, Plantillas/
    ├── Aprendizaje/      ← escondida: solo con el protocolo de aprendizaje
    │   ├── README.md  ruta.md
    │   ├── conceptos/  flujos/  bitacora/     (se llenan en las sesiones)
    │   └── plantillas/  concepto.md, flujo.md, sesion.md
    └── Archivo/Migracion/  inventario, esqueleto y, al final, copia del plan
```

No se crean: `07_Planes/` (no hay planes largos), `Guias/` (ningún documento viejo es un tutorial que siga sirviendo tal cual), `Archivo/Original/` (F8 no mueve nada de `app/`), `01_Contexto/alcance.md` (nadie lo ha definido), `03_Reglas/capas.md` (el código no tiene capas: cada módulo es un archivo de rutas), `06_Decisiones/riesgos.md` y `08_Estado/trabajo.md` (no hay riesgos ni tickets que seguir todavía).

## 2. Notas, resumen y fuentes

Fuentes: **C** = código de `app/` al commit `415e787` · **G** = historial de git · **U** = lo que dijo Alejandro · **D** = documento viejo (ruta en `app/`) · **P** = el plan · **A** = guía «Forma de trabajo y aprendizaje».

| Nota | Resumen | Fuentes |
|---|---|---|
| `AGENTS.md` | Router: qué leer según la tarea, reglas que no se saltan y comandos | P, U, todas las notas |
| `CLAUDE.md` | `@AGENTS.md` y la lista de comandos | P |
| `README.md` | Índice: *Por dónde entrar* y una línea por nota | P |
| `equivalencias.md` | Cada documento viejo de `app/` → la nota que recoge su contenido; qué son `D-NN`, `A-NN`, `P-NN` | Inventario |
| `01_Contexto/que_es_dccp.md` | Qué es la plataforma DCCP, sus productos (Financiera, Comunicaciones, Identity), para quién es y en qué etapa está | D `README.md`, READMEs de Financiera y Comunicaciones, `docs/GESTION_...` (pilares); U |
| `01_Contexto/equipo.md` | Juan (cliente y dueño del repo), Sergio y Alejandro (socios); quién decide qué (abierta) | U, G |
| `01_Contexto/restricciones.md` | Lo que manda: normativa colombiana, las 7 reglas contables innegociables con su estado en el código, y las condiciones de Juan | A §7, D `accounting-rules.md`, guía de configuración, C |
| `01_Contexto/glosario.md` | Término contable → nombre en el código → nota (comprobante → `JournalEntry`, `journal-entries`…) | C, D, A §6 |
| `02_Arquitectura/mapa_codigo.md` | Árbol comentado de `app/` y una tabla por módulo con carpeta, endpoints, pantallas y nota | C |
| `02_Arquitectura/vision_general.md` | Las 7 apps de PM2, las 3 bases, el login global y cómo se hablan; incluye la landing | C, D `PROPUESTA-...`, `SETUP-POSTGRES-OCI.md` |
| `02_Arquitectura/stack.md` | Versiones reales por proyecto y por qué se eligieron cuando se sabe | Manifiestos y lockfiles |
| `02_Arquitectura/datos.md` | Los 4 esquemas Prisma (68 modelos), entidades centrales y lo que hace cumplir la base. Se parte en dos si pasa de 250 líneas | C, D `database.md` |
| `02_Arquitectura/integraciones.md` | DIAN vía proveedor tecnológico, correo SMTP, Web Push, extensión de Chrome y licencias, respaldos `pg_dump`, Cloudflared; nombres de variables | C, `.env.example`, D `API-PROVEEDOR-...` |
| `02_Arquitectura/despliegue.md` | Servidor OCI, PM2, webhook, `build-production.sh`, migraciones y el hueco de Financiera (A-03) | C, D `INSTALACION_LINUX_OCI.md`, `DCCPWebHookGit/README.md`, `DEPLOY_LINUX.md`, `SETUP-POSTGRES-OCI.md` |
| `02_Arquitectura/pruebas_y_ejecucion.md` | Comandos para arrancar, probar y revisar cada proyecto, con el resultado real de correrlos | C (scripts), ejecución en F4 |
| `02_Arquitectura/entorno_local.md` | Este PC: Windows 10, Node 24 frente a 20, PostgreSQL 18, `pnpm`, rutas con espacios, identidad `esteban-2002`, hooks y el enlace de comandos | U, configuración hecha el 2026-12-17 |
| `03_Reglas/invariantes.md` | Lo que toda pieza nueva respeta y cómo lo hace este código: JWT, `requireTenant`, `requirePermission`, `AppError`, auditoría, `Decimal(18,2)`, Zod, eventos SSE | C (`middlewares/`, `plugins/`, `lib/`) |
| `03_Reglas/aislamiento.md` | Cómo se separan los datos por empresa (`companyId`, `x-company-id`) y por producto, y sus límites | C, D `architecture.md` |
| `03_Reglas/convenciones.md` | Nombres (código en inglés, interfaz en español), un archivo `*.routes.ts` por módulo, linters, estilo de commits | C, G |
| `03_Reglas/git.md` | `app/` (ramas, PR, cero rastro de IA, identidad, hooks) y `dccp_Documentacion` (commits directos a `main`) | U, guía de configuración, G |
| `03_Reglas/trabajo_con_ia.md` | Construir solo lo pedido, qué preguntar antes de decidir, nada de IA en `app/` | P anexo F, U |
| `03_Reglas/lista_de_salida.md` | Qué se comprueba antes de dar algo por terminado: typecheck, lint, pruebas, `node --check`, actualizar la documentación | C (scripts), P |
| `03_Reglas/documentacion.md` | Cómo está organizada y cómo se escribe esta documentación; Obsidian; el campo `verificado`; la carpeta de aprendizaje | P §5-6, U |
| `04_Diseno/sistema_visual.md` | Variables CSS y colores de Tailwind, tema claro y oscuro, `AppLayout`, `Sidebar`, `AppWindows`, `ModuleChrome` | C (`globals.css`, `tailwind.config.js`, `components/layout/`) |
| `06_Decisiones/abiertas.md` | Preguntas sin cerrar, `A-NN`. Un agente no las resuelve | Inventario |
| `06_Decisiones/tomadas.md` | Decisiones confirmadas, `D-NN` (ver sección 6) | D, G, U |
| `08_Estado/estado_actual.md` | Corte (fecha y commits), pruebas y una línea por módulo con lo construido y lo que frena | C, G, F4 |
| `08_Estado/pendientes.md` | Errores vistos, deuda técnica, reglas sin prueba, marcas `[sin verificar]`, `P-NN` | Inventario, notas |
| `08_Estado/bitacora.md` | Un hecho por fila: hitos del historial de git y, al final, esta migración | G |
| `09_Protocolos/actualizar_documentacion.md` | Qué notas se tocan cuando cambia código, una decisión o el estado | P anexo E |
| `09_Protocolos/aprendizaje.md` | Activa el modo tutor: cómo se elige un tema, se explica, se recorre, se verifica y se registra | A §3, §5, §9; U |
| `09_Protocolos/pruebas.md` | Cómo preparar el entorno, correr el proyecto y las pruebas, y dónde anotar resultados | C, F4 |
| `09_Protocolos/Plantillas/nota.md`, `modulo.md` | Plantillas de nota y de módulo | P anexo D |

## 3. Módulos (20)

Los 23 candidatos del inventario quedan en 20: **Auditoría** pasa a `invariantes` (cómo se escribe la pista) y `mapa_codigo` (la pantalla `/audit`); **Notificaciones push**, a `integraciones`; **Landing**, a `vision_general`. Los centros de costo van con Presupuestos.

| Nota (`05_Modulos/`) | Código (`app/Nuevos_Proyectos/…`) |
|---|---|
| **Contabilidad** | |
| `comprobantes.md` ← primera, para la Parada 3 | `Financiera/apps/api/src/modules/journal-entries/`, modelo `VoucherSequence`; web `app/journal-entries/**`, `components/journal-entries/` |
| `plan_de_cuentas.md` | `modules/accounts/`, `lib/puc-seeder.ts`, PUC de `packages/shared`; web `app/accounts`, `AccountCombobox.tsx` |
| `terceros.md` | `modules/third-parties/`; web `app/third-parties`, `ColombiaLocationFields.tsx` |
| `conceptos_y_retenciones.md` | `modules/concepts/`; web `app/concepts` |
| `periodos.md` | `modules/periods/`, `lib/periods.ts`; web `app/periods` |
| `reportes.md` | `modules/reports/` (`reports.routes.ts`, `reports.pdf.ts`); web `app/reports`, `app/dashboard` |
| `tesoreria.md` | `modules/treasury/`; web `app/treasury` |
| `carga_masiva.md` | `modules/masivos/`; web `app/masivos/**`; `outputs/plantilla-carga-contable/` (raíz de `app/`) |
| **Operaciones** (todas en `modules/operations/operations.routes.ts`, pantalla `app/operations`) | |
| `facturacion_y_cartera.md` | Facturas, pagos, acuerdos de pago, cartera por edades, estado de cuenta, documentos electrónicos, proveedor tecnológico (`technology-provider.ts`), automatización; `SalesInvoiceForm.tsx`, `OperationalPaymentVoucherForm.tsx` |
| `bancos.md` | Cuentas bancarias, movimientos, importación, cruce automático, conciliación |
| `inventarios.md` | Productos, bodegas, movimientos, saldos, traslados, conteos. Se llama `inventarios` para no confundirse con `Archivo/Migracion/inventario.md` |
| `activos_fijos.md` | Activos, depreciación, mejoras, deterioro, baja (`fixed-assets.ts`) |
| `presupuestos.md` | Presupuestos y su ejecución, centros de costo |
| `impuestos.md` | Periodos tributarios, pagos, resumen, exógena |
| `nomina.md` | `modules/payroll/` (rutas, `outbox.ts`, `epayroll.provider.ts`) y la nómina de `operations` (A-04) |
| **Plataforma** | |
| `empresas_y_usuarios.md` | `modules/companies/`, `modules/identity/`, registro e invitaciones de `modules/auth/`; web `app/company/settings`, `app/users`, `app/register`, `app/accept-invitation`, `app/profile`, `CompanySettingsPageView.tsx` |
| `planes_y_suscripciones.md` | `modules/superadmin/`, suscripción de `companies` e `identity`, `lib/plan-access.ts`, catálogo en `packages/shared/src/constants/`; web `app/superadmin/**`, `app/subscription`, `SubscriptionContent.tsx`, `PlanPermissionsEditor.tsx` |
| **Comunicaciones** | |
| `herramientas_dian.md` | `Comunicaciones/server.js` (`/api/tools/*`, `/api/causacion/*`), `Comunicaciones/public/` |
| `descargador_facturas.md` | `Comunicaciones/DescargadorFacturas/` (extensión y host en Go), `LICENSE_API/`, `/api/extension/*` |
| `corporate.md` | `Comunicaciones/server/corporate-chat.js`, rutas `/corporate`, calendario |

Pantallas por ubicar en F4: `/accounting`, `/billing`, `/portal`, `/journal-entries/new_v1` y `app/page.tsx`.

## 4. Aprendizaje (escondido)

- **Por qué no se ve:** la carpeta no lleva número, como `Archivo/`. `AGENTS.md` la pone en *Lo que no se lee salvo que te lo pidan*, y el índice principal solo dice que existe. Tiene su propio `README.md`.
- **Cómo se activa:** con `/aprender <tema>` o pidiendo «activa el protocolo de aprendizaje». El protocolo vive en `09_Protocolos/aprendizaje.md`.
- **Qué hace el modo tutor** (de la guía de Alejandro): explica antes de tocar nada, con ejemplos sencillos y sin asumir contabilidad; propone mini ejercicios en vez de dar la solución; avisa cuando una regla tributaria puede haber cambiado; los ejercicios van en el worktree `lab/` (se crea la primera vez que haga falta).
- **Ciclo de una sesión:** elegir tema de `ruta.md` → explicación sin modificar código → Alejandro lo recorre en el código o en la app → mini ejercicio → nota de concepto o de flujo → `verificado` de las notas que confirmó → registro en `bitacora/AAAA-MM-DD.md`.
- **`ruta.md`:** el orden sugerido, de la guía de Alejandro: stack y arranque → modelo de datos → partida doble y comprobantes → un flujo de punta a punta (factura de venta) → pruebas existentes → multiempresa → retenciones e impuestos → cierre y reportes → facturación electrónica → nómina. Cada paso enlaza la nota del proyecto y los archivos de código, con su estado (pendiente, visto, verificado).
- **Sin notas de relleno:** `conceptos/`, `flujos/` y `bitacora/` nacen en las sesiones. Al terminar el plan solo existen `README.md`, `ruta.md` y las tres plantillas (sesión, flujo y concepto, tomadas de la guía).
- **Verificar como ejercicio:** toda nota de la documentación lleva `verificado: false` hasta que Alejandro la compruebe en el código. Buscar `verificado: false` da la lista de lo que falta por estudiar.

## 5. Protocolos y comandos

| Protocolo | Comando | Qué hace |
|---|---|---|
| `09_Protocolos/actualizar_documentacion.md` | `/actualizar-docs` | Tras una tarea que cambió código, decisiones o estado, actualiza solo las notas afectadas y dice cuáles |
| `09_Protocolos/aprendizaje.md` | `/aprender <tema>` | Modo tutor (sección 4) |
| `09_Protocolos/pruebas.md` | `/probar <qué>` | Prepara el entorno si hace falta, corre el proyecto o las pruebas y anota el resultado |
| (el cuarto, que Alejandro dirá) | — | Queda como pregunta abierta |

- Cada comando es un archivo de una línea que remite a su protocolo (anexo G del plan).
- Los comandos se versionan en `dccp_Documentacion/.claude/commands/`. Para que funcionen al abrir Claude Code desde `dccp/`, `dccp/.claude/commands` es un enlace de carpeta (junction de Windows) hacia esa carpeta; así hay una sola copia. Sergio, en su equipo, crea el mismo enlace.
- `dccp/CLAUDE.md` (local) importa `@dccp_Documentacion/AGENTS.md`. `dccp_Documentacion/CLAUDE.md` importa `@AGENTS.md`.

## 6. Formato e identificadores

- **Frontmatter:** los cinco campos del plan (`resumen`, `tipo`, `origen`, `actualizado`, `revisado`) más `verificado: false` (o la fecha en que Alejandro la comprobó). Las notas de módulo suman `modulo` y `codigo`; las de estado, `corte`.
- **Rutas al código:** relativas al espacio de trabajo, como `` `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/journal-entries/journal-entries.routes.ts` ``.
- **Identificadores:** `D-NN` (decisiones tomadas), `A-NN` (abiertas), `P-NN` (pendientes). No hay tickets todavía; cuando exista el Notion o Trello se agrega `08_Estado/trabajo.md`.
- **Decisiones iniciales (`tomadas`):** D-01 tres bases y login global en Identity · D-02 nómina como monolito modular con Outbox · D-03 permisos por plan versionados y códigos `01`–`03` · D-04 Corporate en todos los planes · D-05 la DIAN se integra mediante un proveedor tecnológico desacoplado · D-06 Node 20 fijado en producción · D-07 condiciones de Juan (cuenta secundaria, cero rastro de IA) · D-08 documentación privada con aprendizaje escondido.
- **Abiertas iniciales:** A-01 comprobantes asentados · A-02 `passwordHash` en `financiera` · A-03 despliegue de Financiera · A-04 nómina duplicada · A-05 Plan Básico · A-06 PDF comercial · A-07 quién decide · A-08 cuarto protocolo.
- **Archivos del repositorio:** `.gitignore` (ignora `.obsidian/` salvo `app.json`, que guarda la configuración de enlaces) y `.gitattributes` (`* text=auto eol=lf`, para quitar los avisos de fin de línea).

## 7. Qué leer según la tarea (borrador para `AGENTS.md`)

| Vas a… | Lee |
|---|---|
| Crear o cambiar una pantalla de Financiera | `mapa_codigo` → `05_Modulos/<módulo>` → `04_Diseno/sistema_visual` → `03_Reglas/convenciones` |
| Cambiar un endpoint de la API de Financiera | `mapa_codigo` → `05_Modulos/<módulo>` → `03_Reglas/invariantes` |
| Agregar o cambiar una tabla (migración Prisma) | `02_Arquitectura/datos` → `05_Modulos/<módulo>` → `02_Arquitectura/despliegue` |
| Tocar permisos por plan o por pantalla | `05_Modulos/planes_y_suscripciones` → `03_Reglas/invariantes` |
| Trabajar en Comunicaciones (herramientas DIAN, chat, calendario) | `05_Modulos/<módulo>` → `02_Arquitectura/integraciones` |
| Cambiar la extensión de Chrome | `05_Modulos/descargador_facturas` → `02_Arquitectura/integraciones` |
| Desplegar, PM2, variables de entorno, versión de Node | `02_Arquitectura/despliegue` → `02_Arquitectura/entorno_local` |
| Correr el proyecto o las pruebas | `02_Arquitectura/pruebas_y_ejecucion` (o `/probar`) |
| Algo que toque una regla contable o tributaria | `01_Contexto/restricciones` → `05_Modulos/<módulo>` → `01_Contexto/glosario` |
| Cómo va el proyecto / qué falta | `08_Estado/estado_actual` / `08_Estado/pendientes` |
| Algo que suene a decisión del equipo | `06_Decisiones/abiertas` y `06_Decisiones/tomadas` |
| Un documento viejo de `app/` o un identificador | `equivalencias` |

## Ver también

- [inventario](inventario.md) — de dónde salen los módulos, los veredictos y las preguntas
