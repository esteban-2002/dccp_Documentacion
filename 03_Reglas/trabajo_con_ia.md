---
resumen: "Cómo trabaja un agente de IA en DCCP: construir solo lo pedido, qué preguntar en vez de decidir, qué avisar al equipo, cómo entregar, las reglas propias de este proyecto (nada de IA en app/, secretos, datos reales) y cómo pedirle algo a un agente."
tipo: regla
origen: "plan_documentacion_inteligente.md anexo F; guía «Forma de trabajo y aprendizaje» de Alejandro §3 (2026-12-16); decisiones de Alejandro del 2026-12-17"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Trabajo con IA

Alejandro trabaja con Claude Code. Estas reglas valen para cualquier agente que lea esta documentación.

## Construir a pedido

- **Se construye exactamente lo pedido:** ni un archivo, ni una prueba, ni una función de más. Lo que haga falta fuera del pedido (una dependencia, una migración, un error en el código vecino) se avisa en una línea y se espera la respuesta.
- **Alcance ambiguo:** se toma la lectura más estrecha y se dice cuál fue. Se pregunta antes solo si las dos lecturas llevan a trabajos muy distintos.
- **Al entregar:** qué archivos se tocaron, qué hace cada pieza, qué decisión técnica hay ahí y qué se probó (o qué no se pudo probar y por qué). La comprobación está en [lista_de_salida](lista_de_salida.md).

## Construir no autoriza a decidir

Se pregunta **antes** de construir cuando la tarea toca:

- algo de [abiertas](../06_Decisiones/abiertas.md) (por ejemplo, si un comprobante asentado se puede borrar);
- el alcance de la tarea;
- un rol, un permiso o un plan nuevo, o cambiar quién puede qué;
- una entidad que usa todo el sistema (`Company`, `User`, `Account`, `JournalEntry`);
- algo que borre datos;
- una dependencia nueva en `app/`;
- una regla de [restricciones](../01_Contexto/restricciones.md), o una tarifa o norma tributaria.

## Se avisa al equipo

No es una decisión, pero Sergio y Juan tienen que enterarse: una migración, un paquete nuevo, un cambio en código compartido (`packages/shared`, `middlewares/`, `lib/`), en la configuración o el despliegue, o en el contrato de un endpoint que otro consume (la web, Comunicaciones, la extensión).

## Reglas de este proyecto

- **Nada de IA en `app/`:** ni archivos de agentes, ni notas, ni firmas o menciones en commits, ramas y PR ([git](git.md)).
- **Commits y push:** en `app/`, solo si Alejandro lo pide, en una rama y con la cuenta `esteban-2002`. Si una herramienta de permisos bloquea un commit o un push, no se busca otra forma de hacerlo: se le dan a Alejandro los comandos para que los corra él.
- **Secretos:** no se abren `.env`, `.env.*` (salvo `.env.example`), `*.pem`, `*.key`, `.backups/` ni `Nuevos_Proyectos/Comunicaciones/Historico/`. De las variables solo se escriben los nombres. La contraseña del administrador de PostgreSQL la escribe Alejandro en su terminal.
- **Datos reales:** `accounting.test.ts` borra empresas; solo se corre contra una base local desechable ([pruebas](../09_Protocolos/pruebas.md)).
- **Normas que cambian:** antes de dar una regla contable o tributaria como hecho, se avisa que puede haber cambiado y se sugiere verificarla.
- **Explicar primero:** Alejandro quiere entender, no solo recibir código. Cuando pregunta cómo funciona algo, se explica el qué y el porqué antes del cómo, sin cambiar código mientras se explica. El modo tutor completo (ejercicios, notas de estudio) es el [protocolo de aprendizaje](../09_Protocolos/aprendizaje.md), que se activa solo cuando él lo pide.
- **`verificado`** es de Alejandro: un agente nunca lo pone en una fecha ([documentacion](documentacion.md)).
- **Instalar:** lo que piden los manifiestos para correr el proyecto, sí; cualquier otra cosa, se pregunta.

## Al terminar una tarea

Si cambió código, una decisión o el estado del proyecto: `/actualizar-docs` ([actualizar_documentacion](../09_Protocolos/actualizar_documentacion.md)).

## Cómo pedirle algo a un agente

Mientras más concreto el pedido, menos inventa. Un buen pedido dice:

| Qué | Ejemplo |
|---|---|
| Módulo | Comprobantes |
| Capa y archivo | API, `modules/journal-entries/journal-entries.routes.ts` |
| Qué cambia | Que `DELETE /:id` rechace los comprobantes asentados |
| Criterio de terminado | Responde 409 con un código propio, hay una prueba en `accounting.test.ts` y pasan typecheck y lint |
| Lo que no debe tocar | La anulación ni la pantalla |

## Ver también

- [restricciones](../01_Contexto/restricciones.md) — lo que ningún pedido puede saltarse
- [abiertas](../06_Decisiones/abiertas.md) — las preguntas que un agente no resuelve
- [git](git.md) — cómo se sube el trabajo sin rastro de IA
- [lista_de_salida](lista_de_salida.md) — qué se comprueba antes de entregar
- [aprendizaje](../09_Protocolos/aprendizaje.md) — el modo tutor
