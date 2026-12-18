---
resumen: "Activos fijos: alta con sus cuatro cuentas, vida útil limitada por las tasas fiscales colombianas, depreciación en línea recta, mejoras, deterioro y baja con utilidad o pérdida, cada paso con su asiento."
tipo: modulo
modulo: operations (activos fijos)
codigo: ["app/Nuevos_Proyectos/Financiera/apps/api/src/modules/operations/operations.routes.ts", "app/Nuevos_Proyectos/Financiera/apps/api/src/modules/operations/fixed-assets.ts", "app/Nuevos_Proyectos/Financiera/apps/api/src/modules/operations/operations.calculations.ts"]
origen: "código de app/ al commit 415e787"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Activos fijos

En esta nota, `routes.ts` es `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/operations/operations.routes.ts` y `fixed-assets.ts` está en la misma carpeta.

## Para qué existe

Un computador, un vehículo o un edificio no se gastan el día que se compran: pierden valor durante años. Este módulo registra cada activo, reparte su costo mes a mes (la depreciación) y lleva su valor en libros hasta que se vende o se da de baja.

## Reglas de negocio

1. **Cuatro cuentas por activo**, con su naturaleza comprobada: activo (débito), depreciación acumulada (activo crédito), gasto de depreciación (gasto débito) y contrapartida de la compra (pasivo, o caja o banco) — `routes.ts:121-140`. No se pueden quitar (`:756`).
2. **Vida útil limitada por la norma fiscal:** 16 categorías con su tasa anual máxima y años de vida (edificaciones 2,22 % y 45 años; computadores 20 % y 5 años…) — `COLOMBIAN_DEPRECIATION_CATEGORIES`, `fixed-assets.ts:9-26`; si se pasa, error (`routes.ts:702`, `:761`). ⚠ Tasas del Estatuto Tributario: verificar las vigentes.
3. **Retenciones de la compra** (retefuente, ReteICA) no pueden superar el costo — `routes.ts:150-153`.
4. **La compra se contabiliza una sola vez** (`routes.ts:726-731`). Después de contabilizarla o de depreciar, ya no se cambian costo, vida útil, categoría ni cuentas; solo datos descriptivos (`routes.ts:752`).
5. **Depreciación en línea recta:** (costo − valor residual) ÷ meses de vida, sin pasarse de lo que falta por depreciar — `calculateMonthlyDepreciation`, `operations.calculations.ts`. Se puede previsualizar y luego contabilizar un rango; un mes no se deprecia dos veces (`AssetDepreciation [fixedAssetId, period]`) — `routes.ts:779-812`. Prueba `tests/operations.calculations.test.ts`.
6. **Mejoras** suman al activo; **deterioro** no puede superar el valor en libros (`routes.ts:834`).
7. **Baja o venta:** compara el valor recibido con el valor en libros y registra la utilidad (ingreso) o la pérdida (gasto) — `routes.ts:845-868`.
8. **No se borra** un activo con depreciaciones o movimientos: se da de baja (`routes.ts:772-774`).
9. **Cada paso genera su comprobante** en un periodo abierto (`routes.ts:310`). También se cargan por archivo ([carga_masiva](carga_masiva.md)).
10. **Permisos:** `assets.read` y `assets.write`.

## Cómo está construido

**Pantalla:** pestaña `assets` de `/operations`.

| Método | Ruta (`/api/v1/operations/assets`) | Qué hace | Permiso |
|---|---|---|---|
| GET | `/depreciation-categories` | Las 16 categorías fiscales | `assets.read` |
| GET, POST | `/` | Lista y crea | `assets.read`, `assets.write` |
| POST | `/:id/acquisition` | Contabiliza la compra | `assets.write` |
| PATCH, DELETE | `/:id` | Edita y borra (con las reglas 4 y 8) | `assets.write` |
| POST | `/:id/depreciation-preview` | Simula la depreciación | `assets.read` |
| POST | `/:id/depreciate`, `/:id/improve`, `/:id/impair`, `/:id/dispose` | Deprecia, mejora, deteriora, da de baja | `assets.write` |

## Lo que falta o no está claro

- **P-26:** La depreciación no corre sola cada mes: alguien debe ejecutarla.
- **P-30:** Los cálculos usan números de JavaScript redondeados a centavos.

## Ver también

- [carga_masiva](carga_masiva.md) — carga de activos desde CSV
- [comprobantes](comprobantes.md) — los asientos de compra, depreciación y baja
- [plan_de_cuentas](plan_de_cuentas.md) — las cuatro cuentas que pide cada activo
- [restricciones](../01_Contexto/restricciones.md) — la norma fiscal detrás de las tasas
- `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/operations/`
