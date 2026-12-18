---
resumen: "Qué notas se actualizan al terminar una tarea que cambió código, decisiones o estado, y con qué reglas. Comando: /actualizar-docs."
tipo: protocolo
origen: "plan_documentacion_inteligente.md anexo E, adaptado (2026-12-17)"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Protocolo: actualizar la documentación

Comando: `/actualizar-docs`.

## Cuándo

Al cerrar una tarea en la que cambió el código de `app/`, se tomó una decisión o cambió el estado del trabajo. No en cada mensaje, ni si solo se respondió una pregunta. Los cambios que traen otros (un `git pull` con commits de Sergio o de Juan) también cuentan.

## Qué se actualiza

Solo lo que cambió. Cada fila es independiente:

| Si… | Actualiza |
|---|---|
| Pasó algo (commit, migración, despliegue, pruebas corridas) | Una fila al final de `08_Estado/bitacora.md`: fecha, dónde, qué pasó y commit |
| Se tomó una decisión | Una fila al final de `06_Decisiones/tomadas.md` (`D-NN`, fecha, decisión, quién, dónde quedó). Si contradice una nota, un aviso al inicio de esa nota. Si cerró una abierta, se quita de `abiertas.md` y se cita su `A-NN` en la decisión |
| Apareció o se resolvió un pendiente | `08_Estado/pendientes.md`: lo nuevo con su `P-NN`, en su sección y con fecha; lo resuelto se quita (queda en la bitácora) |
| Cambiaron los commits, el número de pruebas o lo que frena | `08_Estado/estado_actual.md`: se reemplaza el valor y el `corte:`. El conteo de pruebas, también en `02_Arquitectura/pruebas_y_ejecucion.md` |
| Hay un módulo, una ruta de la API o una pantalla nueva | `02_Arquitectura/mapa_codigo.md` |
| Cambió cómo funciona un módulo | *Cómo está construido* de su nota en `05_Modulos/` y, si cambió una regla, *Reglas de negocio* |
| Cambió algo que toda pieza respeta | `03_Reglas/invariantes.md` |
| Cambió una tabla o una migración | `02_Arquitectura/datos.md` |
| Cambió el despliegue, PM2 o las variables de entorno | `02_Arquitectura/despliegue.md` (solo nombres de variables, nunca valores) |
| Se creó una nota | Su línea en `README.md` y su *Ver también* |
| Se movió o renombró una nota | Sus enlaces en toda la documentación y los de dentro de la nota movida |

En cada nota tocada se actualizan `actualizado:` y `revisado:`. Si una nota se leyó contra el código y sigue siendo cierta, solo `revisado:`. Si cambió lo que la nota afirma, `verificado:` vuelve a `false`.

## Reglas

- Lo que se afirme del código se comprueba en el código antes de escribirlo.
- Resumen conciso con la ruta, nunca un volcado de código.
- Las notas de estado dicen cómo es hoy: lo viejo se reemplaza, no se apila.
- No se edita nada de `Archivo/`. No se toca `Aprendizaje/` (eso es del protocolo de aprendizaje).
- No se escribe nada en `app/`.
- Al terminar, commit en `dccp_Documentacion/` con un mensaje en español que diga qué notas cambiaron, y push.

## Al terminar

Decir en el chat qué notas se tocaron y qué cambió en cada una, una línea por nota.

## Ver también

- [documentacion](../03_Reglas/documentacion.md) — las reglas para escribir y las dos clases de nota
- [nota](Plantillas/nota.md) — la plantilla de una nota nueva
- [lista_de_salida](../03_Reglas/lista_de_salida.md) — la comprobación antes de dar algo por terminado
