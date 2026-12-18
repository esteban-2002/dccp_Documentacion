---
resumen: "Presupuestos por año, cuenta, centro de costo y mes, su ejecución contra los comprobantes asentados, y los centros de costo de la empresa."
tipo: modulo
modulo: operations (presupuestos)
codigo: ["app/Nuevos_Proyectos/Financiera/apps/api/src/modules/operations/operations.routes.ts", "app/Nuevos_Proyectos/Financiera/apps/web/src/app/operations/"]
origen: "código de app/ al commit 415e787"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Presupuestos y centros de costo

En esta nota, `routes.ts` es `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/operations/operations.routes.ts`.

## Para qué existe

Para planear cuánto se espera gastar o recibir en cada cuenta y área de la empresa, y comparar después con lo que de verdad pasó. Los centros de costo dividen la empresa en áreas (ventas, producción, administración) para ver dónde se va el dinero.

## Reglas de negocio

1. **Centros de costo** por empresa, con código único (base de datos). Una línea de comprobante puede llevar centro de costo ([datos](../02_Arquitectura/datos.md)).
2. **Un presupuesto por empresa, nombre y año fiscal;** sus líneas son únicas por cuenta, centro de costo y mes (base de datos). Las cuentas deben ser de la empresa (`routes.ts:870`).
3. **Ejecución:** compara cada línea presupuestada con lo registrado en comprobantes **asentados** de esa cuenta y devuelve la variación (presupuesto − real), por línea y en total — `routes.ts:871-878`.
4. **Permisos:** `budgets.read` y `budgets.write`; los centros de costo usan los mismos.

## Cómo está construido

**Pantalla:** pestaña `budgets` de `/operations`.

| Método | Ruta (`/api/v1/operations`) | Qué hace | Permiso |
|---|---|---|---|
| GET, POST | `/cost-centers` | Centros de costo | `budgets.read`, `budgets.write` |
| GET, POST | `/budgets` | Presupuestos con sus líneas | igual |
| GET | `/budgets/:id/execution` | Presupuesto frente a lo real | `budgets.read` |

## Lo que falta o no está claro

- **P-27:** No hay rutas para editar ni borrar un presupuesto o un centro de costo.
- **P-23:** No tiene pruebas automáticas.

## Ver también

- [reportes](reportes.md) — los estados financieros con lo real
- [comprobantes](comprobantes.md) — de dónde sale la ejecución
- [plan_de_cuentas](plan_de_cuentas.md) — las cuentas que se presupuestan
- [planes_y_suscripciones](planes_y_suscripciones.md) — el módulo es del plan Empresarial
- `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/operations/`
