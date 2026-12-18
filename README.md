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
