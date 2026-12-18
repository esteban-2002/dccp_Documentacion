---
resumen: "Comprobantes contables (asientos): cómo se crean, asientan, editan, anulan y borran, las reglas de partida doble, periodo, cuentas y consecutivo, y dos problemas abiertos (borrar asentados y la numeración al cambiar de año)."
tipo: modulo
modulo: journal-entries
codigo: ["app/Nuevos_Proyectos/Financiera/apps/api/src/modules/journal-entries/journal-entries.routes.ts", "app/Nuevos_Proyectos/Financiera/packages/shared/src/schemas/index.ts", "app/Nuevos_Proyectos/Financiera/apps/web/src/app/journal-entries/", "app/Nuevos_Proyectos/Financiera/apps/web/src/components/journal-entries/"]
origen: "código de app/ al commit 415e787; Financiera/docs/accounting-rules.md y docs/GESTION_PERMISOS_PLANES_SUPERADMIN.md como pistas"
actualizado: 2026-12-18
revisado: 2026-12-18
verificado: false
---

# Comprobantes

En esta nota, `routes.ts` es `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/journal-entries/journal-entries.routes.ts`, `schemas.ts` es `Financiera/packages/shared/src/schemas/index.ts` y `test` es `Financiera/apps/api/tests/accounting.test.ts`.

## Para qué existe

Un comprobante (o asiento) es el documento que registra una operación contable: qué cuentas suben y bajan, por cuánto y con qué tercero. Todo lo que pasa en la empresa termina aquí: una factura, un pago, una nómina, una depreciación. Lo usan los contadores y auxiliares de cada empresa cliente, y de sus comprobantes asentados salen los libros y los estados financieros.

## Reglas de negocio

1. **Partida doble al asentar:** la suma de débitos es igual a la de créditos y mayor que cero. Si no, error `UNBALANCED_JOURNAL_ENTRY` — `routes.ts:336-344` (crear con `autoPost`) y `:520-526` (asentar un borrador); al editar, solo la igualdad (`:662`). Pruebas `test:403` y `test:441`.
2. **Cada línea tiene débito o crédito, nunca ambos ni ninguno**, y ningún valor negativo — `JournalEntryLineSchema` en `schemas.ts:452`. Prueba `test:474`.
3. **Al menos dos líneas** — `schemas.ts:474` (al crear y editar) y `routes.ts:480` (al asentar).
4. **Solo cuentas auxiliares, activas y de la misma empresa:** una cuenta de agrupación (`isMovement = false`) o inactiva rechaza el movimiento — `routes.ts:306-323`, `:504-515`, `:633-653`. Prueba `test:504`.
5. **Un borrador puede guardarse descuadrado.** Solo los asentados (`POSTED`) cuentan en los reportes: `reports.routes.ts` filtra por `POSTED` en sus 17 consultas de comprobantes.
6. **Periodo:** el mes de la fecha debe tener un periodo creado (no se crea solo) y abierto. Un periodo cerrado bloquea crear, asentar, editar (el periodo de origen y el de destino), anular y borrar — `routes.ts:283-295`, `:476`, `:597-625`, `:773`, `:840`. Prueba `test:800`.
7. **Consecutivo por empresa, tipo y año**, asignado al crear (también a los borradores) dentro de una transacción con incremento atómico — `routes.ts:349-370`, tabla `VoucherSequence`. Borrar un comprobante deja un hueco en la numeración.
8. **Cuentas por cobrar (1305):** toda línea a una cuenta que empiece por `1305` exige fecha de vencimiento, número de factura en *Referencia* y un tercero; en una `VENTA`, además, el valor va al débito y el tercero debe estar marcado como cliente — `validateReceivableData`, `routes.ts:19-66`.
9. **Anular** exige un motivo de al menos 5 caracteres (`schemas.ts:496`), conserva el número y guarda quién y cuándo. No se anula dos veces ni en periodo cerrado. También se puede anular un borrador — `routes.ts:743-810`. Prueba `test:541`.
10. **Los comprobantes que crea tesorería** (su referencia empieza por `PAYMENT:`) no se editan, anulan ni borran desde aquí; se manejan desde los pagos — `routes.ts:68-70`, `:585`, `:761`, `:832`.
11. **Aislamiento:** todo se consulta con la empresa activa; un comprobante de otra empresa responde 404 — `routes.ts:73-74` (`authenticate`, `requireTenant`) y `:238`. Ver [aislamiento](../03_Reglas/aislamiento.md).
12. **Auditoría:** crear, asentar, editar, anular y borrar dejan un registro en `AuditLog` (`logAudit`). Se escribe después de la operación y fuera de su transacción; si falla, solo queda un mensaje en la consola (`apps/api/src/lib/audit.ts:46`).

> [!WARNING]
> **Lo que el código permite y la regla contable no** (A-01). `accounting-rules.md` dice que un comprobante asentado es inmutable y que, si tiene un error, se anula. El código y las pantallas permiten **editar** un asentado (`PUT` solo rechaza los anulados, `routes.ts:593`) y **borrar** un comprobante en cualquier estado, asentado o anulado, si el periodo está abierto (`routes.ts:815-850`). La pantalla muestra el botón de borrar en todos (`web/src/app/journal-entries/page.tsx:295`). Las pruebas solo editan y borran borradores.

