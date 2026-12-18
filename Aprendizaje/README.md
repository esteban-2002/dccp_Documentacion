---
resumen: "Índice del aprendizaje de Alejandro: cómo funciona esta carpeta escondida, qué hay en ella y por dónde seguir."
tipo: indice
origen: "Guía «Forma de trabajo y aprendizaje» de Alejandro (2026-12-16) y decisión del 2026-12-17"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Aprendizaje de Alejandro

> [!IMPORTANT]
> Carpeta escondida. Un agente solo entra aquí con el protocolo de aprendizaje: `/aprender <tema>` o «activa el protocolo de aprendizaje» (`09_Protocolos/aprendizaje.md`).

## Cómo funciona

- **Qué estudiar y en qué orden:** [ruta](ruta.md). Cada paso enlaza la nota del proyecto y el código donde se ve.
- **Cada sesión** deja un archivo en `bitacora/` con lo que entendí, lo que no y las dudas para Sergio.
- **Conceptos y flujos:** las notas nacen en las sesiones, con lo que yo entendí, no antes.
- **Verificar es estudiar:** toda nota del proyecto empieza con `verificado: false`. Cuando compruebo en el código lo que dice, pasa a la fecha. `grep -rln "^verificado: false" --include=*.md ..` da lo que falta.
- **Ejercicios:** en el worktree `dccp/lab/`, nunca en `app/`.
- **Referencias de producto:** Siigo, World Office y Alegra sirven para ver flujos, pantallas y vocabulario contable, no para copiar código.

## Conceptos (`conceptos/`)

Una nota por idea: un término contable, una norma o una pieza del stack. Todavía ninguna.

| Nota | Qué explica | Verificada |
|---|---|---|

## Flujos (`flujos/`)

Un recorrido de punta a punta: desde el botón hasta lo que queda guardado. Todavía ninguno.

| Nota | Recorrido | Verificado |
|---|---|---|

## Bitácora (`bitacora/`)

Un archivo por sesión, `AAAA-MM-DD.md`. Todavía ninguna sesión.

## Plantillas (`plantillas/`)

| Plantilla | Para |
|---|---|
| [sesion](plantillas/sesion.md) | El archivo de cada sesión en `bitacora/` |
| [concepto](plantillas/concepto.md) | Una nota en `conceptos/` |
| [flujo](plantillas/flujo.md) | Una nota en `flujos/` |

## Ver también

- [ruta](ruta.md) — el orden sugerido para estudiar la plataforma
- [aprendizaje](../09_Protocolos/aprendizaje.md) — cómo se comporta el agente en modo tutor
- [README](../README.md) — el índice de la documentación del proyecto
