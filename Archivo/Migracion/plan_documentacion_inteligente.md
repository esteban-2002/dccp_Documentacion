---
resumen: "Plan para montar en cualquier proyecto de software una documentación que un agente de IA recorre leyendo poco: router, índice, notas cortas enlazadas y un protocolo para mantenerla. Se construye desde el código actual y lo que diga el usuario."
tipo: plan
version: 1
fecha: 2026-10-15
para: "Un agente de IA (Claude Sonnet u Opus, GPT u otro) que lo ejecuta; el usuario decide y aprueba en cada Parada"
origen: "Sistema de documentación de AdMind (bóveda revisada el 2026-10-11), generalizado"
---

# Plan: documentación eficiente para agentes de IA

> [!IMPORTANT]
> **Para la persona que lo usa:** copia este archivo al proyecto (o dale al agente su ruta) y abre un chat con: *«Ejecuta `plan_documentacion_inteligente.md` en este proyecto»*. En ese mismo mensaje puedes adelantar lo que sepas de la sección 3 (la ficha); lo que falte, el agente te lo pregunta. El agente se detiene en cada **Parada** y no sigue hasta que respondas.

## 0. Instrucciones para el agente

Lee el plan completo antes de hacer nada. Después:

1. Busca en el espacio de trabajo un archivo `Archivo/Migracion/inventario.md`. Si existe, el plan ya empezó en otro chat: lee su sección *Estado de la ejecución* y retoma en la primera fase sin marcar. Si no existe, empieza en F0.
2. Trabaja fase por fase y en orden. Cada fase dice qué lees, qué escribes, cuándo está hecha y si termina en una **Parada**.
3. En una Parada muestras lo que se pide y esperas la respuesta. No adelantas trabajo de la fase siguiente mientras tanto.
4. Al terminar cada fase, marca su casilla en *Estado de la ejecución* del inventario, con la fecha. Así otro chat puede retomar si este se corta.
5. Lo que el usuario diga en el chat manda sobre este plan, salvo las reglas de la sección 4 (no borrar, no secretos, no instalar).
6. Al final de cada fase, di en el chat en dos o tres líneas qué hiciste y qué sigue.

## 1. Qué se construye

Una documentación con la que un agente resuelve una tarea leyendo cuatro cosas, no el proyecto entero:

```text
AGENTS.md (router) → README.md (índice) → 1 a 3 notas → README.md de la carpeta de código que va a tocar
```

| Pieza | Qué es |
|---|---|
| `AGENTS.md` (router) | Qué leer según la tarea, cómo trabajar con la documentación, reglas que no se saltan y comandos. **Apunta, no resume**: no lleva conocimiento del negocio |
| `CLAUDE.md` | Una línea que importa `AGENTS.md` (`@AGENTS.md`) y, si los hay, la lista de comandos |
| `README.md` (índice) | Una tabla *Por dónde entrar* y una línea por nota, agrupadas por carpeta |
| Notas | Cortas, de un solo tema, con frontmatter y una sección final *Ver también* |
| `09_Protocolos/actualizar_contexto.md` | Qué nota se toca cuando cambia algo, para que la documentación no se pudra |
| `equivalencias.md` | Dónde quedó cada documento viejo y qué es cada identificador (`D-03`, `R-07`, un ticket) |
| `Archivo/` | La documentación vieja, tal cual, fuera del recorrido del agente |

### Por qué ahorra tokens

- El agente lee el índice, que es barato, y salta directo a la nota. No explora carpetas.
- Cada nota tiene un `resumen:` de una línea: buscar `^resumen:` en todas da un mini índice sin abrir ningún archivo.
- Cada enlace de *Ver también* dice **por qué** se relacionan dos notas, y el agente decide si lo sigue sin abrirlo.
- Hay una sola fuente por tema: el agente no lee dos versiones ni tiene que adivinar cuál es la cierta.

**Sobre los enlaces y el grafo.** Un agente no carga un grafo: cada enlace que sigue es un archivo más que lee. Lo que ahorra es que el enlace le dice **dónde** está lo que busca, en vez de buscar a ciegas. Quién enlaza a una nota se averigua buscando su nombre de archivo. Por eso los enlaces van en **markdown con ruta relativa**, como `[ventas](../05_Modulos/ventas.md)`: un agente los abre, GitHub los renderiza, VS Code los sigue y Obsidian los dibuja en su grafo. Los de doble corchete (`[[ventas]]`) solo funcionan en Obsidian y no se usan. Quien no use Obsidian no pierde nada.

## 2. De dónde sale cada cosa

Este plan no traslada la documentación vieja: **reconstruye la documentación desde el código actual y desde lo que diga el usuario**, y usa lo viejo como pista.

| Prioridad | Fuente | Manda sobre |
|---|---|---|
| 1 | Lo que diga el usuario en el chat | La intención, el negocio, el alcance, las decisiones, el equipo y qué documentos siguen vigentes |
| 2 | El código actual (y el esquema de la base, si lo hay) | Lo que el sistema hace: módulos, reglas, endpoints, datos, comandos, versiones |
| 3 | El historial de git | Fechas, orden de los cambios y quién trabaja en qué |
| 4 | Documentos que el usuario marcó vigentes **y** que coinciden con el código | Se aprovechan casi tal cual |
| 5 | El resto de la documentación vieja | Solo pistas: qué buscar en el código y qué preguntar |

Cuando las fuentes chocan:

- **Documento contra código:** manda el código. La contradicción se anota en el inventario (F1). Si el documento parece describir lo que el sistema *debería* hacer, se le pregunta al usuario si es un error del código o un documento viejo.
- **Usuario contra código:** el usuario manda sobre lo que se quiere; el código, sobre lo que existe. Si chocan («eso ya funciona» y el código dice que no), se escribe lo que hay y la diferencia va a `08_Estado/pendientes.md` o a `06_Decisiones/abiertas.md`. No se corrige ninguno de los dos en silencio.
- **Nadie lo confirma:** si ni el código ni el usuario lo sostienen, no entra como hecho. Se marca `[sin verificar]` con su fuente, o va a `abiertas.md` como pregunta. **Nunca se inventa** una regla de negocio, una decisión ni una fecha.

## 3. Ficha del proyecto

Se llena en F0. Primero deduces del código y de los archivos todo lo que puedas; después preguntas **en un solo mensaje** lo que falte, mostrando lo deducido para que el usuario lo corrija.

