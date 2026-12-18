# DCCP — router para agentes de IA

Plataforma contable SaaS para Colombia (Financiera, Comunicaciones e Identity), en producción y en desarrollo activo. Esta documentación es privada de Alejandro y Sergio; el código es de Juan.

**Este archivo solo enruta.** La documentación vive en `dccp_Documentacion/` y las rutas de notas de abajo son relativas a esa carpeta. Las rutas al código empiezan por `app/` y son relativas al espacio de trabajo `dccp/`.

## Espacio de trabajo

| Pieza | Carpeta | Puerto | Rama |
|---|---|---|---|
| Landing DCCP Web (Node) | `app/server/`, `app/public/` | 3000 | `main` |
| Comunicaciones / ContaWeb (Express) | `app/Nuevos_Proyectos/Comunicaciones/` | 3001 | `main` |
| API de licencias (Express) | `app/Nuevos_Proyectos/LICENSE_API/` | 3002 | `main` |
| Financiera API e Identity API (Fastify) | `app/Nuevos_Proyectos/Financiera/apps/api/` | 4000 y 4001 | `main` |
| Financiera web (Next.js) | `app/Nuevos_Proyectos/Financiera/apps/web/` | 3003 | `main` |
| Webhook de despliegue | `app/DCCPWebHookGit/` | 9001 | `main` |
| Esta documentación | `dccp_Documentacion/` | — | `main` |

## Flujo de toda tarea

1. Lee `README.md`: es el índice, con una línea por nota.
2. Abre **solo** las notas que la tarea necesita (lo normal son 1 a 3) y el código que vas a tocar. No recorras la documentación.
3. Haz la tarea.
4. Si cambiaste código, una decisión o el estado del proyecto, sigue `09_Protocolos/actualizar_documentacion.md` (`/actualizar-docs`).

## Qué leer según la tarea

| Vas a… | Lee |
|---|---|
| Ubicar algo en el código | `02_Arquitectura/mapa_codigo.md` |
| Crear o cambiar una pantalla de Financiera | `mapa_codigo` → `05_Modulos/<módulo>.md` → `04_Diseno/sistema_visual.md` → `03_Reglas/convenciones.md` |
| Cambiar un endpoint de la API de Financiera | `mapa_codigo` → `05_Modulos/<módulo>.md` → `03_Reglas/invariantes.md` |
| Agregar o cambiar una tabla (migración Prisma) | `02_Arquitectura/datos.md` → `05_Modulos/<módulo>.md` → `02_Arquitectura/despliegue.md` |
| Tocar permisos por plan o por pantalla | `05_Modulos/planes_y_suscripciones.md` → `03_Reglas/invariantes.md` |
| Trabajar en Comunicaciones (herramientas DIAN, chat, calendario) | `05_Modulos/<módulo>.md` → `02_Arquitectura/integraciones.md` |
| Cambiar la extensión de Chrome | `05_Modulos/descargador_facturas.md` → `02_Arquitectura/integraciones.md` |
| Desplegar, PM2, variables de entorno, versión de Node | `02_Arquitectura/despliegue.md` → `02_Arquitectura/entorno_local.md` |
| Actualizar una dependencia o cambiar la versión de algo (Node, Next.js, Prisma) | `02_Arquitectura/stack.md` → `02_Arquitectura/despliegue.md` |
| Correr el proyecto o las pruebas | `09_Protocolos/pruebas.md` (`/probar`) → `02_Arquitectura/pruebas_y_ejecucion.md` |
| Algo que toque una regla contable o tributaria | `01_Contexto/restricciones.md` → `05_Modulos/<módulo>.md` → `01_Contexto/glosario.md` |
| Entender un término | `01_Contexto/glosario.md` |
| Saber cómo va el proyecto o qué falta | `08_Estado/estado_actual.md`, `08_Estado/pendientes.md` |
| Algo que suene a decisión del equipo | `06_Decisiones/abiertas.md` y `06_Decisiones/tomadas.md` |
| Resolver un identificador (`D-NN`, `A-NN`, `P-NN`) o un documento viejo de `app/` | `equivalencias.md` |

