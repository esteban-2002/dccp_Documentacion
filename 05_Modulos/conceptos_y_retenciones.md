---
resumen: "Conceptos contables: plantillas que, a partir de una base, calculan el asiento completo con IVA, retención en la fuente, ReteICA y ReteIVA. Incluye la tabla de retenciones 2026 y la UVT fijas en el código."
tipo: modulo
modulo: concepts
codigo: ["app/Nuevos_Proyectos/Financiera/apps/api/src/modules/concepts/concepts.routes.ts", "app/Nuevos_Proyectos/Financiera/packages/shared/src/data/colombian-withholding-table.ts", "app/Nuevos_Proyectos/Financiera/apps/web/src/app/concepts/"]
origen: "código de app/ al commit 415e787"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Conceptos y retenciones

En esta nota, `routes.ts` es `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/concepts/concepts.routes.ts` y `test` es `Financiera/apps/api/tests/accounting.test.ts`.

## Para qué existe

Para no armar a mano el mismo asiento cada vez. Un concepto (por ejemplo, «Honorarios») guarda qué cuentas mueve y con qué tarifas; el usuario escribe la base, por ejemplo $60.000.000, y el sistema propone todas las líneas: el gasto, el IVA, las retenciones y lo que queda por pagar.

## Reglas de negocio

1. **Código único por empresa** — `routes.ts:135`, `:310` y la base (`AccountingConcept [companyId, code]`).
2. **Todas las cuentas del concepto deben ser auxiliares de la empresa** — `routes.ts:152`, `:185-196`, `:329`.
3. **Dos formas de definirlo:** simple (cuenta principal, contrapartida y, si aplica, cuenta de retención) o con reglas personalizadas (al menos dos cuentas) — `routes.ts:180`.
4. **Tipos de regla:** `BASE`, `IVA`, `WITHHOLDING` (retención en la fuente), `RETEICA`, `RETEIVA` (sobre el IVA, no sobre la base), `CUSTOM_PERCENT` y `COUNTERPART`, que cuadra el asiento con la diferencia — `routes.ts:477-530`.
5. **IVA:** si la cuenta dice «19 %» o «5 %» en su nombre, usa eso; si no, la tarifa de la cuenta o del concepto; y si no hay ninguna, **19 %** — `inferIvaRate`, `routes.ts:15-23`. ⚠ Tarifas de IVA: norma colombiana, verificar.
6. **Retención:** aplica siempre (`FROM_ZERO`) o solo si la base alcanza el mínimo en pesos de la cuenta (`FROM_MIN_BASE`) — `routes.ts:622-632`. La tarifa se puede reemplazar en cada cálculo (`customTaxRate`).
7. **Calcular no guarda nada:** `/calculate-voucher` devuelve las líneas, los totales y la diferencia; el comprobante lo crea después la pantalla en [comprobantes](comprobantes.md). Prueba `test:983` (asiento exacto para $60.000.000 con retención del 11 %).
8. **Permisos:** las rutas piden `accounts.read` y `accounts.write`, y calcular pide `journal_entries.read`. Los permisos `concepts.read` y `concepts.write` existen en el catálogo de planes, pero ninguna ruta los usa.

## Tabla de retenciones y UVT

`packages/shared/src/data/colombian-withholding-table.ts` trae 28 conceptos de retención (honorarios, compras, servicios…) con su artículo del Estatuto Tributario, base mínima en UVT y en pesos, tarifa y cuenta sugerida, y fija **`UVT_2026_VALUE = 52374`**. La usan las pantallas de cuentas y conceptos para sugerir valores.

> [!WARNING]
> Tarifas, bases y UVT cambian cada año por norma. Estos valores están escritos en el código para 2026 y nadie los actualiza solos: en 2027 habrá que revisarlos contra la DIAN. Ver [pendientes](../08_Estado/pendientes.md).

## Cómo está construido

**Pantalla:** `/concepts` (`Financiera/apps/web/src/app/concepts/page.tsx`, 1378 líneas), también desde `/accounting`. El formulario de comprobantes la usa para la «causación por concepto».

| Método | Ruta (`/api/v1/concepts`) | Qué hace | Permiso |
|---|---|---|---|
| GET | `/` | Lista los conceptos con sus cuentas | `accounts.read` |
| POST | `/` | Crea un concepto | `accounts.write` |
| GET | `/:id` | Detalle | `accounts.read` |
| PATCH | `/:id` | Edita | `accounts.write` |
| DELETE | `/:id` | Borra | `accounts.write` |
| POST | `/calculate-voucher` | Calcula el asiento para una base | `journal_entries.read` |

Pruebas: `test:903` a `test:1065` y `test:1905` (concepto con cuentas ilimitadas).

## Lo que falta o no está claro

- **P-06:** Valores tributarios de 2026 fijos en el código (arriba).
- **P-15:** Permisos `concepts.*` sin uso (regla 8): ver [planes_y_suscripciones](planes_y_suscripciones.md).

## Ver también

- [comprobantes](comprobantes.md) — dónde se guarda el asiento calculado
- [plan_de_cuentas](plan_de_cuentas.md) — la configuración tributaria de cada cuenta
- [impuestos](impuestos.md) — los periodos y pagos tributarios
- [restricciones](../01_Contexto/restricciones.md) — la normativa que manda sobre estas tarifas
- `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/concepts/`
