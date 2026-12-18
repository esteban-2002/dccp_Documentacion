# DCCP — índice de la documentación

**Última revisión completa: 2026-12-18** (verificación de la migración; detalle en `Archivo/Migracion/inventario.md`). Se contrasta con `contadordccp-ctrl/dccp_WebApp` al commit `415e787`. Cada nota lleva `actualizado`, `revisado` y `verificado` en su frontmatter.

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
| [que_es_dccp](01_Contexto/que_es_dccp.md) | Los productos (Financiera, Comunicaciones, Identity), quién los usa, cómo se venden y en qué etapa están |
| [equipo](01_Contexto/equipo.md) | Juan, Sergio y Alejandro: qué hizo cada uno en el código y quién decide qué |
| [restricciones](01_Contexto/restricciones.md) | Las 7 reglas contables con su estado real en el código, la normativa colombiana que toca la plataforma y las condiciones de Juan |
| [glosario](01_Contexto/glosario.md) | Término contable en español → nombre en el código → nota |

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
| [invariantes](03_Reglas/invariantes.md) | La forma de toda ruta: autenticación, empresa, permisos, Zod, errores, transacciones, dinero, auditoría, tiempo real, borrado |
| [aislamiento](03_Reglas/aislamiento.md) | Cómo se separan los datos por empresa y por producto, qué hace el superadministrador y los límites |
| [convenciones](03_Reglas/convenciones.md) | Idioma, nombres, forma de un módulo, TypeScript y linters, commits y lo que no se toca sin preguntar |
| [git](03_Reglas/git.md) | `app/`: cuenta `esteban-2002`, cero rastro de IA, ramas y PR, hooks, `lab/`. Esta documentación: directo a `main` |
| [trabajo_con_ia](03_Reglas/trabajo_con_ia.md) | Construir solo lo pedido, qué preguntar antes de decidir, reglas propias del proyecto, cómo pedirle algo a un agente |
| [lista_de_salida](03_Reglas/lista_de_salida.md) | Lo que se comprueba antes de dar algo por terminado, con los comandos reales |
| [documentacion](03_Reglas/documentacion.md) | Cómo está organizada y cómo se escribe esta documentación, el campo `verificado`, la carpeta escondida y Obsidian |

## 04 Diseño — sistema visual

| Nota | Qué tiene |
|---|---|
| [sistema_visual](04_Diseno/sistema_visual.md) | Colores, tipografía, clases propias, marco de la app (barra lateral, ventanas), componentes, tema claro y oscuro |

## 05 Módulos — reglas de negocio de cada uno

| Nota | Código | Estado | Qué tiene |
|---|---|---|---|
| **Contabilidad** | | | |
| [comprobantes](05_Modulos/comprobantes.md) | `modules/journal-entries/` | Construido; A-01 y P-01 abiertos | Crear, asentar, editar, anular y borrar asientos; partida doble, periodo, cuentas, consecutivo |
| [plan_de_cuentas](05_Modulos/plan_de_cuentas.md) | `modules/accounts/` | Construido | El PUC de 3.141 cuentas, niveles, naturaleza, cuentas auxiliares |
| [terceros](05_Modulos/terceros.md) | `modules/third-parties/` | Construido | Clientes, proveedores y empleados; DV del NIT |
| [conceptos_y_retenciones](05_Modulos/conceptos_y_retenciones.md) | `modules/concepts/` | Construido; valores 2026 fijos | Asiento calculado con IVA y retenciones; tabla de retenciones y UVT |
| [periodos](05_Modulos/periodos.md) | `modules/periods/` | Construido; A-09 abierta | Meses contables, cierre sin borradores, quién reabre |
| [reportes](05_Modulos/reportes.md) | `modules/reports/` | Construido | Balance de prueba, estados financieros, libros, tablero, exportaciones |
| [tesoreria](05_Modulos/tesoreria.md) | `modules/treasury/` | Construido | Estado de cuenta, vencimientos y cartera por edades desde la contabilidad |
| [carga_masiva](05_Modulos/carga_masiva.md) | `modules/masivos/` | Construido | Comprobantes y activos desde CSV, todo o nada |
| **Operaciones** (`modules/operations/`) | | | |
| [facturacion_y_cartera](05_Modulos/facturacion_y_cartera.md) | `operations.routes.ts` | Construido; DIAN sin transmisión | Facturas, pagos, acuerdos, cartera, documentos electrónicos |
| [bancos](05_Modulos/bancos.md) | `operations.routes.ts` | Construido | Cuentas bancarias, extractos, cruce automático, conciliación |
| [inventarios](05_Modulos/inventarios.md) | `operations.routes.ts` | Construido | Productos, bodegas, costo promedio, traslados, conteos |
| [activos_fijos](05_Modulos/activos_fijos.md) | `operations.routes.ts`, `fixed-assets.ts` | Construido | Alta, depreciación con tasas fiscales, deterioro, baja |
| [presupuestos](05_Modulos/presupuestos.md) | `operations.routes.ts` | Construido | Presupuestos, ejecución y centros de costo |
| [impuestos](05_Modulos/impuestos.md) | `operations.routes.ts` | Construido; exógena preliminar | Periodos tributarios, pagos, resumen de IVA, exógena |
| [nomina](05_Modulos/nomina.md) | `modules/payroll/` y `operations` | Dos versiones (A-04); sin asiento en la nueva | Empleados, novedades, liquidación, Outbox |
| **Plataforma** | | | |
| [empresas_y_usuarios](05_Modulos/empresas_y_usuarios.md) | `modules/auth/`, `identity/`, `companies/` | Construido | Registro, login y 2FA, miembros, roles, permisos efectivos |
| [planes_y_suscripciones](05_Modulos/planes_y_suscripciones.md) | `modules/superadmin/`, `packages/shared` | Construido | Planes, permisos por plan, cupos, superadministrador |
| **Comunicaciones** | | | |
| [herramientas_dian](05_Modulos/herramientas_dian.md) | `Comunicaciones/server.js` | Construido | Reporte DIAN, ZIP, causación XML, World Office |
| [descargador_facturas](05_Modulos/descargador_facturas.md) | `DescargadorFacturas/`, `LICENSE_API/` | Construido | Extensión de Chrome, host nativo y licencias |
| [corporate](05_Modulos/corporate.md) | `Comunicaciones/server/corporate-chat.js` | Chat construido; calendario solo local | Chat por espacios, adjuntos, push; calendario |

## 06 Decisiones — abiertas y tomadas

| Nota | Qué tiene |
|---|---|
| [abiertas](06_Decisiones/abiertas.md) | A-01 a A-10: preguntas sin cerrar, qué hacer mientras tanto y a quién preguntar. Un agente no las resuelve |
| [tomadas](06_Decisiones/tomadas.md) | D-01 a D-08: qué se decidió, cuándo, quién y dónde quedó |

## 08 Estado — cómo va

| Nota | Qué tiene |
|---|---|
| [estado_actual](08_Estado/estado_actual.md) | Corte, lo urgente (P-01), pruebas y una línea por módulo con lo que frena |
| [pendientes](08_Estado/pendientes.md) | P-01 a P-40: errores, huecos en las pruebas, lo que falta construir, deuda técnica |
| [bitacora](08_Estado/bitacora.md) | Un hecho por fila: los hitos de `app/` y la migración de esta documentación |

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
| `Archivo/` | El inventario, el esqueleto y el plan de la migración. No se edita |
