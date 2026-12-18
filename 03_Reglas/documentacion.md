---
resumen: "Cómo está organizada esta documentación y cómo se escribe: carpetas, formato de las notas, enlaces, marcas, identificadores, aprendizaje escondido y Obsidian."
tipo: regla
origen: "plan_documentacion_inteligente.md §5-6, adaptado con Alejandro (2026-12-17)"
actualizado: 2026-12-18
revisado: 2026-12-18
verificado: false
---

# Cómo se organiza y se escribe esta documentación

## Para qué existe

Para que un agente resuelva una tarea leyendo cuatro cosas, no el proyecto entero:

```text
AGENTS.md (router) → README.md (índice) → 1 a 3 notas → la carpeta de app/ que va a tocar
```

Cada nota tiene un `resumen:` de una línea, hay una sola fuente por tema y cada enlace dice por qué se sigue. Así el agente salta directo a lo que necesita.

## Dónde vive

- **Repositorio:** `esteban-2002/dccp_Documentacion`, privado, solo para Alejandro y Sergio. Se clona en `dccp/dccp_Documentacion/`.
- **El código:** `dccp/app/` es el repositorio de Juan. **Esta documentación nunca escribe ahí**: ni notas, ni `README.md` de carpeta, ni archivos de IA. Los documentos que ya existen en `app/` se leen como fuente y no se mueven; `equivalencias.md` dice qué nota recoge cada uno.
- **El espacio de trabajo:** `dccp/` no es un repositorio. Tiene un `CLAUDE.md` local que importa `@dccp_Documentacion/AGENTS.md` y un enlace `dccp/.claude/commands` hacia `dccp_Documentacion/.claude/commands/`. Cómo se monta: `02_Arquitectura/entorno_local.md`.

## Carpetas

Los números son fijos. Una carpeta que no aplica no se crea y el hueco queda.

| Carpeta | Qué va | Notas |
|---|---|---|
| Raíz | `AGENTS.md` (router), `CLAUDE.md`, `README.md` (índice), `equivalencias.md` | El router apunta, no resume |
| `01_Contexto/` | Qué es el proyecto, equipo, restricciones, glosario | |
| `02_Arquitectura/` | Cómo está hecho y dónde está cada cosa | `mapa_codigo` es la entrada para ubicar código |
| `03_Reglas/` | Lo que se respeta al construir y al trabajar | |
| `04_Diseno/` | Sistema visual de la web | |
| `05_Modulos/` | Una nota por módulo de negocio | Ver *Qué es un módulo* |
| `06_Decisiones/` | `abiertas` (A-NN) y `tomadas` (D-NN) | Un agente no resuelve las abiertas |
| `08_Estado/` | `estado_actual`, `pendientes` (P-NN), `bitacora` | |
| `09_Protocolos/` | Tareas que se repiten, cada una con su comando, y `Plantillas/` | Falta un cuarto protocolo que Alejandro dirá (A-08) |
| `Aprendizaje/` | Notas de estudio de Alejandro | **Escondida**, ver abajo |
| `Archivo/` | Historia: el inventario, el esqueleto y el plan de la migración | No se edita |

No existen todavía `07_Planes/`, `Guias/` ni `08_Estado/trabajo.md`. Se crean si aparecen planes largos, tutoriales para personas o un tablero de tareas (Notion o Trello).

### Qué es un módulo

Una capacidad que un usuario nombraría («comprobantes», «nómina»), no una capa técnica. En este código cada módulo de la API suele ser un solo archivo `*.routes.ts`; las seis áreas de `operations.routes.ts` son seis módulos. La infraestructura compartida (autenticación, permisos, tiempo real, auditoría) va a `02_Arquitectura/` o a `03_Reglas/invariantes.md`.

## La carpeta de aprendizaje

- No lleva número, como `Archivo/`, y `AGENTS.md` la pone en *Lo que no se lee salvo que te lo pidan*.
- Se usa solo con el protocolo de aprendizaje: `/aprender <tema>` o «activa el protocolo de aprendizaje» (`09_Protocolos/aprendizaje.md`).
- Tiene su propio índice, `Aprendizaje/README.md`. El índice principal solo dice que existe, y las comprobaciones de índice la dejan fuera.
- Sus notas pueden enlazar a las del proyecto. Las notas del proyecto **no** enlazan a `Aprendizaje/`, para que un agente no llegue ahí siguiendo enlaces.

## Formato de las notas

### Nombres

`snake_case`, sin espacios, tildes ni eñes (`diseno`, no `diseño`). Así los enlaces no llevan `%20` y funcionan igual en la terminal. Dos notas no comparten nombre de archivo, aunque estén en carpetas distintas: por eso el módulo es `inventarios.md` y no `inventario.md`.

### Frontmatter

```yaml
---
resumen: "Una frase: qué tiene la nota."
tipo: contexto | arquitectura | regla | diseno | modulo | decision | plan | estado | protocolo | indice | aprendizaje
origen: "De dónde salió: código (rutas), usuario (fecha), documento viejo (ruta en app/)"
actualizado: AAAA-MM-DD   # cuándo cambió lo que la nota dice
revisado: AAAA-MM-DD      # cuándo un agente la contrastó con el código, haya cambiado o no
verificado: false         # o la fecha en que Alejandro la comprobó en el código
---
```