| # | Dato | Se deduce de |
|---|---|---|
| 1 | Nombre del proyecto, qué hace, para quién y en qué etapa está (desarrollo, piloto, producción) | README raíz, manifiesto (`package.json`, `pyproject.toml`…), nombres de módulos |
| 2 | Carpetas: raíz del espacio de trabajo, repositorios de código y dónde está la documentación existente, incluida la que no es markdown (Word, PDF, wiki, Notion, Drive) | Listado de carpetas y de archivos de documentación |
| 3 | Dónde vivirá la documentación nueva: **a)** carpeta `docs/` dentro del repositorio, recomendada si hay un solo repositorio; **b)** un repositorio propio junto a los de código, recomendado si hay varios | Cuántos repositorios hay |
| 4 | Idioma de la documentación, y el del código si es otro (el glosario los cruza) | Comentarios y nombres del código |
| 5 | Equipo: quiénes son, qué hace cada uno y quién decide | `git log` (autores) |
| 6 | Qué documentos sabe el usuario que siguen vigentes y cuáles sabe que están muertos | — |
| 7 | Lo que manda sobre todo lo demás: ley, normativa, contrato, cliente, seguridad. «Ninguna» es una respuesta válida | Documentos viejos |
| 8 | Cómo se sigue el trabajo: historias o tickets (dónde viven y formato del identificador: `HU-12`, `#123`, `PROJ-45`), sprints, fechas de entrega | Mensajes de commit, documentos viejos |
| 9 | Git: ramas, a cuál va el trabajo diario y si puedes hacer commits durante este plan (por defecto, no) | `git branch -a` |
| 10 | Qué no se toca ni se instala sin preguntar | Configuración, CI |
| 11 | Qué herramientas de IA usa el equipo (Claude Code, Codex, Cursor, Copilot, Gemini…). Define si hacen falta archivos puente además de `AGENTS.md` | Archivos `CLAUDE.md`, `.cursor/`, `.github/copilot-instructions.md`, `GEMINI.md` |
| 12 | Si alguien usa Obsidian | Carpeta `.obsidian/` |
| 13 | Dónde están los secretos (`.env`, carpetas de credenciales). No los abres | `.gitignore` |
| 14 | Permisos: ¿puedes ejecutar el proyecto o las pruebas para verificar comandos, sin instalar nada? ¿Crear `README.md` en las carpetas de código (F7)? ¿Mover los documentos viejos a `Archivo/` (F8)? | — |
| 15 | Las 5 a 8 tareas más comunes en el proyecto («agregar un campo a una entidad», «corregir un endpoint», «cambiar una pantalla»…). Con ellas se arma la tabla *Qué leer según la tarea* | Commits recientes |

## 4. Reglas del agente durante este plan

- **No borras ningún archivo.** Lo viejo se mueve a `Archivo/` en F8, con permiso.
- **No tocas código del producto.** Fuera de la carpeta de documentación solo escribes los routers (F3) y, con permiso, los `README.md` de carpeta (F7).
- **No instalas ni descargas nada.** Si un comando necesita dependencias que no están, lo anotas como «sin ejecutar».
- **No abres archivos de secretos.** De las variables de entorno solo usas `.env.example` o los **nombres** que lee el código, nunca valores. Si un documento viejo trae contraseñas, tokens o claves, no los copias y avisas.
- **Sin commit ni push** salvo que la ficha (punto 9) lo autorice o el usuario lo pida.
- **No decides por el equipo.** Alcance, roles, permisos, contradicciones y todo lo que sea una decisión va a `06_Decisiones/abiertas.md` como pregunta.
- **Si ves un error en el código mientras documentas**, lo anotas en `08_Estado/pendientes.md` y avisas. No lo arreglas.
- **Cuida tus propios tokens:** lista y busca antes de leer; lee los archivos que concentran información (tabla de F1a), no todos; no pegues código en las notas: un resumen y la ruta.
- Las rutas con espacios van entre comillas en la terminal.

## 5. Estructura objetivo

Los números de carpeta son fijos para que todos los proyectos se vean igual; si una carpeta no aplica, se omite y el hueco en la numeración queda. Se crean solo las carpetas y notas que tendrán contenido real: **ninguna nota vacía ni de relleno**.

```text
<carpeta_docs>/
├── AGENTS.md  CLAUDE.md  README.md  equivalencias.md
├── 01_Contexto/      qué es el proyecto, alcance, equipo, restricciones, glosario
├── 02_Arquitectura/  cómo está hecho y dónde está cada cosa
├── 03_Reglas/        lo que se respeta al construir y al trabajar
├── 04_Diseno/        sistema visual (solo si la interfaz tiene uno)
├── 05_Modulos/       una nota por módulo de negocio
├── 06_Decisiones/    abiertas y tomadas
├── 07_Planes/        planes de trabajo largos (opcional)
├── 08_Estado/        cómo va: estado, pendientes, bitácora, trabajo
├── 09_Protocolos/    tareas que se repiten y sus plantillas
├── Guias/            tutoriales largos para personas, con fecha de corte (opcional)
└── Archivo/          Original/ (la documentación vieja) y Migracion/ (el inventario)
```

### Las notas

| Carpeta | Nota | ¿Cuándo? | Qué tiene | Sale de |
|---|---|---|---|---|
| Raíz | `equivalencias.md` | Si hay documentos viejos o identificadores | Documento o sección vieja → nota nueva; identificador → nota | Inventario |
| 01 | `que_es_<proyecto>.md` | Siempre | El problema, quién lo usa, qué hace y qué lo diferencia | Usuario, README raíz |
| 01 | `alcance.md` | Si el usuario lo define | Qué entra y qué no | Usuario |
| 01 | `equipo.md` | Si son dos o más | Quién es quién y quién decide qué | Usuario |
| 01 | `restricciones.md` | Si algo manda sobre todo (ley, normativa, contrato) | Reglas duras. Lo prohibido no existe en el sistema; no se programa como un permiso denegado | Usuario, documentos |
| 01 | `glosario.md` | Siempre | Término del negocio → nombre en el código → nota donde se explica | Código, usuario |
| 02 | `mapa_codigo.md` | Siempre | Árbol de carpetas comentado y una tabla por módulo: carpeta, qué hace, endpoints o pantallas, nota. **La entrada para ubicar código** | Código |
| 02 | `vision_general.md` | Siempre | Las piezas, cómo se hablan y un diagrama `mermaid` | Código |
| 02 | `stack.md` | Siempre | Versiones reales y por qué se eligieron (si se sabe) | Manifiestos y lockfiles |
| 02 | `pruebas_y_ejecucion.md` | Siempre | Comandos para arrancar, probar y revisar; cuántas pruebas hay y qué cubren | Scripts del manifiesto, configuración de pruebas |
| 02 | `datos.md` | Si hay base de datos | Entidades, relaciones y lo que la base hace cumplir (únicos, llaves, checks) | Modelos, esquemas, migraciones |
| 02 | `integraciones.md` | Si hay servicios externos | APIs, correo, pagos, colas: dónde se llaman y con qué variables | Código, nombres de variables |
| 02 | `despliegue.md` | Si hay CI/CD o servidor | Cómo llega a producción | Dockerfile, configuración de CI |
| 02 | `entorno_local.md` | Si la máquina tiene particularidades | Sistema operativo, versiones locales, rarezas | Usuario |
| 03 | `invariantes.md` | Siempre | Lo que toda pieza nueva respeta y **cómo lo hace este código**: autenticación, validación, formato de errores, borrado, auditoría, separación de datos | Código (middlewares, clases base, utilidades compartidas) |
| 03 | `capas.md` | Si el código tiene capas | Dirección de dependencias y qué va en cada archivo | Código |
| 03 | `aislamiento.md` | Si los datos se separan por cliente, país u organización | Cómo se filtra, dónde se hace cumplir y sus límites | Código |
| 03 | `convenciones.md` | Siempre | Nombres, estilo, linters y lo que no se toca sin preguntar | Configuración de linters, código, usuario |
| 03 | `git.md` | Siempre | Ramas, formato de commit, quién sube qué | Repositorio, usuario |
| 03 | `trabajo_con_ia.md` | Siempre | Construir solo lo pedido, qué preguntar en vez de decidir, cómo pedirle a un agente (anexo F) | Usuario, este plan |
| 03 | `lista_de_salida.md` | Siempre | Qué se comprueba antes de dar algo por terminado | Scripts, usuario |
| 03 | `documentacion.md` | Siempre | Cómo está organizada la documentación y cómo se escribe (secciones 5 y 6 de este plan, adaptadas) | Este plan |
| 04 | `sistema_visual.md` | Si hay tokens, componentes o guía visual | Principios, tokens, componentes y dónde están en el código | Código del frontend |
| 05 | `<modulo>.md` | Uno por módulo de negocio | Ver 6.6 | Código |
| 06 | `abiertas.md` | Siempre | Contradicciones y preguntas sin cerrar. Un agente no las resuelve | Inventario, usuario |
| 06 | `tomadas.md` | Siempre | Registro de decisiones, una fila por decisión: `D-NN`, fecha, decisión, quién y dónde quedó | Usuario, commits, documentos verificados |
| 06 | `riesgos.md` | Si el usuario los quiere seguir | `R-NN` con su mitigación | Usuario |
| 07 | `planes.md` | Si se trabaja con planes | Planes activos y hechos, con su nota vigente | — |
| 08 | `estado_actual.md` | Siempre | Corte: commits, pruebas, qué está construido por módulo y qué frena | Código, git, usuario |
| 08 | `pendientes.md` | Siempre | Lo que falta, por tipo: errores vistos, pruebas manuales, decisiones, deuda técnica, `[sin verificar]` | Inventario, notas |
| 08 | `bitacora.md` | Siempre | Un hecho por fila, con fecha y commit | Git |
| 08 | `trabajo.md` | Si hay historias o tickets | Identificador → módulo → estado → lo que le falta | Usuario, herramienta de seguimiento |
| 09 | `actualizar_contexto.md` | Siempre | Anexo E | Este plan |
| 09 | `Plantillas/nota.md` y `Plantillas/modulo.md` | Siempre | Anexo D | Este plan |