## Cómo está construido

**Estados:** `DRAFT` (borrador) → `POSTED` (asentado) → `VOIDED` (anulado). Se puede crear directamente asentado (`autoPost: true`).

**Flujo de crear** (`POST /`, `routes.ts:261-441`): valida con Zod → busca el periodo del mes → valida cuentas y cuentas por cobrar → suma débitos y créditos en `Decimal` → en una transacción toma el siguiente consecutivo y crea el comprobante con sus líneas → registra la auditoría.

**Editar** borra todas las líneas y crea las nuevas en una transacción; conserva el tipo, el número y el estado (`routes.ts:670-710`).

**Pantallas** (`Financiera/apps/web/src/`):

| Pantalla | Qué hace |
|---|---|
| `/accounting` | Entrada de Contabilidad: enlaces a PUC, conceptos, comprobantes y nuevo comprobante |
| `/journal-entries` | Lista con filtros, búsqueda por descripción, referencia o número, y acciones de editar, anular y borrar según el permiso |
| `/journal-entries/[id]` y `/[id]/edit` | Detalle con sus líneas y edición |
| `/journal-entries/new` → `/new_v1` | Formulario de creación (`components/journal-entries/NewJournalEntryForm.tsx`). Según el tipo: `VENTA` y `COMPRA` abren `SalesInvoiceForm` (crea la factura en `/operations/invoices`); `INGRESO` y `EGRESO` registran un pago en `/operations/payments`; los demás usan `VoucherEntryForm` o el cálculo por concepto (`/concepts/calculate-voucher`) |

**Endpoints** (prefijo `/api/v1/journal-entries`):

| Método | Ruta | Qué hace | Permiso |
|---|---|---|---|
| GET | `/` | Lista paginada (máx. 100) con filtros por fecha, tipo, estado y búsqueda | `journal_entries.read` |
| GET | `/bulk-print` | Comprobantes para impresión masiva por rango de fechas o de números (máx. 100, asentados por defecto) | `journal_entries.read` |
| GET | `/:id` | Detalle con líneas, cuentas, terceros y quién creó, asentó o anuló | `journal_entries.read` |
| POST | `/` | Crea en borrador o asentado | `journal_entries.write` |
| POST | `/:id/post` | Asienta un borrador | `journal_entries.write` |
| PUT | `/:id` | Edita (también un asentado; ver A-01) | `journal_entries.edit` |
| POST | `/:id/void` | Anula con motivo | `journal_entries.void` |
| DELETE | `/:id` | Borra con sus líneas, en cualquier estado | `journal_entries.delete` |

**Quién tiene cada permiso** (catálogo de roles en `Financiera/packages/shared/src/constants/index.ts:4-103`): OWNER, ADMIN, CLIENT_ADMIN y GLOBAL_ADMIN, los cinco; ACCOUNTANT y CLIENT_USER, leer y crear; ASSISTANT y VIEWER, solo leer. El plan contratado y los permisos personalizados de cada miembro pueden recortar más (ver [planes_y_suscripciones](planes_y_suscripciones.md)).

## Lo que falta o no está claro

- **A-01:** ¿se puede editar o borrar un comprobante asentado, o solo anular? Ver [abiertas](../06_Decisiones/abiertas.md).
- **P-01, falla al cambiar de año (comprobada el 2026-12-18):** el consecutivo se reinicia en 1 cada año (`VoucherSequence` por empresa, tipo **y año**), pero la base no deja repetir un número por empresa y tipo **sin importar el año** (`@@unique([companyId, type, number])` en `JournalEntry`). Así, el primer comprobante de un tipo en 2027 tomaría el número 1, que ya usó 2026, y la base lo rechazaría con un error 409. Pasa igual en las otras seis partes del código que numeran comprobantes (`masivos.routes.ts:361,414`, `operations.routes.ts:202,245,260,302,311`). Comprobado con la app corriendo en local (2026-12-18): un `NOTA_CONTABLE` de 2026 entra, y uno de 2027 responde 409 en cada intento, porque al fallar la transacción el consecutivo vuelve a quedar en cero; un tipo que no se usó en 2026 sí entra en 2027. Las otras seis partes no se probaron corriendo. Ver [pendientes](../08_Estado/pendientes.md).
- **P-02:** la auditoría no es garantizada (regla 12).
- **P-03:** ninguna prueba cubre editar o borrar un asentado, ni el cambio de año.

## Ver también

- [datos](../02_Arquitectura/datos.md) — `JournalEntry`, `JournalEntryLine`, `VoucherSequence` y lo que la base no hace cumplir
- [restricciones](../01_Contexto/restricciones.md) — las reglas contables que este módulo debe cumplir
- [periodos](periodos.md) — cómo se crean, cierran y reabren los periodos
- [plan_de_cuentas](plan_de_cuentas.md) — qué es una cuenta auxiliar o de agrupación
- [facturacion_y_cartera](facturacion_y_cartera.md) — las facturas y pagos que generan comprobantes
- [conceptos_y_retenciones](conceptos_y_retenciones.md) — el cálculo de un comprobante por concepto
- `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/journal-entries/`
