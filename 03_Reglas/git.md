---
resumen: "Reglas de Git de los dos repositorios: en el de Juan (app/), cuenta esteban-2002, cero rastro de IA, ramas y PR, lo que bloquean los hooks y el laboratorio lab/; en el de documentación, commits directos a main."
tipo: regla
origen: "guía «Contexto de configuración» de Alejandro v2 (2026-12-17) §3-§7; configuración hecha el 2026-12-17 (~/.gitconfig, ~/.git-hooks-juan/); historial de git de app/"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Git

Dos repositorios con reglas muy distintas. Cómo está montada la identidad en este PC (archivos `includeIf`, llave, hooks): [entorno_local](../02_Arquitectura/entorno_local.md).

## `app/`: el repositorio de Juan

`git@github.com:contadordccp-ctrl/dccp_WebApp.git`. Es de Juan; Alejandro y Sergio trabajan ahí como colaboradores.

### Identidad

- **Todo con la cuenta `esteban-2002`** y su correo noreply. La cuenta personal de Alejandro (`ZeroFour-04`) no aparece nunca: ni en commits, ni en llaves, ni en el navegador con que se abren los PR.
- La carpeta decide la cuenta: dentro de `dccp/`, Git pone sola la identidad de `esteban-2002`. Antes de un commit en una carpeta nueva, se comprueba con `git config user.email`.
- Siempre por SSH. Por HTTPS, Windows usaría la cuenta guardada en el administrador de credenciales.
- `gh` está con la sesión personal: no se usa para nada que escriba en este repositorio. Los PR se abren en la web, en un navegador con sesión solo en `esteban-2002`.

### Cero rastro de IA

Es una condición de Juan ([restricciones](../01_Contexto/restricciones.md)):

- Sin `Co-Authored-By`, sin «Generated with», sin nombrar Claude, GPT, Anthropic, OpenAI ni Copilot en commits, ramas o PR.
- Sin ramas `claude/…` ni parecidas.
- Ningún archivo de IA versionado: `CLAUDE.md`, `AGENTS.md`, `CLAUDE.local.md`, `.claude/`, `.cursor/`. Están ignorados solo en local (`app/.git/info/exclude`), no en el `.gitignore` de Juan.
- Nada de esta documentación dentro de `app/`.
- Sin emojis en los commits.

### Ramas y PR

- Una rama por tarea y un pull request para revisarla. Sergio y Alejandro pueden revisarse el uno al otro.
- **Nada directo a `main`**, salvo que Juan lo diga.
- **Nunca `push --force`** en una rama compartida. Antes de subir: `git pull --rebase`.
- Ni commits ni push que nadie haya pedido.
- Hoy el historial no sigue esta regla: casi todo va directo a `main`, y las únicas ramas remotas (`Cambios10092026`, `cambios11092026`, de 2026-09-11) ya están integradas. La regla es la de la guía de Alejandro, para el trabajo de él; cómo trabajan Juan y Sergio no se cambia sin hablarlo (A-07).
- No hay convención de nombres de rama (A-10). Propuesta: `<tipo>/<tema-corto>`, como `fix/numeracion-anual`.

### Lo que bloquean los hooks

`~/.git-hooks-juan/` se aplica solo a `app/` (y a su worktree `lab/`):

| Hook | Bloquea |
|---|---|
| `commit-msg` | Un mensaje con `co-authored-by`, `claude`, `anthropic`, `openai`, `chatgpt`, `gpt-`, `copilot` o `generated with` |
| `pre-push` | Archivos de IA versionados; cualquier rama `lab/*`; commits cuyo correo de autor o de quien hizo el commit no sea el noreply de `esteban-2002`; mensajes con marcas de IA |

- Si el hook bloquea commits legítimos de Sergio (por ejemplo, al subir una rama que incluye los suyos y no están en el remoto), se agrega su noreply como segundo correo permitido en `pre-push`. El correo personal de Alejandro no se agrega nunca.
- Si algún día el repositorio usa husky, sus hooks no corren porque `core.hooksPath` manda. En ese caso se copian los de Alejandro a `app/.git/hooks/`.

### El laboratorio `lab/`

Para experimentar con el código real sin tocar `app/`: un worktree en `dccp/lab/` con una rama `lab/…`, que el `pre-push` no deja subir nunca. Todavía no existe; se crea la primera vez que haga falta:

```bash
git -C app worktree add ../lab -b lab/explorando
```

Se borra con `git -C app worktree remove ../lab` y `git -C app branch -D lab/explorando`.

## `dccp_Documentacion/`: este repositorio

`esteban-2002/dccp_Documentacion`, privado, para Alejandro y Sergio.

- Commits directos a `main`, en español, describiendo qué cambió en la documentación.
- Alejandro autorizó commits y push el 2026-12-17. Sin hooks estrictos: aquí sí viven `AGENTS.md`, `CLAUDE.md` y `.claude/commands/`.
- `.gitignore` deja fuera `.obsidian/` (salvo `app.json`) y `.claude/settings.local.json`; `.gitattributes` fija finales de línea LF.
- Más reglas de escritura: [documentacion](documentacion.md).

## Ver también

- [entorno_local](../02_Arquitectura/entorno_local.md) — cómo están montados la identidad, la llave y los hooks
- [restricciones](../01_Contexto/restricciones.md) — las condiciones de Juan
- [trabajo_con_ia](trabajo_con_ia.md) — qué hace un agente antes de un commit
- [lista_de_salida](lista_de_salida.md) — lo que se comprueba antes de subir
- [convenciones](convenciones.md) — el estilo de los mensajes de commit
- `app/.git/info/exclude`
