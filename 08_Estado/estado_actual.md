---
resumen: "Cómo va DCCP al corte: commits, pruebas, si la app corre en local, una línea por módulo con lo construido y lo que frena, lo urgente y el estado de esta documentación."
tipo: estado
corte: "2026-12-18 · app 415e787 (2026-12-15) · dccp_Documentacion al terminar la migración"
origen: "código e historial de git de app/ al commit 415e787; corrida del 2026-12-17; notas de 05_Modulos/"
actualizado: 2026-12-18
revisado: 2026-12-17
verificado: false
---

# Estado actual

Nota de estado: se reescribe cuando algo cambia, no se le apilan párrafos.

## Corte

| Repositorio | Rama | Último commit | Notas |
|---|---|---|---|
| `contadordccp-ctrl/dccp_WebApp` (`app/`) | `main` | `415e787` «Refine corporate and accounting interface» (2026-12-15) | 131 commits desde el 2026-06-26; Alejandro todavía no tiene ninguno |
| `esteban-2002/dccp_Documentacion` | `main` | `16b77da` (2026-12-17) | Migración terminada; F0 a F5 subidas, F6 a F10 sin commit todavía |

## Lo urgente

> [!CAUTION]
> **P-01, antes del 2027-01-01.** Al empezar 2027, el primer comprobante de cada tipo tomaría el número 1, que ya usó 2026, y la base lo rechazaría. Como el consecutivo se toma dentro de la misma transacción (`journal-entries.routes.ts:349-370`), al fallar se deshace también, y el siguiente intento vuelve a tomar el 1: ningún comprobante nuevo de un tipo usado en 2026 podría guardarse hasta corregirlo. **Comprobado con la app corriendo en local el 2026-12-18:** 409 en cada intento de 2027. Hay que avisarle a Sergio ya. Detalle: [comprobantes](../05_Modulos/comprobantes.md).

## Pruebas y ejecución

| Qué | Resultado (este PC) |
|---|---|
| Instalar, generar Prisma, `check`, `typecheck` | Todo bien |
| `pnpm lint` | 0 errores, 21 avisos |
| `pnpm build` | Bien con Git Bash; falla con el shell de Windows (P-32) |
| Pruebas sin base (5 archivos) | **51 de 54 pasan.** Las 3 que fallan están desactualizadas (P-19) |
| Bases locales (2026-12-18) | Creadas y con las 50 migraciones aplicadas |
| `accounting.test.ts` (69 casos, con base, 2026-12-18) | **Rota: 2 pasan, 42 fallan, 25 se omiten.** Usa rutas de login que Financiera ya no monta (P-22) |
| La app corriendo (2026-12-18) | Las APIs de Identity y Financiera arrancan; con ellas se comprobaron P-01, A-09 y P-40. La web y Comunicaciones, sin arrancar |

La suite principal de pruebas no sirve hoy para saber si algo se rompió: hasta que se arregle P-22, lo único automático que corre son las 54 pruebas sin base. Detalle: [pruebas_y_ejecucion](../02_Arquitectura/pruebas_y_ejecucion.md).

## Por módulo

| Módulo | Construido | Lo que frena o falta |
|---|---|---|
| [comprobantes](../05_Modulos/comprobantes.md) | Crear, asentar, editar, anular, borrar; partida doble, periodo, consecutivo | A-01 (asentados editables y borrables), P-01 (cambio de año) |
| [plan_de_cuentas](../05_Modulos/plan_de_cuentas.md) | PUC de 3.141 cuentas por empresa | P-04 |
| [terceros](../05_Modulos/terceros.md) | Clientes, proveedores y empleados con DV | P-05 |
| [conceptos_y_retenciones](../05_Modulos/conceptos_y_retenciones.md) | Asiento calculado con IVA y retenciones | P-06 (valores de 2026 fijos) |
| [periodos](../05_Modulos/periodos.md) | Meses, cierre sin borradores, reapertura | A-09; sin cierre anual (P-25) |
| [reportes](../05_Modulos/reportes.md) | Balance de prueba, estados financieros, libros, tablero, exportaciones | Totales con números de JavaScript (P-30) |
| [tesoreria](../05_Modulos/tesoreria.md) | Estado de cuenta, vencimientos, cartera por edades | P-14 (dos carteras) |
| [carga_masiva](../05_Modulos/carga_masiva.md) | Comprobantes y activos desde CSV | P-09 |
| [facturacion_y_cartera](../05_Modulos/facturacion_y_cartera.md) | Facturas, pagos, acuerdos, cartera, documentos electrónicos | P-07, P-08; sin transmisión a la DIAN (P-24) |
| [bancos](../05_Modulos/bancos.md) | Cuentas, extractos, cruce automático, conciliación | Sin pruebas |
| [inventarios](../05_Modulos/inventarios.md) | Productos, bodegas, costo promedio, traslados, conteos | `[sin verificar]` si el costo de ventas se contabiliza |
| [activos_fijos](../05_Modulos/activos_fijos.md) | Alta, depreciación, deterioro, baja | La depreciación no corre sola (P-26) |
| [presupuestos](../05_Modulos/presupuestos.md) | Presupuestos, ejecución, centros de costo | Sin editar ni borrar (P-27) |
| [impuestos](../05_Modulos/impuestos.md) | Periodos tributarios, resumen de IVA, exógena preliminar | Sin presentación electrónica (P-29) |
| [nomina](../05_Modulos/nomina.md) | Dos versiones: la de `operations` y la nueva con Outbox | A-04; la nueva no contabiliza ni calcula aportes (P-10) |
| [empresas_y_usuarios](../05_Modulos/empresas_y_usuarios.md) | Registro, login con 2FA, miembros, roles, invitaciones | A-02, P-16 |
| [planes_y_suscripciones](../05_Modulos/planes_y_suscripciones.md) | Planes, permisos por plan, cupos, superadministrador | A-05, A-06; P-15; sin pasarela de pago `[sin verificar]` |
| [herramientas_dian](../05_Modulos/herramientas_dian.md) | Reporte DIAN, ZIP, causación XML, carga a World Office | P-12, P-21 |
| [descargador_facturas](../05_Modulos/descargador_facturas.md) | Extensión 1.3.1, host nativo, licencias | P-13 |
| [corporate](../05_Modulos/corporate.md) | Chat por espacios, adjuntos, notificaciones push | El calendario guarda en el navegador (P-11) |

Fuera de los módulos: el despliegue de Financiera no está claro (A-03) y la base no hace cumplir ninguna regla contable (P-31).

## Esta documentación

- **Migración terminada el 2026-12-18** (F0 a F10; F7 no aplica). El registro está en `Archivo/Migracion/inventario.md`.
- **Verificada el 2026-12-18:** formato, índice y enlaces sin fallas; muestreo de 10 afirmaciones, 10 correctas; las 6 tareas comunes llegan a su archivo en 4 lecturas o menos.
- **Subido hasta la F5.** F6 a F10 están escritas en el disco de Alejandro, sin commit.
- **Sin comprobar por Alejandro:** todas las notas siguen con `verificado: false`, y quedan 34 marcas `[sin verificar]` en 22 notas.

## Ver también

- [pendientes](pendientes.md) — cada `P-NN` de esta nota, por tipo
- [abiertas](../06_Decisiones/abiertas.md) — cada `A-NN`
- [bitacora](bitacora.md) — los hechos con fecha
- [pruebas_y_ejecucion](../02_Arquitectura/pruebas_y_ejecucion.md) — el detalle de la última corrida
- [que_es_dccp](../01_Contexto/que_es_dccp.md) — qué es la plataforma
