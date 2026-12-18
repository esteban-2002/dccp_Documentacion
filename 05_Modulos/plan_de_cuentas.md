---
resumen: "Plan Único de Cuentas (PUC) de cada empresa: las 3.141 cuentas que se cargan al crearla, niveles, naturaleza, cuentas auxiliares y de agrupación, y qué se puede editar o borrar."
tipo: modulo
modulo: accounts
codigo: ["app/Nuevos_Proyectos/Financiera/apps/api/src/modules/accounts/accounts.routes.ts", "app/Nuevos_Proyectos/Financiera/apps/api/src/lib/puc-seeder.ts", "app/Nuevos_Proyectos/Financiera/packages/shared/src/data/", "app/Nuevos_Proyectos/Financiera/apps/web/src/app/accounts/"]
origen: "código de app/ al commit 415e787; Financiera/docs/accounting-rules.md §2 como pista"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Plan de cuentas (PUC)

En esta nota, `routes.ts` es `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/accounts/accounts.routes.ts` y `test` es `Financiera/apps/api/tests/accounting.test.ts`.

## Para qué existe

El PUC es el catálogo numerado de cuentas con el que se registra todo: caja, bancos, clientes, ingresos, gastos. Cada empresa tiene el suyo, parte de la plantilla colombiana y lo puede ajustar. Los comprobantes solo pueden usar sus cuentas auxiliares.

## Reglas de negocio

1. **Cada empresa nace con el PUC completo:** 3.141 cuentas de `packages/shared/src/data/puc-colombia.json`, cargadas por `lib/puc-seeder.ts` cuando Identity aprovisiona la empresa (`modules/internal/internal.routes.ts`). `POST /seed-puc` y `/seed-defaults` agregan las que falten sin duplicar (`routes.ts:340-406`).
2. **El código es único por empresa** — `routes.ts:107` y la base (`Account [companyId, code]`). Prueba `test:301`.
3. **El nivel sale del largo del código** si no se indica: 1 dígito clase, 2 grupo, hasta 4 cuenta, hasta 6 subcuenta, más auxiliar (`routes.ts:111-118`). La cuenta padre se busca sola por el prefijo más largo que exista.
4. **La naturaleza sale del tipo** si no se indica: activo, gastos y costos son débito; pasivo, patrimonio e ingresos, crédito (`ACCOUNT_TYPE_NATURE`, `packages/shared/src/constants/index.ts:106`). ⚠ Las clases del PUC son norma colombiana: verificar la vigente.
5. **Solo las cuentas auxiliares (`isMovement`) y activas reciben movimientos;** las demás agrupan. Lo hace cumplir [comprobantes](comprobantes.md), regla 4.
6. **Una cuenta no se borra si tiene subcuentas o movimientos** — `routes.ts:321` y `:328`; la propuesta es desactivarla. La base también lo impide (`Restrict` desde las líneas de comprobante).
7. **Una cuenta no puede ser su propia madre**, y la madre debe ser de la misma empresa — `routes.ts:238`, `:247`.
8. **Cada cuenta puede guardar su configuración tributaria:** tarifa, base mínima en UVT o en pesos y desde cuándo aplica la retención. La usa [conceptos_y_retenciones](conceptos_y_retenciones.md).

## Cómo está construido

**Pantalla:** `/accounts` (`Financiera/apps/web/src/app/accounts/page.tsx`): vista en árbol y en tabla, búsqueda, creación y edición. Se entra también desde `/accounting`.

| Método | Ruta (`/api/v1/accounts`) | Qué hace | Permiso |
|---|---|---|---|
| GET | `/` | Lista con búsqueda por código o nombre y filtros de tipo, nivel, auxiliar y activa; `tree=true` la devuelve en árbol | `accounts.read` |
| POST | `/` | Crea una cuenta | `accounts.write` |
| PATCH | `/:id` | Edita nombre, código, nivel, madre, si es auxiliar y si está activa | `accounts.write` |
| DELETE | `/:id` | Borra si no tiene hijas ni movimientos | `accounts.write` |
| POST | `/seed-puc`, `/seed-defaults` | Completa el PUC con la plantilla | `accounts.write` |

Pruebas: `test:243` (VIEWER lee pero no crea), `test:278`, `test:301`, `test:320`.

## Lo que falta o no está claro

- **P-04:** Editar permite cambiar el código o volver de agrupación una cuenta que ya tiene movimientos: `PATCH` no revisa si los tiene (`routes.ts:194-300`). `[sin verificar]` si es a propósito. Ver [pendientes](../08_Estado/pendientes.md).

## Ver también

- [comprobantes](comprobantes.md) — dónde se exige que la cuenta sea auxiliar y activa
- [conceptos_y_retenciones](conceptos_y_retenciones.md) — usa la configuración tributaria de las cuentas
- [datos](../02_Arquitectura/datos.md) — el modelo `Account` y su jerarquía
- [glosario](../01_Contexto/glosario.md) — clase, grupo, cuenta, subcuenta, auxiliar
- `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/accounts/`
