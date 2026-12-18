---
resumen: "Preguntas y contradicciones sin cerrar (A-01 a A-10): qué se sabe, qué hay que decidir, qué hacer mientras tanto y a quién preguntar. Un agente no las resuelve."
tipo: decision
origen: "Archivo/Migracion/inventario.md (contradicciones y preguntas de F1, hallazgos de F5); ficha de Alejandro (2026-12-17)"
actualizado: 2026-12-18
revisado: 2026-12-18
verificado: false
---

# Decisiones abiertas

> [!IMPORTANT]
> Un agente **no** resuelve estas preguntas ni construye algo que dependa de una respuesta. Si una tarea toca una, se para y se pregunta. Cuando el equipo responde, la pregunta sale de aquí y entra como fila nueva en [tomadas](tomadas.md) con su `D-NN`; el número `A-NN` no se reutiliza.

Casi todas se le pueden hacer a Sergio, que conoce el código.

## A-01 · ¿Un comprobante asentado se puede editar o borrar, o solo anular?

- **Qué se sabe:** `Financiera/docs/accounting-rules.md` §3 dice que un asentado es inmutable y se anula. El código deja editarlo (`PUT` solo rechaza los anulados) y borrar un comprobante en cualquier estado si el mes está abierto, y la pantalla muestra el botón de borrar en todos.
- **Qué hay que decidir:** si se bloquean la edición y el borrado de asentados (y entonces cómo se corrige un error: anular, o reversar con otro comprobante).
- **Mientras tanto:** no cambiar ese comportamiento.
- **A quién:** Sergio y Juan. Es la regla 2 de [restricciones](../01_Contexto/restricciones.md). **Citada en:** [comprobantes](../05_Modulos/comprobantes.md).

## A-02 · ¿`passwordHash` en `financiera.users` es un resto de antes del login global?

- **Qué se sabe:** según la propuesta de unificación, después del corte ninguna base de dominio guarda contraseñas; la tabla `users` de Financiera conserva `passwordHash` y 7 archivos de la API lo usan. Las rutas de miembros y suscripción de Financiera que lo usan solo las llaman las pruebas (P-16).
- **Qué hay que decidir:** si se retira (con su migración) o tiene un uso que no se ve.
- **A quién:** Sergio. **Citada en:** [datos](../02_Arquitectura/datos.md), [empresas_y_usuarios](../05_Modulos/empresas_y_usuarios.md).

## A-03 · ¿Cómo se despliega Financiera hoy?

- **Qué se sabe:** el webhook instala dependencias y reinicia todo, pero no compila Financiera ni aplica migraciones, y PM2 corre la API desde `dist/`. El README raíz pide `scripts/build-production.sh`.
- **Qué hay que decidir:** si el webhook debe compilar y migrar, o si el paso manual es a propósito.
- **Mientras tanto:** después de un cambio en Financiera, nadie debe suponer que el push lo despliega.
- **A quién:** Sergio. **Citada en:** [despliegue](../02_Arquitectura/despliegue.md).

## A-04 · ¿Cuál de las dos nóminas es la vigente?

- **Qué se sabe:** hay una nómina nueva en `/api/v1/payroll` (27 endpoints, con Outbox, D-02) y otra en `/api/v1/operations` (empleados, periodos, liquidaciones). La nueva no contabiliza ni calcula aportes (P-10).
- **Qué hay que decidir:** cuál se usa, si la otra se retira y cuándo.
- **A quién:** Sergio y Juan. **Citada en:** [nomina](../05_Modulos/nomina.md).

## A-05 · ¿Existe comercialmente un plan Básico?

- **Qué se sabe:** el código tiene tres planes (`01` Emprendedor, `02` Profesional, `03` Empresarial) y una plantilla de permisos «Básico»; el documento comercial habla de un plan Básico.
- **A quién:** Juan. **Citada en:** [planes_y_suscripciones](../05_Modulos/planes_y_suscripciones.md).

## A-06 · ¿Puede Sergio compartir el PDF «FUNCIONES SEGUN PAQUETES»?

- **Qué se sabe:** es la fuente de la matriz de planes y módulos de `docs/GESTION_PERMISOS_PLANES_SUPERADMIN.md`, y no está en el repositorio.
- **Para qué:** comprobar que los permisos de cada plan coinciden con lo que se vende.
- **A quién:** Sergio. **Citada en:** [que_es_dccp](../01_Contexto/que_es_dccp.md), [planes_y_suscripciones](../05_Modulos/planes_y_suscripciones.md).

## A-07 · ¿Quién decide qué entre Juan, Sergio y Alejandro?

- **Qué se sabe:** Juan es el dueño del código; Sergio y Alejandro, socios. Hoy casi todo se sube directo a `main`, aunque la guía de Alejandro pide ramas y PR.
- **Qué hay que decidir:** quién aprueba reglas de negocio, quién revisa y aprueba un PR, y si Juan quiere ramas y PR para todos.
- **A quién:** Alejandro con Sergio, y luego Juan. **Citada en:** [equipo](../01_Contexto/equipo.md), [git](../03_Reglas/git.md).

## A-08 · ¿Cuál es el cuarto protocolo?

- **Qué se sabe:** Alejandro quiere un cuarto protocolo con su comando, además de actualizar la documentación, aprendizaje y pruebas.
- **A quién:** Alejandro lo dirá. **Citada en:** [documentacion](../03_Reglas/documentacion.md).

## A-09 · ¿Quién puede reabrir un periodo cerrado?

- **Qué se sabe:** la ruta deja reabrir solo a los roles `OWNER` y `ADMIN`, pero las empresas nuevas crean a su administrador como `CLIENT_ADMIN`. Comprobado en local el 2026-12-18: el `CLIENT_ADMIN` recibe 403 al reabrir, y solo el superadministrador puede hacerlo.
- **Qué hay que decidir:** si `CLIENT_ADMIN` debe poder reabrir (o un permiso propio, como `periods.reopen`), o si es a propósito que solo DCCP reabra.
- **A quién:** Sergio y Juan. **Citada en:** [periodos](../05_Modulos/periodos.md).

## A-10 · ¿Qué estilo de commits y de nombres de rama se usa en `app/`?

- **Qué se sabe:** el historial mezcla tres estilos de mensaje y casi no usa ramas.
- **Propuesta:** mensajes convencionales en inglés (`fix(financiera): …`) y ramas `<tipo>/<tema-corto>`.
- **A quién:** Alejandro con Sergio. **Citada en:** [convenciones](../03_Reglas/convenciones.md), [git](../03_Reglas/git.md).

## Ver también

- [tomadas](tomadas.md) — adónde pasa cada pregunta cuando se responde
- [pendientes](../08_Estado/pendientes.md) — los errores y la deuda que no son decisiones
- [trabajo_con_ia](../03_Reglas/trabajo_con_ia.md) — qué hace un agente cuando una tarea toca una pregunta abierta
- [restricciones](../01_Contexto/restricciones.md) — las reglas detrás de A-01 y A-09