Se agregan otros protocolos solo si el usuario tiene tareas que se repiten (informes, releases, revisiones).

### Qué es un módulo

Una capacidad del negocio que un usuario nombraría («actividades», «países», «usuarios», «reportes»), no una capa técnica («controllers», «utils»).

- Si el código está ordenado por capas (`routes/`, `controllers/`, `services/`, `models/`), un módulo es el conjunto de archivos con el mismo nombre en cada capa.
- La infraestructura compartida (autenticación, conexión a la base, utilidades) no es un módulo: va a `02_Arquitectura/` o a `03_Reglas/invariantes.md`.
- Lo normal es entre 5 y 20 módulos. Si salen más, se agrupan los que comparten entidades.

### Dónde van los routers

| Disposición | `AGENTS.md` completo | `CLAUDE.md` | Las rutas de `AGENTS.md` son relativas a |
|---|---|---|---|
| Un repositorio con la documentación en `docs/` | Raíz del repositorio | Raíz del repositorio: `@AGENTS.md` | `docs/` (dilo en la primera línea del router) |
| Varios repositorios y uno de documentación | Raíz del repositorio de documentación | En ese repositorio `@AGENTS.md`; en la carpeta donde se abre el agente (raíz del espacio de trabajo), `@<repo_docs>/AGENTS.md` | La carpeta de documentación |
| Cada repositorio de código, en el caso anterior | Uno corto que apunta al completo (anexo B) | `@AGENTS.md` | — |

El `README.md` raíz de un repositorio de código es para personas y es lo que muestra GitHub: no se convierte en índice. El índice de la documentación es `<carpeta_docs>/README.md`.

## 6. Formato de las notas

### 6.1 Nombres

`snake_case`, sin espacios, tildes ni eñes (`diseno`, no `diseño`), para que los enlaces no lleven `%20` y funcionen igual en la terminal.

### 6.2 Frontmatter

```yaml
---
resumen: "Una frase: qué tiene la nota."
tipo: contexto | arquitectura | regla | diseno | modulo | decision | plan | estado | protocolo | indice
origen: "De dónde salió: código (rutas), usuario (fecha), documento viejo (ruta)"
actualizado: AAAA-MM-DD   # cuándo cambió lo que la nota dice
revisado: AAAA-MM-DD      # cuándo se contrastó por última vez con el código, haya cambiado o no
---
```

- Las notas de módulo llevan además `modulo:` (su nombre en el código), `codigo:` (sus carpetas o archivos) y, si hay seguimiento, `tickets:`.
- Las de estado llevan `corte:` (fecha y commit contra el que se escribieron).

### 6.3 Dos clases de nota

| Clase | Cuáles | Cómo se mantiene |
|---|---|---|
| **De estado** | `estado_actual`, `pendientes`, `trabajo`, `mapa_codigo`, `pruebas_y_ejecucion` y la sección *Cómo está construido* de cada módulo | Dice **cómo es hoy**. Cuando algo cambia, se reescribe la línea; no se apila un párrafo «al día tal» debajo |
| **De registro** | `bitacora`, `tomadas` y todo `Archivo/` | Una fila por hecho, con su fecha. No se reescribe |

### 6.4 Ver también

Toda nota termina en `## Ver también`: un enlace por cada nota relacionada y, después de la raya, por qué se relaciona. Si la nota habla de código, la última línea es la ruta al `README.md` de esa carpeta.

```markdown
## Ver también

- [datos](../02_Arquitectura/datos.md) — las tablas de este módulo y sus restricciones
- [abiertas](../06_Decisiones/abiertas.md) — la pregunta 4, sobre quién aprueba
- `src/modules/actividades/README.md`
```

Pocos y precisos: entre 2 y 8 enlaces. Un enlace sin razón es ruido.

### 6.5 Enlaces, rutas y marcas

- **Entre notas:** markdown con ruta relativa al archivo, `[nombre](../carpeta/nota.md)`. Nunca `[[nota]]`.
- **Al código:** texto entre comillas invertidas, relativo a la raíz del repositorio (o del espacio de trabajo, si hay varios): `` `src/routes/paises.js` ``. No son enlaces: así no se rompen si el código está en otro repositorio.
- **Identificadores estables** para citar: `D-NN` (decisiones), `R-NN` (riesgos), el identificador del ticket o historia. Se resuelven en `equivalencias.md` y se encuentran buscándolos.
- **`[sin verificar]`**: va junto a toda afirmación que no confirmaron el código ni el usuario, con su fuente: `[sin verificar] (manual_2024.docx §3)`. Se busca con grep y se cuenta en el cierre.
- **Avisos:** solo los cinco que renderiza GitHub: `> [!NOTE]`, `> [!TIP]`, `> [!IMPORTANT]`, `> [!WARNING]`, `> [!CAUTION]`.
- **Fechas:** `AAAA-MM-DD`.
- Como máximo unas **250 líneas** por nota. Si una crece más, se parte en dos y se actualiza el índice.