## Cómo trabajar con la documentación

- **Leer:** entra siempre por el índice. Sigue un enlace de *Ver también* solo si su razón sirve a tu tarea: cada enlace es un archivo más.
- **Buscar sin abrir:** `^resumen:` en todas las notas da un mini índice; el nombre de un archivo da quién lo enlaza; `^modulo:` y `^tipo:` filtran; `[sin verificar]` da lo que nadie confirmó.
- **Confiar:** si una nota y el código no coinciden, manda el código: avisa y corrige la nota. `revisado:` dice cuándo se contrastó; `verificado:` dice si Alejandro la comprobó. `[sin verificar]` no es un hecho. `Archivo/` es historia.
- **Escribir:** una sola fuente por tema; se enlaza, no se copia. Notas de un tema, de 250 líneas como máximo, con frontmatter y *Ver también*. Enlaces markdown relativos, nunca `[[ ]]`. Toda nota nueva entra al índice. Plantillas en `09_Protocolos/Plantillas/`.
- **Estado y registro:** las notas de estado se reescriben; `bitacora` y `tomadas` solo suman filas.
- **No inventar:** lo que no confirman el código ni el equipo lleva `[sin verificar]` o va a `06_Decisiones/abiertas.md`.

El detalle está en `03_Reglas/documentacion.md`.

## Reglas que no se saltan

- **`app/` es el repositorio de Juan.** Nada de IA ahí: ningún `CLAUDE.md`, `AGENTS.md`, `.claude/`, `.cursor/` ni archivo de esta documentación. En commits, ramas y PR, cero rastro de IA: sin `Co-Authored-By`, sin «Generated with», sin ramas `claude/…`, sin nombrar herramientas de IA. Todo con la cuenta `esteban-2002`. Detalle: `03_Reglas/git.md`.
- **Construye solo lo que te piden**, con el alcance exacto. Lo que falte fuera del pedido se avisa y no se hace: `03_Reglas/trabajo_con_ia.md`.
- **No decides por el equipo.** Contradicciones, alcance, permisos y reglas de negocio se preguntan: `06_Decisiones/abiertas.md`.
- **Las reglas contables y la normativa colombiana mandan:** `01_Contexto/restricciones.md`. Antes de dar una norma tributaria como hecho, avisa que puede haber cambiado.
- **Git en `app/`:** ramas y PR; nunca `push --force` en ramas compartidas; nada directo a `main` salvo que Juan lo diga; sin commits ni push que no te pidan.
- **Si una nota y el código no coinciden, manda el código.** Avisa y corrige la nota.
- **Instalar:** lo que piden los manifiestos para correr el proyecto, sí (`09_Protocolos/pruebas.md`). Una dependencia nueva en `app/` o cualquier otra cosa, se pregunta.
- **Sin secretos** en la documentación ni en el chat: de las variables de entorno, solo los nombres.

## Lo que no se lee salvo que te lo pidan

- `Aprendizaje/`: notas de estudio de Alejandro. Solo con el protocolo de aprendizaje (`/aprender` o «activa el protocolo de aprendizaje»).
- `Archivo/`: el inventario, el esqueleto y el plan de la migración. Es histórico.
- Secretos de `app/`: `.env`, `.env.*` (salvo `.env.example`), `*.pem`, `*.key`, `.backups/`, `Nuevos_Proyectos/Comunicaciones/Historico/`. No se abren ni se copian.

## Comandos

| Comando | Protocolo |
|---|---|
| `/actualizar-docs` | `09_Protocolos/actualizar_documentacion.md` |
| `/aprender <tema>` | `09_Protocolos/aprendizaje.md` |
| `/probar <qué>` | `09_Protocolos/pruebas.md` |

Los comandos de cada proyecto de `app/` (arrancar, probar, revisar) y su último resultado están en `02_Arquitectura/pruebas_y_ejecucion.md`.
