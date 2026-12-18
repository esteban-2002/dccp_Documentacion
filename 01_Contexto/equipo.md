---
resumen: "Quién es quién en DCCP (Juan, Sergio y Alejandro), qué hizo cada uno en el código, qué decide cada uno y por dónde se coordinan."
tipo: contexto
origen: "Alejandro (2026-12-17); historial de git de app/ al commit 415e787 (git shortlog)"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Equipo

## Quién es quién

| Persona | Papel | En el código de `app/` |
|---|---|---|
| **Juan** | Cliente y dueño del repositorio `contadordccp-ctrl/dccp_WebApp`. La plataforma es suya | 22 commits con tres nombres (`juan`, `Juan David`, `Juan Carvajal`). Los de `Juan David` (2026-08-28 a 2026-09-16) traen buena parte de la contabilidad: navegación y periodos, exportación de reportes, IVA y cuentas por cobrar, soporte del superadministrador y la base de la nómina |
| **Sergio Martinez** | Socio de Alejandro. Conoce el código mejor que nadie | 109 de los 131 commits, con dos nombres (`sergio` y `Sergio Martinez`): despliegue, Comunicaciones, la extensión, Identity, permisos por plan, chat y calendario, y casi todo lo reciente |
| **Alejandro** | Socio de Sergio. Entró el 2026-12-17 con la cuenta `esteban-2002` | Ninguno todavía. Aprende contabilidad y el stack a la vez, y comprueba las notas de esta documentación (campo `verificado`) |

Si aparecen otros autores en el historial, no se documentan aquí: Alejandro lo decidió así el 2026-12-17.

## Quién decide qué

No está acordado: es la pregunta A-07 de [abiertas](../06_Decisiones/abiertas.md). Mientras tanto:

| Tema | Quién | De dónde sale |
|---|---|---|
| Todo lo de `app/`: ramas, `main`, despliegue, qué se construye | Juan | Es su repositorio. Nada directo a `main` salvo que él lo diga ([git](../03_Reglas/git.md)) |
| Reglas de negocio y dudas sobre el código | Se le preguntan a Sergio. Si él no sabe, a Juan | Casi todas las preguntas de `abiertas` son para Sergio |
| Esta documentación y su repositorio | Alejandro y Sergio | Es su repositorio privado |
| Qué se marca como verificado | Alejandro | [documentacion](../03_Reglas/documentacion.md) |

## Cómo se coordinan

- **Tablero:** no hay todavía. Más adelante habrá un Notion o un Trello compartido entre Alejandro y Sergio; ese día se crea `08_Estado/trabajo.md`.
- **Código:** ramas y pull requests en GitHub; cada uno con su cuenta, así que se pueden revisar entre sí.
- **Herramientas de IA:** Alejandro usa Claude Code. No se sabe si Sergio usa alguna que lea esta documentación.

## Ver también

- [que_es_dccp](que_es_dccp.md) — el producto que construyen
- [restricciones](restricciones.md) — las condiciones de Juan
- [git](../03_Reglas/git.md) — cómo trabaja cada uno en el repositorio de Juan
- [abiertas](../06_Decisiones/abiertas.md) — A-07, quién decide qué