### 6.6 Nota de módulo

```markdown
---
resumen: "…"
tipo: modulo
modulo: actividades
codigo: ["src/routes/actividades.js", "src/services/actividades.js", "src/models/Actividad.js"]
tickets: []
origen: "código al commit abc1234 + usuario (2026-10-15)"
actualizado: AAAA-MM-DD
revisado: AAAA-MM-DD
---

# Actividades

## Para qué existe
<!-- 2 a 5 líneas: qué problema del negocio resuelve y quién lo usa. -->

## Reglas de negocio
<!-- Lista numerada. Cada regla dice dónde se cumple:
1. Una actividad pertenece a un solo país — `src/models/Actividad.js` (campo obligatorio `paisId`) y prueba `actividades.test.js › rechaza sin país`.
2. … [sin verificar] (documento_viejo.md §2) -->

## Cómo está construido
<!-- Nota de estado. Entidades, flujo principal en pasos y archivos clave. -->

| Método | Ruta | Qué hace | Quién puede |
|---|---|---|---|

## Lo que falta o no está claro
<!-- Enlaces a pendientes.md y abiertas.md. No se duplica su contenido. -->

## Ver también
```

## 7. Fases

### F0 · Preparación y ficha

1. Lista la raíz del espacio de trabajo y detecta los repositorios (carpetas con `.git`), los lenguajes y los manifiestos.
2. Ubica toda la documentación existente (comando en el anexo I).
3. Anota el punto de partida: rama y commit de cada repositorio (`git log -1 --format="%h %cs %s"`) y si hay cambios sin commit (`git status --short`).
4. Llena la ficha (sección 3) con lo que deduces y pregunta el resto en un solo mensaje.

> [!IMPORTANT]
> **Parada 0.** Muestra la ficha con lo deducido y las preguntas. No sigas hasta tener respuesta a los puntos 2, 3, 6, 13 y 14. Los demás pueden quedar como «se pregunta después» y van a `abiertas.md`.

**Hecha cuando:** la ficha tiene respuesta en los puntos obligatorios y sabes dónde va `<carpeta_docs>`.

### F1 · Inventario de lo que existe (solo lectura)

Lo único que escribes en esta fase es `<carpeta_docs>/Archivo/Migracion/inventario.md` (plantilla en el anexo H).

**F1a · El código.** No lo lees entero: lees lo que concentra información.

| Qué buscar | Para qué |
|---|---|
| Manifiestos y lockfiles | Stack, versiones, scripts (arrancar, probar, revisar), dependencias |
| Punto de entrada (`server.js`, `app.js`, `index.js`, `main.*`) | Cómo arranca, middlewares globales, orden de montaje: fuente de invariantes |
| Rutas, controladores, resolvers | Endpoints por módulo |
| Modelos, esquemas, migraciones | Entidades y lo que hace cumplir la base |
| Servicios, casos de uso | Reglas de negocio |
| Middlewares, guards, políticas | Autenticación, permisos, separación de datos |
| Pruebas | Reglas confirmadas: el nombre de una prueba suele ser una regla |
| Configuración, `.env.example`, CI, Dockerfile | Ejecución, despliegue, integraciones |
| Frontend: rutas o páginas, componentes, estado, cliente de la API | Pantallas por módulo |
| `git log --oneline -40` y autores | Qué se está tocando y quién |

Ignora `node_modules/`, `dist/`, `build/`, `.next/`, `coverage/`, `vendor/`, `.venv/`, `__pycache__/` y los archivos minificados. Los lockfiles solo para versiones. El anexo J tiene pistas por stack.

Sale de aquí: el árbol comentado del código, la lista de módulos (nombre → archivos) y las piezas compartidas.

**F1b · La documentación.** Una fila por documento (o por sección, si es largo):

| Ruta | Fecha | Tema | Veredicto | Evidencia | Destino |
|---|---|---|---|---|---|

- **Fecha:** la del último commit que lo tocó (`git log -1 --format=%cs -- "<archivo>"`) o la de modificación del archivo.
- **Veredicto:** *Vigente* · *Parcial* (una parte sigue siendo cierta) · *Obsoleto* · *Histórico* (informe, acta, foto fechada: se archiva sin verificar) · *Duplicado* · *Con secretos* (no se copia nada).
- **Cómo se juzga:** sacas de 3 a 5 afirmaciones comprobables (un endpoint, una tabla, un campo, un comando, una versión, un flujo) y las buscas en el código. También a los que el usuario marcó vigentes: si uno falla, se lo dices; no decides tú.
- **Evidencia:** qué comprobaste y dónde (`GET /paises` existe en `src/routes/paises.js`; la tabla `eventos` no existe).
- **Destino:** la nota nueva que recibe su contenido, `Guias/` si es un tutorial para personas que sigue sirviendo, o `Archivo/`.
- Documentos largos: por encabezados, con un destino por sección.
- Word o PDF: intenta leerlos; si no puedes, lístalos y pídele al usuario una exportación. Notion, Drive o Confluence: solo si el usuario te da acceso o una exportación. No descargas nada.

**F1c · Contradicciones.** Una fila por choque: qué dice el documento, qué dice el código, dónde, y tu propuesta: *documento viejo* (se corrige al escribir la nota), *falta en el código* (va a pendientes) o *no se sabe* (va a abiertas).

**F1d · Preguntas.** Todo lo que solo el usuario puede contestar.

> [!IMPORTANT]
> **Parada 1.** Muestra un resumen: cuántos documentos y con qué veredictos, los módulos detectados, las contradicciones y las preguntas. El usuario corrige veredictos y módulos antes de seguir.

**Hecha cuando:** todo documento tiene veredicto y destino, y todo módulo tiene sus archivos.

### F2 · Esqueleto propuesto

Propón, sin escribir notas todavía:

1. El árbol final: cada nota con su `resumen` de una línea.
2. Por cada nota, sus fuentes: qué carpetas de código, qué documentos viejos y qué dijo el usuario.
3. La lista de módulos: nombre de la nota ↔ archivos de código.
4. Qué va a `Archivo/Original/` y qué a `Guias/`.
5. Los identificadores que se usarán (`D-NN`, `R-NN`, tickets) y cómo se citan.
6. El borrador de la tabla *Qué leer según la tarea*, armado con las tareas comunes de la ficha (punto 15).
7. Los archivos puente que hacen falta (punto 11) y, si el equipo usa Claude Code, los comandos (anexo G).

> [!IMPORTANT]
> **Parada 2.** Muestra el esqueleto como árbol y tabla. Aplica los cambios que pida el usuario antes de escribir.

**Hecha cuando:** el usuario aprobó el esqueleto.

### F3 · Routers y reglas de la documentación

En este orden:

