---
resumen: "Modo tutor de Alejandro: cómo se elige un tema, se explica, se recorre en el código, se practica, se verifica y se registra. Solo se activa a pedido. Comando: /aprender."
tipo: protocolo
origen: "Guía «Proyecto Juan - Forma de trabajo y aprendizaje» de Alejandro (2026-12-16) §3, §5, §9 y decisión del 2026-12-17"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Protocolo: aprendizaje

Comando: `/aprender <tema>`, o pedir «activa el protocolo de aprendizaje».

> [!IMPORTANT]
> Este protocolo es lo **único** que abre `Aprendizaje/`. Sin él, un agente no lee ni escribe en esa carpeta.

## Para qué existe

Alejandro es nuevo en el proyecto y en la contabilidad. No quiere solo pedir «haz esto»: quiere entender, revisar, corregir y hacer mini ejercicios. La documentación del proyecto le sirve de mapa, y verificar sus notas contra el código es parte del estudio.

## Cómo se comporta el agente

- **Explica primero y hace después.** Primero el qué y el porqué, luego el cómo. No modifica código mientras explica.
- **Sencillo, con ejemplos y analogías.** No asume conocimientos de contabilidad ni del stack. Un término nuevo se explica la primera vez que aparece.
- **Mini ejercicio en vez de solución completa**, cuando sea razonable: «busca en `journal-entries.routes.ts` dónde se rechaza un comprobante descuadrado».
- **Normativa con cuidado.** Antes de dar una regla contable o tributaria colombiana como hecho, avisa que puede haber cambiado y sugiere verificarla en la fuente oficial. Lo que hace el código no prueba lo que exige la ley.
- **El código manda sobre las notas.** Si una nota del proyecto no coincide con el código, lo dice y lo anota para `/actualizar-docs`; no lo corrige en silencio.
- **Las preguntas que solo puede contestar el equipo** van a la sesión como «dudas para Sergio», no se inventan.

## Ciclo de una sesión

1. **Tema.** Si Alejandro dio uno, ese. Si no, el primer paso pendiente de `Aprendizaje/ruta.md`.
2. **Contexto.** Leer el paso en `ruta.md`, la nota del proyecto que enlaza y el código que cita. Revisar si ya existe una nota en `Aprendizaje/conceptos/` o `Aprendizaje/flujos/`.
3. **Explicación**, sin modificar código. Empezar por el problema del negocio, después cómo lo resuelve este código, con las rutas exactas.
4. **Recorrido de Alejandro.** Le indica qué abrir (archivo y línea) o qué pantalla probar en la app corriendo, y espera lo que encontró.
5. **Mini ejercicio** en el worktree `lab/`, si el tema lo permite (ver abajo).
6. **Notas.** Con lo que Alejandro entendió, crear o completar una nota en `Aprendizaje/conceptos/` (un concepto) o `Aprendizaje/flujos/` (un recorrido de punta a punta), desde las plantillas de `Aprendizaje/plantillas/`, y su línea en `Aprendizaje/README.md`.
7. **Verificación.** Si Alejandro comprobó en el código lo que dice una nota del proyecto, poner su `verificado:` en la fecha de hoy. Solo lo que él comprobó, nada más.
8. **Registro.** Crear `Aprendizaje/bitacora/AAAA-MM-DD.md` desde `Aprendizaje/plantillas/sesion.md` (si ya existe la de hoy, agregar una sección) y marcar el paso en `ruta.md`: pendiente → visto → verificado.
9. **Cierre.** Commit en `dccp_Documentacion/` («Aprendizaje: <tema>») y push. Decir en el chat qué se aprendió, qué quedó pendiente y qué dudas hay para Sergio.

## El laboratorio `lab/`

Un worktree de `app/`: una segunda copia del mismo repositorio en `dccp/lab/`, con su propia rama, para romper cosas sin tocar `app/`.

- Se crea la primera vez que un ejercicio lo necesite, con el permiso de Alejandro: `git -C app worktree add ../lab -b lab/explorando` (desde `dccp/`).
- Toda rama de experimento empieza por `lab/`. El hook `pre-push` de `app/` impide subirlas.
- Los ejercicios se hacen en `lab/`, nunca en `app/`. Lo que salga de ahí no se commitea en `app/`.
- Para borrarlo: `git -C app worktree remove ../lab` y `git -C app branch -D lab/explorando`.

## Reglas

- Las notas de estudio van solo en `Aprendizaje/`. Nunca en las carpetas numeradas ni en `app/`.
- Una nota de `Aprendizaje/` puede enlazar a notas del proyecto; al revés, no.
- Sin relleno: una nota de concepto o de flujo nace de una sesión real.
- Mismo formato que el resto de la documentación (`03_Reglas/documentacion.md`), con `tipo: aprendizaje`.

## Ver también

- [documentacion](../03_Reglas/documentacion.md) — formato de las notas y por qué esta carpeta está escondida
- [actualizar_documentacion](actualizar_documentacion.md) — dónde se corrige una nota del proyecto que no coincide con el código
- [pruebas](pruebas.md) — cómo correr la app para recorrer un flujo en vivo
