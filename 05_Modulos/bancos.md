---
resumen: "Cuentas bancarias, movimientos (manuales o importados del extracto), cruce automático con pagos y comprobantes, y conciliación bancaria contra el saldo del extracto."
tipo: modulo
modulo: operations (bancos)
codigo: ["app/Nuevos_Proyectos/Financiera/apps/api/src/modules/operations/operations.routes.ts", "app/Nuevos_Proyectos/Financiera/apps/web/src/app/operations/"]
origen: "código de app/ al commit 415e787; app/docs/API-PROVEEDOR-TECNOLOGICO.md (automatización) como apoyo"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Bancos y conciliación

En esta nota, `routes.ts` es `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/operations/operations.routes.ts`.

## Para qué existe

Para comprobar que lo que dice el banco coincide con lo que dice la contabilidad. Cada mes el contador compara el extracto con los movimientos registrados y explica las diferencias: eso es la conciliación bancaria.

## Reglas de negocio

1. **Una cuenta bancaria se asocia a una cuenta contable auxiliar** del PUC; sin ella no se pueden contabilizar movimientos ni hacer transferencias — `routes.ts:220-221`, `:269`. El número de cuenta es único por empresa (base de datos).
2. **Movimientos:** depósito, retiro, transferencia, comisión, interés u otro (`routes.ts:36`). Uno manual puede contabilizarse en el momento contra una contrapartida del PUC (`createBankTransactionJournal`, `routes.ts:267-279`).
3. **Importar el extracto** crea los movimientos sin repetir: el identificador externo es único por cuenta (`BankTransaction [bankAccountId, externalId]`).
4. **Cruce automático:** busca para cada movimiento sin conciliar (`UNMATCHED`) un pago o comprobante con el mismo valor, dentro de una ventana de días (5 por defecto, máximo 30) y con la misma referencia si el movimiento la tiene, y lo marca `MATCHED`; cada cruce queda auditado — `routes.ts:516-535`, `:74`.
5. **Conciliación:** para una cuenta y un rango de fechas compara el saldo del extracto con el de los libros y guarda la diferencia; marca los movimientos como `RECONCILED` — `routes.ts:536-551`, `:73`.
6. **Permisos:** `banking.read` y `banking.write`.

## Cómo está construido

**Pantalla:** pestaña `banking` de `/operations` (`Financiera/apps/web/src/app/operations/page.tsx`).

| Método | Ruta (`/api/v1/operations`) | Qué hace | Permiso |
|---|---|---|---|
| GET, POST | `/bank-accounts` | Cuentas bancarias | `banking.read`, `banking.write` |
| GET, POST | `/bank-transactions` | Movimientos | `banking.read`, `banking.write` |
| POST | `/bank-transactions/import` | Importa el extracto | `banking.write` |
| POST | `/bank-transactions/auto-match` | Cruce automático | `banking.write` |
| POST | `/bank-reconciliations` | Conciliación | `banking.write` |

## Lo que falta o no está claro

- **P-23:** No tiene pruebas automáticas.
- La importación recibe las filas ya leídas (`rows`); qué formatos de archivo acepta lo resuelve la pantalla `[sin verificar]` (el roadmap viejo hablaba de MT940, CSV y Excel).

## Ver también

- [facturacion_y_cartera](facturacion_y_cartera.md) — los pagos con los que se cruzan los movimientos
- [tesoreria](tesoreria.md) — saldos y vencimientos
- [plan_de_cuentas](plan_de_cuentas.md) — la cuenta contable de cada banco (grupo 11)
- [comprobantes](comprobantes.md) — los asientos de los movimientos manuales
- `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/operations/`