1. `09_Protocolos/Plantillas/nota.md` y `Plantillas/modulo.md` (anexo D).
2. `03_Reglas/documentacion.md`: las secciones 5 y 6 de este plan adaptadas al proyecto, más *Para encontrar cosas sin abrir archivos* (ver el router, anexo A) y, si alguien usa Obsidian, cómo configurarlo: Ajustes → Archivos y enlaces → desactivar *Usar Wikilinks* y elegir *Ruta relativa al archivo*.
3. `09_Protocolos/actualizar_contexto.md` (anexo E).
4. `AGENTS.md` (anexo A) y `CLAUDE.md` (anexo B), donde diga la tabla *Dónde van los routers*.
5. El router corto de cada repositorio de código, si hay varios (anexo B).
6. `README.md`, el índice (anexo C), con la tabla *Por dónde entrar* y los encabezados de carpeta. Cada nota entra con su línea **cuando se escribe**, no antes.
7. Los comandos de Claude Code (anexo G), si aplica.

Si ya existen `CLAUDE.md`, `AGENTS.md`, `.cursorrules`, `.cursor/rules/`, `.github/copilot-instructions.md` o `GEMINI.md`: léelos, pasa las reglas que sigan valiendo a su nota (`trabajo_con_ia`, `convenciones`, `git`), muéstrale al usuario qué cambia **antes** de reemplazarlos, y guarda el viejo en `Archivo/Original/`. Si una herramienta no lee `AGENTS.md`, su archivo propio queda en una línea que remite a él.

**Hecha cuando:** `AGENTS.md` cabe en unas 100 líneas, no tiene conocimiento del negocio y todas las rutas que cita existen o están en el esqueleto aprobado.

### F4 · Arquitectura (desde el código)

1. `mapa_codigo.md`, primero: es la nota más usada. Árbol con una flecha y un comentario por carpeta, y una tabla por módulo con carpeta, qué hace, endpoints o pantallas y nota.
2. `pruebas_y_ejecucion.md`: comandos sacados de los scripts. Si la ficha (punto 14) te deja ejecutarlos, córrelos y anota resultado, conteo y fecha, también si fallan. Si no, márcalos «sin ejecutar».
3. `stack.md`, `vision_general.md` (con diagrama `mermaid`) y, si aplican, `datos.md`, `integraciones.md`, `despliegue.md` y `entorno_local.md`.

Cada nota: frontmatter, *Ver también* y su línea en el índice.

**Hecha cuando:** toda carpeta de primer nivel del código aparece en `mapa_codigo` y todo módulo tiene su fila.

### F5 · Módulos

Empieza por el módulo más central (el que más referencian los demás). Por cada módulo:

1. Lee su código en este orden: rutas → controladores → servicios → modelos → validaciones → pruebas.
2. Escribe las reglas de negocio, cada una con el archivo y la función o prueba donde se cumple.
3. Cruza con la documentación vieja que el inventario le asignó: lo que el código confirma, entra; lo que no, lleva `[sin verificar]` o va a pendientes o a abiertas.
4. Llena *Cómo está construido* con la tabla de endpoints o pantallas.
5. Pon *Ver también*, su línea en el índice y su casilla en el inventario.

> [!IMPORTANT]
> **Parada 3, de calibración.** Tras el primer módulo, muéstraselo al usuario: largo, nivel de detalle, tono. Ajusta y sigue con el resto sin volver a parar, salvo que aparezca algo que solo el usuario puede decidir.

Los módulos son independientes entre sí: si tu herramienta permite repartir trabajo, se pueden escribir en paralelo después de la Parada 3.

**Hecha cuando:** todo módulo de la lista aprobada tiene nota y toda regla tiene ubicación en el código o la marca `[sin verificar]`.

### F6 · Contexto, reglas, decisiones y estado

| Carpeta | Cómo se escribe |
|---|---|
| `01_Contexto/` | `que_es`, `alcance`, `equipo` y `restricciones` salen del usuario y de los documentos vigentes. El `glosario` cruza el término del negocio con su nombre en el código (por ejemplo «país» → `Country`, `paisId`): ahorra búsquedas cuando el código y la documentación están en idiomas distintos |
| `03_Reglas/` | `invariantes` sale de lo que el código hace en todas partes (middlewares, clases base, utilidades compartidas), con la ruta de cada cosa. `convenciones` sale de la configuración de linters y del estilo que se ve en el código. `trabajo_con_ia` usa el anexo F y lo que diga el usuario. `lista_de_salida` son los comandos reales de prueba y revisión, más «seguir `actualizar_contexto`» |
| `06_Decisiones/` | `abiertas`: las contradicciones sin resolver y las preguntas pendientes, numeradas. `tomadas`: las decisiones confirmadas por el usuario o por el código, con fecha; si no se sabe la fecha exacta, «antes de AAAA-MM-DD» con el commit que la evidencia |
| `08_Estado/` | `estado_actual`: corte (fecha y commits), pruebas, una línea por módulo con lo construido y lo que frena. `pendientes`: por tipo. `bitacora`: su primera fila es esta migración. `trabajo`: solo si hay historias o tickets |

**Hecha cuando:** existen todas las notas obligatorias de la sección 5.

### F7 · README de las carpetas de código (con permiso)

Solo si la ficha (punto 14) lo autoriza. En cada carpeta de módulo del código, un `README.md` de menos de 40 líneas:

```markdown
# <carpeta>

<Una frase: para qué existe esta carpeta.>

## Qué va aquí
## Con qué se conecta
## Documentación
`<ruta a la nota del módulo>`
```

El README dice qué va en la carpeta; las reglas viven en la nota. No se duplican. Si ya hay un README, se corrige, no se reemplaza.

### F8 · Archivar lo viejo (con permiso)

> [!IMPORTANT]
> **Parada 4.** Muestra la lista de lo que se mueve y adónde. Mueve solo con el sí del usuario.

1. Mueve cada documento viejo a `Archivo/Original/` conservando su estructura de carpetas. Dentro de un repositorio, con `git mv` para no perder su historia.
2. No los editas: lo fechado se deja como quedó.
3. Escribe `equivalencias.md` (anexo H): documento o sección vieja → nota nueva.
4. Busca y corrige los enlaces a las rutas viejas en código, READMEs y CI.
5. Si el `README.md` raíz del repositorio está desactualizado, propón una versión corta: qué es el proyecto, cómo se arranca y dónde está la documentación. Se cambia solo con permiso.

### F9 · Verificación

Corre las comprobaciones del anexo I desde `<carpeta_docs>` y corrige lo que salga:

1. Toda nota tiene los cinco campos del frontmatter, *Ver también* y menos de 250 líneas.
2. Toda nota está en el índice.
3. Ningún enlace relativo está roto.
4. No hay secretos en la documentación (revisa a mano cada coincidencia).
5. Cuenta las marcas `[sin verificar]`.
6. **Muestreo:** elige 10 afirmaciones sobre el código repartidas entre notas distintas y vuelve a comprobarlas. Si falla más de una, revisa esa nota entera.
7. **Prueba de recorrido:** por cada tarea común de la ficha (punto 15), sigue el camino `AGENTS.md` → `README.md` → notas → archivo de código y cuenta las lecturas. Si alguna tarea necesita más de 4 lecturas para llegar al archivo correcto, corrige la tabla del router o el índice.

