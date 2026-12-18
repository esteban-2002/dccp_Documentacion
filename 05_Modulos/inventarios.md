---
resumen: "Inventarios: productos, bodegas, entradas y salidas con costo promedio ponderado, traslados entre bodegas y conteos físicos con ajuste, cada uno con su asiento contable."
tipo: modulo
modulo: operations (inventarios)
codigo: ["app/Nuevos_Proyectos/Financiera/apps/api/src/modules/operations/operations.routes.ts", "app/Nuevos_Proyectos/Financiera/apps/api/src/modules/operations/operations.calculations.ts", "app/Nuevos_Proyectos/Financiera/apps/web/src/app/operations/"]
origen: "código de app/ al commit 415e787"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Inventarios

En esta nota, `routes.ts` es `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/operations/operations.routes.ts`.

## Para qué existe

Para saber cuántas unidades hay de cada producto en cada bodega y cuánto valen. El valor del inventario es un activo de la empresa y lo que sale vendido se vuelve costo.

## Reglas de negocio

1. **Productos y bodegas por empresa:** el SKU de un producto y el código de una bodega no se repiten (base de datos).
2. **Tipos de movimiento:** compra, venta, devoluciones de entrada y de salida, ajustes de entrada y de salida, y traslados (`routes.ts:69`).
3. **Costo promedio ponderado:** cada entrada recalcula el costo promedio del producto en la bodega: (existencias × costo actual + cantidad nueva × costo nuevo) ÷ existencias totales — `calculateWeightedAverage`, `operations.calculations.ts`. Prueba `tests/operations.calculations.test.ts`.
4. **No se saca más de lo que hay:** una salida o un traslado con existencias insuficientes se rechaza — `routes.ts:564`, `:599`.
5. **Traslados** entre dos bodegas distintas, en una sola operación: sale de una y entra a la otra conservando el costo promedio — `routes.ts:587-613`.
6. **Conteo físico:** se registra lo contado por producto (sin repetir producto), se calcula la diferencia contra el sistema y se generan los ajustes — `routes.ts:615-652`.
7. **Cada movimiento puede generar su comprobante** con referencia `INVENTORY:<id>`, contra cuentas de activo, pasivo, gasto o ingreso según el tipo (`createInventoryJournal`, `routes.ts:249-266`). El periodo de la fecha debe estar abierto (`routes.ts:256`).
8. **La factura no mueve inventario sola:** un movimiento puede asociarse a una factura (`routes.ts:560`), pero facturar no descuenta existencias.
9. **Permisos:** `inventory.read` e `inventory.write`.

## Cómo está construido

**Pantalla:** pestaña `inventory` de `/operations`.

| Método | Ruta (`/api/v1/operations`) | Qué hace | Permiso |
|---|---|---|---|
| GET, POST | `/products`, `/warehouses` | Productos y bodegas | `inventory.read`, `inventory.write` |
| GET, POST | `/inventory-movements` | Entradas y salidas | igual |
| GET | `/inventory-balances` | Existencias y costo promedio por bodega | `inventory.read` |
| GET, POST | `/inventory-transfers` | Traslados | igual |
| GET, POST | `/inventory-counts` | Conteos físicos | igual |

## Lo que falta o no está claro

- Regla 8: `[sin verificar]` si el costo de ventas se contabiliza en algún lugar cuando se vende un producto.
- **P-30:** Los cálculos usan números de JavaScript redondeados a centavos (`roundMoney`).
- El roadmap viejo mencionaba PEPS (primero en entrar, primero en salir); solo existe el promedio ponderado.

## Ver también

- [facturacion_y_cartera](facturacion_y_cartera.md) — las facturas a las que se asocian los movimientos
- [comprobantes](comprobantes.md) — los asientos de inventario
- [presupuestos](presupuestos.md) — los centros de costo
- [datos](../02_Arquitectura/datos.md) — `Product`, `Warehouse`, `InventoryMovement`, `InventoryBalance`
- `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/operations/`