- Las notas de módulo suman `modulo:` (su nombre en el código) y `codigo:` (sus archivos).
- Las de estado suman `corte:` (fecha y commit contra el que se escribieron).
- **`verificado`** es de Alejandro, no del agente. Un agente nunca lo pone en una fecha. Si un agente cambia lo que una nota afirma, lo devuelve a `false`, porque lo verificado ya no es lo que dice.

### Dos clases de nota

| Clase | Cuáles | Cómo se mantiene |
|---|---|---|
| **De estado** | `estado_actual`, `pendientes`, `mapa_codigo`, `pruebas_y_ejecucion` y la sección *Cómo está construido* de cada módulo | Dice cómo es hoy. Cuando algo cambia, se reescribe la línea; no se apila un párrafo «al día tal» |
| **De registro** | `bitacora`, `tomadas`, `Aprendizaje/bitacora/` y todo `Archivo/` | Una fila o un archivo por hecho, con su fecha. No se reescribe |

### Ver también

Toda nota termina en `## Ver también`: un enlace por nota relacionada y, después de la raya, por qué se relaciona. Entre 2 y 8 enlaces. Si la nota habla de código, la última línea es la carpeta de `app/`.

```markdown
## Ver también

- [datos](../02_Arquitectura/datos.md) — las tablas de este módulo y sus restricciones
- [abiertas](../06_Decisiones/abiertas.md) — A-01, si un comprobante asentado se puede borrar
- `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/journal-entries/`
```

### Enlaces, rutas y marcas

- **Entre notas:** markdown con ruta relativa al archivo, como en el ejemplo de *Ver también*. Nunca `[[nota]]`: un agente lo abre, GitHub lo muestra, VS Code lo sigue y Obsidian lo dibuja en el grafo.
- **Al código:** texto entre comillas invertidas, relativo a `dccp/`: `` `app/Nuevos_Proyectos/Financiera/apps/api/src/app.ts` ``. No son enlaces: así no se rompen. Con línea cuando ayuda: `` `app/…/periods.routes.ts:163` ``.
- **Identificadores:** `D-NN` (decisión tomada), `A-NN` (pregunta abierta), `P-NN` (pendiente). Se resuelven en `equivalencias.md` y se encuentran buscándolos.
- **`[sin verificar]`:** va junto a toda afirmación que no confirmaron ni el código ni el usuario, con su fuente: `[sin verificar] (docs/roadmap.md)`.
- **Reglas contables y tributarias:** cuando una nota afirma una tarifa, un tope o una norma colombiana, dice de dónde sale y que puede haber cambiado. El código dice qué hace la plataforma, no qué exige la ley.
- **Avisos:** solo los cinco que muestra GitHub: `> [!NOTE]`, `> [!TIP]`, `> [!IMPORTANT]`, `> [!WARNING]`, `> [!CAUTION]`.
- **Fechas:** `AAAA-MM-DD`.
- **Largo:** unas 250 líneas como máximo. Si una nota crece más, se parte en dos y se actualiza el índice.
- **Sin código pegado:** un resumen y la ruta. Sin secretos ni valores de `.env`: solo nombres de variables.

## Para encontrar cosas sin abrir archivos

Desde `dccp_Documentacion/`:

```bash
grep -rn "^resumen:" --include=*.md . | grep -v -e Archivo/ -e Aprendizaje/   # mini índice
grep -rln "comprobantes.md" --include=*.md .                                  # quién enlaza una nota
grep -rln "^modulo: journal-entries" --include=*.md .                         # filtrar por propiedad
grep -rn "\[sin verificar\]" --include=*.md . | grep -v Archivo/              # lo que nadie confirmó
grep -rln "^verificado: false" --include=*.md .                               # lo que Alejandro no ha verificado
grep -rn "A-01" --include=*.md .                                              # dónde se cita un identificador
```

## Obsidian

El repositorio se abre como bóveda. Ya trae `.obsidian/app.json` con la configuración de enlaces; si se pierde, se rehace en **Ajustes → Archivos y enlaces**:

- Desactivar **Usar [[Wikilinks]]**.
- **Formato de nuevos enlaces:** *Ruta relativa al archivo*.
- Activar **Actualizar enlaces automáticamente**.

El resto de `.obsidian/` (espacio de trabajo, plugins) no se versiona.

## Git

- Commits directos a `main`, en español, describiendo qué cambió en la documentación.
- Lo hace la cuenta `esteban-2002`, que el espacio de trabajo pone sola (`02_Arquitectura/entorno_local.md`).
- Alejandro autorizó commits y push en este repositorio el 2026-12-17. En `app/`, nada.

## Ver también

- [actualizar_documentacion](../09_Protocolos/actualizar_documentacion.md) — qué notas se tocan cuando algo cambia
- [nota](../09_Protocolos/Plantillas/nota.md) — la plantilla de una nota nueva
- [modulo](../09_Protocolos/Plantillas/modulo.md) — la plantilla de una nota de módulo
- [aprendizaje](../09_Protocolos/aprendizaje.md) — cómo se usa la carpeta escondida
- [git](git.md) — las reglas de Git de `app/`, que son otras