### F10 · Entrega

Escribe en `08_Estado/bitacora.md` la fila de la migración, marca F10 en el inventario y entrega en el chat:

- Notas creadas, por carpeta.
- Qué se archivó y qué quedó en `Guias/`.
- Contradicciones encontradas y cómo quedó cada una.
- Preguntas abiertas para el usuario (las de `abiertas.md`).
- Cuántas marcas `[sin verificar]` quedaron y en qué notas.
- Resultado de la prueba de recorrido.
- Qué falta que haga una persona: revisar `abiertas.md`, confirmar lo `[sin verificar]`, configurar Obsidian si se usa y hacer el commit (si no se autorizó).

Este plan, una vez ejecutado, se guarda en `Archivo/Migracion/`.

---

## Anexos

### A · `AGENTS.md`

````markdown
# <Proyecto> — router para agentes de IA

<Una o dos frases: qué es, para quién, en qué etapa está.>

**Este archivo solo enruta.** Toda la documentación vive en `<carpeta_docs>/` y las rutas de abajo son relativas a esa carpeta.

## Espacio de trabajo

| Pieza | Carpeta | Rama de trabajo |
|---|---|---|
| <Backend: tecnología, puerto> | `<ruta>` | `<rama>` |

## Flujo de toda tarea

1. Lee `README.md`: es el índice, con una línea por nota.
2. Abre **solo** las notas que la tarea necesita (lo normal son 1 a 3) y el `README.md` de la carpeta de código que vas a tocar. No recorras la documentación.
3. Haz la tarea.
4. Si cambiaste código, una decisión o el estado del proyecto, sigue `09_Protocolos/actualizar_contexto.md`.

## Qué leer según la tarea

| Vas a… | Lee |
|---|---|
| Tocar el código de un módulo | `02_Arquitectura/mapa_codigo.md` → `05_Modulos/<módulo>.md` → `03_Reglas/invariantes.md` |
| Crear una entidad, un endpoint o una pantalla | Además `03_Reglas/capas.md` y `03_Reglas/convenciones.md` |
| Correr el proyecto o las pruebas | `02_Arquitectura/pruebas_y_ejecucion.md` |
| Saber cómo va el proyecto | `08_Estado/estado_actual.md` |
| Saber qué falta | `08_Estado/pendientes.md` |
| Algo que suene a decisión del equipo | `06_Decisiones/abiertas.md` y `06_Decisiones/tomadas.md` |
| Entender un término | `01_Contexto/glosario.md` |
| Resolver un identificador (`D-NN`, `R-NN`, un ticket o un documento viejo) | `equivalencias.md` |
| <Las tareas comunes de este proyecto, de la ficha> | <…> |

## Cómo trabajar con la documentación

- **Leer:** entra siempre por el índice. Sigue un enlace de *Ver también* solo si su razón sirve a tu tarea: cada enlace es un archivo más.
- **Buscar sin abrir:** `^resumen:` en todas las notas da un mini índice; el nombre de un archivo (`actividades.md`) da quién lo enlaza; `^modulo:` y `^tipo:` filtran por propiedad; `[sin verificar]` da lo que nadie confirmó.
- **Confiar:** si una nota y el código no coinciden, manda el código: avisa y corrige la nota. `revisado:` dice cuándo se contrastó por última vez. Lo marcado `[sin verificar]` no es un hecho. `Archivo/` es historia y puede contradecir lo vigente.
- **Escribir:** una sola fuente por tema; se enlaza, no se copia. Notas de un tema y de unas 250 líneas como máximo, con frontmatter y *Ver también*. Enlaces markdown con ruta relativa, nunca `[[ ]]`. Las rutas al código van como texto. Toda nota nueva entra al índice con una línea. Plantillas en `09_Protocolos/Plantillas/`.
- **Estado y registro:** las notas de estado dicen cómo es hoy y se reescriben; `bitacora` y `tomadas` son de registro: se agrega una fila y no se reescribe.
- **Actualizar:** al terminar una tarea que cambió código, decisiones o estado, sigue `09_Protocolos/actualizar_contexto.md` y di en el chat qué notas tocaste.
- **No inventar:** lo que no confirman el código ni el usuario lleva `[sin verificar]` o va a `06_Decisiones/abiertas.md`.

El detalle está en `03_Reglas/documentacion.md`.

## Reglas que no se saltan

- **Construye solo lo que te piden**, con el alcance exacto. Lo que falte fuera del pedido se avisa y no se hace: `03_Reglas/trabajo_con_ia.md`.
- **No decides por el equipo.** Contradicciones, alcance, roles, permisos y todo lo que sea una decisión se pregunta: `06_Decisiones/abiertas.md`.
- <Si existe: **<La restricción que manda>** manda sobre todo lo demás: `01_Contexto/restricciones.md`.>
- **Git:** <ramas>. Sin commits ni `push` que no te pidan: `03_Reglas/git.md`.
- **Si una nota y el código no coinciden, manda el código.** Avisa y corrige la nota.
- **Nada se instala ni se descarga** sin que <quién> lo confirme. <Archivos que no se tocan sin preguntar.>
- **Sin secretos** en la documentación ni en el chat.

## Lo que no se lee salvo que te lo pidan

- `Archivo/`: la documentación vieja y el inventario de la migración. Es histórico.
- `Guias/`: tutoriales largos para personas, con fecha de corte.
- <Carpetas de secretos.> No se abren ni se copian.

## Comandos

```bash
<arrancar>
<probar>
<revisar: linter, tipos, migraciones pendientes>
```
````

### B · `CLAUDE.md` y router corto de un repositorio de código

`CLAUDE.md`, junto a cada `AGENTS.md`:

```markdown
@AGENTS.md

<Si hay comandos de Claude Code:> Los protocolos de `09_Protocolos/` tienen comando: `/actualizar-contexto`<, …>.
```

En la raíz del espacio de trabajo, si hay varios repositorios: `@<repo_docs>/AGENTS.md`.

`AGENTS.md` corto de un repositorio de código, cuando la documentación está en otro:

````markdown
# <Repositorio> — router para agentes de IA

<Una línea: qué es este repositorio, tecnología y rama de trabajo.>

**La documentación no vive aquí.** Vive en `<ruta relativa al repositorio de documentación>`.

1. Lee su `AGENTS.md` (el router completo) y su `README.md` (el índice).
2. Abre solo las notas que la tarea necesita. Para ubicar código: `02_Arquitectura/mapa_codigo.md`.
3. Lee el `README.md` de la carpeta que vas a tocar.

```bash
<comandos de este repositorio>
```
````

### C · `README.md`, el índice

