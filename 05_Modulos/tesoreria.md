---
resumen: "Tesorería: estado de cuenta por tercero, proyección de vencimientos y cartera por edades, calculados desde los comprobantes asentados de las cuentas 13 (por cobrar) y 22 (por pagar), con exportación a Excel."
tipo: modulo
modulo: treasury
codigo: ["app/Nuevos_Proyectos/Financiera/apps/api/src/modules/treasury/treasury.routes.ts", "app/Nuevos_Proyectos/Financiera/apps/web/src/app/treasury/"]
origen: "código de app/ al commit 415e787"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Tesorería

En esta nota, `routes.ts` es `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/treasury/treasury.routes.ts`.

## Para qué existe

Para saber quién le debe a la empresa, a quién le debe ella y cuándo vence cada cosa. Son consultas para cobrar y pagar a tiempo; los pagos mismos se registran en [facturacion_y_cartera](facturacion_y_cartera.md) y los bancos en [bancos](bancos.md).

## Reglas de negocio

1. **Sale de la contabilidad, no de las facturas:** lee las líneas de comprobantes **asentados** (`routes.ts:408`, `:487`).
2. **Por cobrar y por pagar se distinguen por el código de la cuenta:** empieza por `13` es por cobrar; por `22`, por pagar — `routes.ts:26-28`. ⚠ Grupos del PUC colombiano.
3. **Estado de cuenta:** movimientos agrupados por tercero y cuenta, con saldo débito menos crédito; se ocultan los saldos en cero. Filtros por tercero y rango de cuentas — `routes.ts:400-480`.
4. **Proyección de vencimientos:** usa la fecha de vencimiento de cada comprobante (`dueDate`); solo los que la tienen — `routes.ts:488`.
5. **Cartera por edades** en seis tramos: 0–30, 31–60, 61–90, 91–120, 121–180 y más de 180 días — `routes.ts:288`, `:349`.
6. **Permiso:** todo pide `treasury.read`. Solo consulta: este módulo no escribe nada.

## Cómo está construido

**Pantalla:** `/treasury` (`Financiera/apps/web/src/app/treasury/page.tsx`, 712 líneas).

| Método | Ruta (`/api/v1/treasury`) | Qué hace |
|---|---|---|
| GET | `/account-statement` | Estado de cuenta por tercero |
| GET | `/maturity-projection` | Vencimientos próximos |
| GET | `/portfolio-aging` | Cartera por edades |
| GET | `/<reporte>/export` y `/export/<reporte>` | Excel de cada uno (6 rutas, dos nombres para lo mismo) |

## Lo que falta o no está claro

- **P-14:** Hay otra cartera por edades en `/operations/receivables/aging` y `/payables/aging`, calculada desde las **facturas** y no desde los comprobantes. Dos fuentes para lo mismo pueden no coincidir. `[sin verificar]` cuál usa cada pantalla para qué. Ver [pendientes](../08_Estado/pendientes.md).
- **P-37:** Las dos rutas de exportación por reporte parecen duplicadas.

## Ver también

- [facturacion_y_cartera](facturacion_y_cartera.md) — facturas, pagos y la otra cartera por edades
- [reportes](reportes.md) — los libros y estados financieros
- [comprobantes](comprobantes.md) — la fecha de vencimiento que exigen las cuentas 1305
- [terceros](terceros.md) — a quién se agrupa cada saldo
- `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/treasury/`
