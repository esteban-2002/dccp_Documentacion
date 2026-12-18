---
resumen: "Impuestos: periodos tributarios por tipo, cierre y pagos parciales, resumen mensual de IVA y retenciones desde las facturas, e información exógena preliminar por tercero."
tipo: modulo
modulo: operations (impuestos)
codigo: ["app/Nuevos_Proyectos/Financiera/apps/api/src/modules/operations/operations.routes.ts", "app/Nuevos_Proyectos/Financiera/apps/web/src/app/operations/"]
origen: "código de app/ al commit 415e787"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Impuestos

En esta nota, `routes.ts` es `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/operations/operations.routes.ts`.

## Para qué existe

Para preparar lo que la empresa le declara y le paga a la DIAN: el IVA de cada periodo, las retenciones que practicó y la información exógena anual (el reporte de con quién negoció y por cuánto). Las tarifas en sí se calculan en [conceptos_y_retenciones](conceptos_y_retenciones.md) y en las facturas.

## Reglas de negocio

1. **Periodos tributarios** únicos por empresa, año, mes y tipo de impuesto (base de datos); se crean abiertos (`OPEN`) con sus cuentas, que deben ser de la empresa (`routes.ts:883`).
2. **Cerrar** un periodo tributario lo marca `CLOSED`; no se cierra dos veces (`routes.ts:890-899`).
3. **Pagos parciales o totales:** cada pago suma a lo pagado y recalcula el saldo pendiente (`routes.ts:900-910`).
4. **Resumen del mes** (`/tax-summary`): desde las facturas no anuladas del mes, IVA generado (ventas y notas débito), IVA descontable (compras, documento soporte y notas crédito), IVA por pagar (la diferencia) y retenciones — `routes.ts:911-920`. ⚠ El cálculo real de una declaración de IVA tiene más reglas: verificar con la norma.
5. **Exógena** (`/taxes/exogenous`): agrupa por tercero y cuenta los movimientos asentados del año que tienen tercero. La respuesta misma advierte que es una «salida preliminar para revisión contable; no constituye envío ni declaración oficial ante la DIAN» — `routes.ts:921-928`. No arma los formatos oficiales.
6. **Permisos:** `taxes.read` y `taxes.write`.

## Cómo está construido

**Pantalla:** pestaña `taxes` de `/operations`.

| Método | Ruta (`/api/v1/operations`) | Qué hace | Permiso |
|---|---|---|---|
| GET, POST | `/tax-periods` | Periodos tributarios | `taxes.read`, `taxes.write` |
| POST | `/tax-periods/:id/close`, `/tax-periods/:id/pay` | Cerrar y pagar | `taxes.write` |
| GET | `/tax-summary` | Resumen de IVA y retenciones del mes | `taxes.read` |
| GET | `/taxes/exogenous` | Exógena preliminar del año | `taxes.read` |

## Lo que falta o no está claro

- El resumen sale de las facturas y la exógena de los comprobantes: dos fuentes distintas.
- **P-29:** No hay presentación electrónica de declaraciones ni formatos oficiales de exógena.
- **P-23:** No tiene pruebas automáticas.

## Ver también

- [conceptos_y_retenciones](conceptos_y_retenciones.md) — tarifas de IVA y retención, y la UVT
- [facturacion_y_cartera](facturacion_y_cartera.md) — las facturas de donde sale el IVA
- [restricciones](../01_Contexto/restricciones.md) — la normativa tributaria que manda
- [terceros](terceros.md) — los datos de cada tercero que pide la exógena
- `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/operations/`
