# DCCP — índice de la documentación

**Última revisión completa: pendiente.** La migración está en curso (estado en `Archivo/Migracion/inventario.md`) y se contrasta con `contadordccp-ctrl/dccp_WebApp` al commit `415e787`. Cada nota lleva `actualizado`, `revisado` y `verificado` en su frontmatter.

Las reglas para agentes están en [AGENTS](AGENTS.md); cómo se mantiene esta documentación, en [documentacion](03_Reglas/documentacion.md).

## Por dónde entrar

| Si buscas… | Empieza en |
|---|---|
| Cómo va el proyecto hoy | [estado_actual](08_Estado/estado_actual.md) |
| Dónde está algo en el código | [mapa_codigo](02_Arquitectura/mapa_codigo.md) |
| Las reglas de negocio de un módulo | Su nota, en la tabla *05 Módulos* |
| Qué respetar antes de crear algo | [invariantes](03_Reglas/invariantes.md) |
| Las reglas contables que mandan | [restricciones](01_Contexto/restricciones.md) |
| Lo que falta | [pendientes](08_Estado/pendientes.md) |
| Algo que no está decidido | [abiertas](06_Decisiones/abiertas.md) |
| Por qué algo es así | [tomadas](06_Decisiones/tomadas.md) |
| Un término | [glosario](01_Contexto/glosario.md) |
| Un documento viejo de `app/` o un identificador | [equivalencias](equivalencias.md) |
| Correr el proyecto o las pruebas | [pruebas](09_Protocolos/pruebas.md) |

Toda nota termina en *Ver también*. Para ver quién enlaza una nota, busca su nombre de archivo.

## 01 Contexto — qué es el proyecto

| Nota | Qué tiene |
|---|---|

## 02 Arquitectura — cómo está hecho y dónde está cada cosa

| Nota | Qué tiene |
|---|---|
| [mapa_codigo](02_Arquitectura/mapa_codigo.md) | Árbol comentado de `app/`, cada módulo con su carpeta, endpoints y pantallas, y las piezas compartidas |
| [vision_general](02_Arquitectura/vision_general.md) | Las 7 apps, las 3 bases, el login global y cómo se llaman entre sí; la landing |
| [stack](02_Arquitectura/stack.md) | Versiones reales de cada proyecto y por qué se eligieron cuando se sabe |
| [datos](02_Arquitectura/datos.md) | Los 4 esquemas Prisma, el corazón contable y lo que la base hace cumplir y lo que no |
| [integraciones](02_Arquitectura/integraciones.md) | DIAN, correo, push, extensión y licencias, respaldos, GitHub; variables y secretos compartidos |
| [despliegue](02_Arquitectura/despliegue.md) | Servidor OCI, PM2, Cloudflared, el webhook que no compila Financiera y el build manual seguro |
| [pruebas_y_ejecucion](02_Arquitectura/pruebas_y_ejecucion.md) | Comandos por proyecto, qué cubren las pruebas y el resultado de la última corrida |
| [entorno_local](02_Arquitectura/entorno_local.md) | Este PC: versiones, identidad `esteban-2002` por carpeta, hooks, `.env` local y cómo se montan las bases |

## 03 Reglas — lo que se respeta al construir y al trabajar

| Nota | Qué tiene |
|---|---|
| [documentacion](03_Reglas/documentacion.md) | Cómo está organizada y cómo se escribe esta documentación, el campo `verificado`, la carpeta escondida y Obsidian |

## 04 Diseño — sistema visual

| Nota | Qué tiene |
|---|---|

## 05 Módulos — reglas de negocio de cada uno

| Nota | Código | Estado | Qué tiene |
|---|---|---|---|
| [comprobantes](05_Modulos/comprobantes.md) | `modules/journal-entries/` | Construido; A-01 y P-01 abiertos | Crear, asentar, editar, anular y borrar asientos; partida doble, periodo, cuentas, consecutivo |

## 06 Decisiones — abiertas y tomadas

| Nota | Qué tiene |
|---|---|

## 08 Estado — cómo va

| Nota | Qué tiene |
|---|---|

## 09 Protocolos — tareas que se repiten

| Nota | Comando | Qué tiene |
|---|---|---|
| [actualizar_documentacion](09_Protocolos/actualizar_documentacion.md) | `/actualizar-docs` | Qué notas se tocan cuando cambia el código, una decisión o el estado |
| [aprendizaje](09_Protocolos/aprendizaje.md) | `/aprender <tema>` | El modo tutor de Alejandro: único protocolo que abre `Aprendizaje/` |
| [pruebas](09_Protocolos/pruebas.md) | `/probar <qué>` | Preparar el entorno, correr el proyecto o las pruebas y anotar el resultado |
| [nota](09_Protocolos/Plantillas/nota.md) | — | Plantilla de una nota nueva |
| [modulo](09_Protocolos/Plantillas/modulo.md) | — | Plantilla de una nota de módulo |

## Fuera del recorrido de un agente

| Carpeta | Qué hay |
|---|---|
| `Aprendizaje/` | Notas de estudio de Alejandro, con su propio índice. Solo con el protocolo de aprendizaje |
| `Archivo/` | El inventario y el esqueleto de la migración. No se edita |