```markdown
# <Proyecto> — índice de la documentación

**Última revisión completa: AAAA-MM-DD**, contra <repositorio> `<commit>`. Cada nota lleva `actualizado` y `revisado` en su frontmatter.

Las reglas para agentes están en [AGENTS](AGENTS.md); cómo se mantiene esta documentación, en [documentacion](03_Reglas/documentacion.md).

## Por dónde entrar

| Si buscas… | Empieza en |
|---|---|
| Cómo va el proyecto hoy | [estado_actual](08_Estado/estado_actual.md) |
| Dónde está algo en el código | [mapa_codigo](02_Arquitectura/mapa_codigo.md) |
| Las reglas de negocio de un módulo | Su nota, en la tabla *05 Módulos* |
| Qué respetar antes de crear algo | [invariantes](03_Reglas/invariantes.md) |
| Lo que falta | [pendientes](08_Estado/pendientes.md) |
| Algo que no está decidido | [abiertas](06_Decisiones/abiertas.md) |
| Por qué algo es así | [tomadas](06_Decisiones/tomadas.md) |
| Un término | [glosario](01_Contexto/glosario.md) |
| Un documento viejo o un identificador | [equivalencias](equivalencias.md) |

Toda nota termina en *Ver también*. Para ver quién enlaza una nota, busca su nombre de archivo.

## 01 Contexto — qué es el proyecto

| Nota | Qué tiene |
|---|---|
| [que_es_<proyecto>](01_Contexto/que_es_<proyecto>.md) | … |

## 05 Módulos — reglas de negocio de cada uno

| Nota | Código | Estado | Qué tiene |
|---|---|---|---|

<!-- Una sección por carpeta, en el mismo formato. Al final: -->

## Fuera del recorrido de un agente

| Carpeta | Qué hay |
|---|---|
| `Archivo/` | Documentación vieja y el inventario de la migración. No se edita |
| `Guias/` | Tutoriales para personas, con fecha de corte |
```

### D · Plantillas

`09_Protocolos/Plantillas/nota.md`:

```markdown
---
resumen: "Una frase: qué tiene la nota."
tipo: contexto
origen: "de dónde salió el contenido"
actualizado: AAAA-MM-DD
revisado: AAAA-MM-DD
---

# Título

<!-- Un solo tema. Unas 250 líneas como máximo. Al crearla, agregar su línea en README.md. -->

## Ver también

<!-- Un enlace markdown con ruta relativa por cada nota relacionada y, después de la raya, por qué se relaciona.
Si la nota habla de código, la última línea es la ruta al README.md de esa carpeta. -->
```

`09_Protocolos/Plantillas/modulo.md`: la estructura de la sección 6.6.

### E · `09_Protocolos/actualizar_contexto.md`

```markdown
---
resumen: "Qué notas se actualizan al terminar una tarea que cambió código, decisiones o estado, y con qué reglas."
tipo: protocolo
origen: "plan de documentación (AAAA-MM-DD)"
actualizado: AAAA-MM-DD
revisado: AAAA-MM-DD
---

# Protocolo: actualizar el contexto

## Cuándo

Al cerrar una tarea en la que cambió el código, se tomó una decisión o cambió el estado del trabajo. No en cada mensaje, y no si solo se respondió una pregunta.

## Qué se actualiza

Solo lo que cambió. Cada fila es independiente:

| Si… | Actualiza |
|---|---|
| Pasó algo (commit, migración, despliegue, pruebas corridas) | Una fila al final de `08_Estado/bitacora.md`: fecha, dónde, qué pasó y commit |
| Se tomó una decisión | Una fila al final de `06_Decisiones/tomadas.md` (`D-NN`, fecha, decisión, quién, dónde quedó). Si contradice una nota, un aviso al inicio de esa nota |
| Se resolvió o apareció un pendiente | `08_Estado/pendientes.md`: lo nuevo, en su sección y con fecha; lo resuelto se quita (queda en la bitácora) |
| Cambiaron los commits, el número de pruebas o lo que frena | `08_Estado/estado_actual.md`: se reemplaza el valor y la fecha de corte. El conteo de pruebas, también en `pruebas_y_ejecucion.md` |
| Cambió el avance de un ticket o historia | Su fila en `08_Estado/trabajo.md` |
| Hay un módulo, una ruta de la API o una pantalla nueva | `02_Arquitectura/mapa_codigo.md` y el `README.md` de esa carpeta en el código |
| Cambió cómo funciona un módulo | La sección *Cómo está construido* de su nota en `05_Modulos/` y, si cambió una regla, *Reglas de negocio* |
| Cambió algo que toda pieza respeta | `03_Reglas/invariantes.md` |
| Se creó una nota | Su línea en `README.md` y su *Ver también* |
| Se movió o renombró una nota | Sus enlaces en toda la documentación y los de dentro de la nota movida |

En cada nota tocada se actualizan `actualizado:` y `revisado:`. Si una nota se leyó contra el código y sigue siendo cierta, solo `revisado:`.

## Reglas

- Lo que se afirme del código se verifica en el código antes de escribirlo.
- Resumen conciso, nunca un volcado de código.
- Las notas de estado dicen cómo es hoy: lo viejo se reemplaza, no se apila.
- No se edita nada de `Archivo/`.
- Sin commit ni `push` de la documentación salvo que se pida.

## Al terminar

Decir en el chat qué notas se tocaron y qué cambió en cada una, en una línea por nota.

## Ver también

- [documentacion](../03_Reglas/documentacion.md) — las reglas para escribir y las dos clases de nota
- [nota](Plantillas/nota.md) — la plantilla de una nota nueva
- [lista_de_salida](../03_Reglas/lista_de_salida.md) — la comprobación antes de dar algo por terminado
```

### F · Contenido base de `03_Reglas/trabajo_con_ia.md`

Se adapta con lo que diga el usuario; esto es lo mínimo:

- **Construir a pedido.** Se construye exactamente lo pedido: ni un archivo, una prueba o una función de más. Lo que haga falta fuera del pedido (una dependencia, una migración, un error en código vecino) se avisa en una línea y se espera respuesta.
- **Alcance ambiguo:** se toma la lectura más estrecha y se dice cuál fue. Se pregunta antes solo si las dos lecturas llevan a trabajos muy distintos.
- **Al entregar:** qué archivos se tocaron, qué hace cada pieza y qué decisión técnica hay ahí.
- **Construir no autoriza a decidir.** Se pregunta antes de construir: lo que toque `abiertas.md`, el alcance, un rol o permiso nuevo, una entidad compartida por todo el sistema, lo que borre datos, una dependencia nueva, lo que toque las restricciones de `01_Contexto/`.
- **Se avisa al resto del equipo** (no es decisión, pero tienen que enterarse): una migración, un paquete nuevo, un cambio en código compartido o en la configuración, un cambio en el contrato de un endpoint que otro consume.
- **Cómo pedirle a un agente:** módulo, capa, archivo y criterio de terminado. Mientras más concreto el pedido, menos inventa.

### G · Comando de Claude Code

`.claude/commands/actualizar-contexto.md`, en la carpeta donde se abre Claude Code:

```markdown
---
description: Actualiza la documentación tras una tarea que cambió código, decisiones o estado.
---
Lee `<carpeta_docs>/09_Protocolos/actualizar_contexto.md` y síguelo para lo trabajado en esta sesión. Toca solo las notas que cambiaron y dime al final cuáles fueron. $ARGUMENTS
```

Cada protocolo que se agregue después lleva su comando con la misma forma: una línea que remite al protocolo, sin repetir sus pasos.

### H · `Archivo/Migracion/inventario.md` y `equivalencias.md`

`inventario.md`:

```markdown
---
resumen: "Inventario de la migración de la documentación: punto de partida, ficha, código, documentos viejos y su destino."
tipo: estado
origen: "plan_documentacion_inteligente.md, ejecutado desde AAAA-MM-DD"
actualizado: AAAA-MM-DD
revisado: AAAA-MM-DD
---

# Inventario de la migración

## Estado de la ejecución

- [ ] F0 Ficha · - [ ] F1 Inventario · - [ ] F2 Esqueleto · - [ ] F3 Routers · - [ ] F4 Arquitectura
- [ ] F5 Módulos: <lista de módulos, una casilla cada uno>
- [ ] F6 Contexto, reglas, decisiones y estado · - [ ] F7 README de código · - [ ] F8 Archivo · - [ ] F9 Verificación · - [ ] F10 Entrega

## Punto de partida
| Repositorio | Rama | Commit | Cambios sin commit |

## Ficha
<Las respuestas de la sección 3.>

## Código
<Árbol comentado, módulos (nombre → archivos) y piezas compartidas.>

## Documentos
| Ruta | Fecha | Tema | Veredicto | Evidencia | Destino |

## Contradicciones
| # | El documento dice | El código dice | Dónde | Propuesta | Quedó |

## Preguntas
```

`equivalencias.md`:

```markdown
---
resumen: "Dónde quedó cada documento viejo y qué es cada identificador."
tipo: indice
origen: "migración de la documentación (AAAA-MM-DD)"
actualizado: AAAA-MM-DD
revisado: AAAA-MM-DD
---

# Equivalencias

## Documentos anteriores

| Documento o sección | Veredicto | Ahora está en |
|---|---|---|
| `Archivo/Original/manual.docx` §3 | Parcial | [actividades](05_Modulos/actividades.md) |

## Identificadores

| Identificador | Qué es | Dónde vive |
|---|---|---|
| `D-NN` | Decisión tomada | [tomadas](06_Decisiones/tomadas.md) |
| `R-NN` | Riesgo | [riesgos](06_Decisiones/riesgos.md) |

## Ver también
```

### I · Comandos de apoyo (Git Bash, Linux o macOS)

Se corren desde `<carpeta_docs>`. Son de solo lectura. Las comprobaciones de F9 dejan fuera `Archivo/`, `Guias/`, `07_Planes/hechos/` (lo fechado no se edita) y la carpeta de secretos: si tiene otro nombre que `Credenciales`, cámbialo en los comandos.

Ubicar documentación (F0), desde la raíz del espacio de trabajo:

```bash
find . \( -name node_modules -o -name .git -o -name dist -o -name build -o -name .venv -o -name vendor \) -prune -o -type f \( -iname '*.md' -o -iname '*.txt' -o -iname '*.docx' -o -iname '*.pdf' -o -iname '*.rst' -o -iname '*.adoc' \) -print
```

Árbol de carpetas del código (F1a):

```bash
find . -maxdepth 3 \( -name node_modules -o -name .git -o -name dist -o -name build -o -name coverage -o -name .next -o -name vendor -o -name .venv -o -name __pycache__ -o -name '.*cache' \) -prune -o -type d -print | sort
```

Frontmatter, *Ver también* y largo (F9):

```bash
find . -name '*.md' -not -path './.git/*' -not -path './Archivo/*' -not -path './Guias/*' -not -path './07_Planes/hechos/*' -not -path './Credenciales/*' -not -path './09_Protocolos/Plantillas/*' -not -path './AGENTS.md' -not -path './CLAUDE.md' -not -path './README.md' | while IFS= read -r f; do
  for campo in resumen tipo origen actualizado revisado; do
    head -20 "$f" | grep -q "^$campo:" || echo "SIN $campo: $f"
  done
  grep -q '^## Ver también' "$f" || echo "SIN Ver también: $f"
  [ "$(wc -l < "$f")" -le 250 ] || echo "LARGA: $f"
done
```

Notas que faltan en el índice (F9):

```bash
find . -name '*.md' -not -path './.git/*' -not -path './Archivo/*' -not -path './Guias/*' -not -path './07_Planes/hechos/*' -not -path './Credenciales/*' -not -path './AGENTS.md' -not -path './CLAUDE.md' -not -path './README.md' | while IFS= read -r f; do
  grep -qF "(${f#./})" README.md || echo "NO ESTÁ EN EL ÍNDICE: ${f#./}"
done
```

Enlaces rotos (F9):

```bash
grep -rnoE '\]\([^)#]+\.md(#[^)]*)?\)' --include='*.md' --exclude-dir=.git --exclude-dir=Archivo --exclude-dir=Plantillas --exclude-dir=Credenciales . | grep -v '](http' | while IFS= read -r linea; do
  archivo="${linea%%:*}"; destino="${linea#*](}"; destino="${destino%)}"; destino="${destino%%#*}"
  [ -f "$(dirname "$archivo")/$destino" ] || echo "ROTO: $archivo -> $destino"
done
```

Posibles secretos y marcas sin verificar (F9):

```bash
grep -rniE '(password|passwd|contraseña|secret|token|api[_-]?key)[[:space:]]*[:=]' --include='*.md' --exclude-dir=.git --exclude-dir=Archivo --exclude-dir=Credenciales .
grep -rn '\[sin verificar\]' --include='*.md' --exclude-dir=.git --exclude-dir=Archivo . | wc -l
```

### J · Pistas por stack

| Stack | Dónde mirar primero |
|---|---|
| Node.js con Express o Fastify | `package.json` (scripts, dependencias), `server.js`/`app.js`/`index.js`, `routes/`, `controllers/`, `services/`, `middlewares/`, `models/`; esquemas de Mongoose, Sequelize, TypeORM o `prisma/schema.prisma`; `__tests__/` o `*.test.js` con Jest, Vitest o Mocha |
| NestJS | `*.module.ts` (cada uno suele ser un módulo de negocio), `*.controller.ts`, `*.service.ts`, `*.entity.ts`, guards y pipes |
| React, Vue, Next o Nuxt | Rutas o `pages/`/`app/`, `components/`, el estado (`store/`, contextos), el cliente de la API, `.env.example` |
| Django | `settings.py`, `urls.py`, cada app: `models.py`, `views.py`, `serializers.py`, `tests.py`, `migrations/` |
| Rails | `config/routes.rb`, `app/models`, `app/controllers`, `db/schema.rb`, `spec/` o `test/` |
| Spring | `pom.xml` o `build.gradle`, `@RestController`, `@Service`, `@Entity`, `application.yml`, `src/test/` |
| Laravel | `routes/`, `app/Models`, `app/Http/Controllers`, `database/migrations`, `tests/` |
| Cualquier otro | Manifiesto → punto de entrada → rutas → modelos → pruebas |
