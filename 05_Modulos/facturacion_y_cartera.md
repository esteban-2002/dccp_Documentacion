---
resumen: "Facturas de venta y compra, notas y documento soporte, pagos y recaudos, acuerdos de pago, cartera por edades, estado de cuenta, documentos electrónicos para la DIAN (sin transmisión real) y la automatización contable."
tipo: modulo
modulo: operations (facturación y cartera)
codigo: ["app/Nuevos_Proyectos/Financiera/apps/api/src/modules/operations/operations.routes.ts", "app/Nuevos_Proyectos/Financiera/apps/api/src/modules/operations/technology-provider.ts", "app/Nuevos_Proyectos/Financiera/apps/web/src/app/billing/", "app/Nuevos_Proyectos/Financiera/apps/web/src/components/journal-entries/SalesInvoiceForm.tsx"]
origen: "código de app/ al commit 415e787; app/docs/API-PROVEEDOR-TECNOLOGICO.md (vigente)"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Facturación y cartera

En esta nota, `routes.ts` es `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/operations/operations.routes.ts`. Este archivo contiene seis módulos; aquí va la parte de documentos comerciales y pagos.

## Para qué existe

Para registrar lo que la empresa vende y compra y lo que cobra y paga, y que cada documento genere solo su asiento contable. De aquí sale cuánto debe cada cliente y cuánto se le debe a cada proveedor.

## Reglas de negocio

1. **Tipos de documento:** venta (`SALE`), compra (`PURCHASE`), nota crédito, nota débito y documento soporte (`SUPPORT_DOCUMENT`) — `routes.ts:25`.
2. **Cada factura genera su comprobante asentado** de tipo `VENTA` o `COMPRA`, con referencia `INVOICE:<id>`: cuenta por cobrar o por pagar, ingreso o gasto, IVA y retenciones — `createInvoiceJournal`, `routes.ts:165-206`. Si no se eligen cuentas, toma la primera cuenta auxiliar activa del tipo esperado en orden de código; si no hay, pide configurarla (`routes.ts:96-101`).
3. **El periodo de la fecha debe existir y estar abierto** para facturar y para registrar un pago — `routes.ts:171`, `:211`.
4. **Las retenciones no pueden superar el valor del documento** — `routes.ts:395`. El cálculo de totales está en `operations.calculations.ts` (prueba `tests/operations.calculations.test.ts`).
5. **Anular una factura** pide un motivo y anula también sus comprobantes asentados (`INVOICE:<id>`) — `routes.ts:410-421`. Ver la advertencia de abajo.
6. **Pagos y recaudos** (`RECEIPT`, `PAYMENT`, `TRANSFER`): se aplican a facturas o a cuotas de un acuerdo sin superar su saldo, ni el valor del pago, ni mezclar tipos — `routes.ts:456-473`. Cada pago genera su comprobante con referencia `PAYMENT:<id>` (`createPaymentJournal`, `routes.ts:207-248`), que luego no se puede editar, anular ni borrar desde comprobantes ([comprobantes](comprobantes.md), regla 10). Las transferencias exigen cuentas bancarias con cuenta contable asociada.
7. **Acuerdos de pago** con cuotas programadas; al aplicar pagos, cada cuota pasa de pendiente a parcial o pagada.
8. **Cartera por edades y estado de cuenta** se calculan desde las **facturas y pagos**, no desde la contabilidad (`routes.ts:423-441`). [tesoreria](tesoreria.md) calcula lo mismo desde los comprobantes.
9. **Documentos electrónicos DIAN:** se registran listos (`READY`); enviar, consultar y anular pasan por un adaptador que hoy no abre ninguna conexión (`PendingTechnologyProviderAdapter`, `technology-provider.ts:55`). La clave del proveedor se guarda cifrada. Ver [integraciones](../02_Arquitectura/integraciones.md) y D-05.
10. **Automatización sin IA externa:** sugerir cuentas a partir de la descripción, convertir texto de OCR en borrador de factura y responder consultas básicas — `routes.ts:929-978`.
11. **Permisos:** `billing.read` y `billing.write` para documentos; para pagos y acuerdos, revisados dentro del código: `receivables.write`, `payables.write` o `banking.write` según el tipo, y para consultarlos cualquiera de `receivables.read`, `payables.read` o `banking.read` (`routes.ts:84-95`).

> [!WARNING]
> **Anular una factura no revisa** si su periodo contable está cerrado ni si ya tiene pagos aplicados (`routes.ts:410-421`): marca anulados sus comprobantes aunque el mes esté cerrado. Va contra la regla de [periodos](periodos.md). `[sin verificar]` corriendo. Ver [pendientes](../08_Estado/pendientes.md).

## Cómo está construido

**Pantallas:** `/billing` (facturas, pagos, acuerdos y cartera) y `/operations`; la factura de venta y compra se crea desde `/journal-entries/new_v1` con `SalesInvoiceForm.tsx`.

| Método | Ruta (`/api/v1/operations`) | Qué hace | Permiso |
|---|---|---|---|
| GET, POST | `/invoices` | Lista y crea documentos | `billing.read`, `billing.write` |
| GET | `/invoices/:id`, `/open-invoices` | Detalle y documentos con saldo | `billing.read`; lectura de cartera |
| POST | `/invoices/:id/void` | Anula | `billing.write` |
| GET, POST | `/payments` | Lista y registra pagos | lectura de cartera; escritura según tipo |
| GET, POST | `/payment-agreements` | Acuerdos de pago | igual |
| GET | `/receivables/aging`, `/payables/aging` | Cartera por edades | `receivables.read`, `payables.read` |
| GET | `/third-parties/:id/statement` | Estado de cuenta de un tercero | ninguno propio (ver abajo) |
| GET, POST | `/technology-providers` | Proveedor tecnológico | `billing.read`, `billing.write` |
| GET, POST | `/electronic-documents`, `/:id/submit`, `/:id/status`, `/:id/void` | Documentos electrónicos | `billing.*` |
| POST | `/invoices/suggest-accounts`, `/automation/*` | Automatización | `billing.read`, `reports.read` |

## Lo que falta o no está claro

- **P-07:** La advertencia sobre anular facturas.
- **P-08:** `/third-parties/:id/statement` no pide ningún permiso: lo puede ver cualquier miembro de la empresa (`routes.ts:429`).
- **P-14:** Dos carteras por edades con fuentes distintas (regla 8).
- **P-24:** Sin transmisión real a la DIAN todavía.

## Ver también

- [comprobantes](comprobantes.md) — los asientos que genera cada factura y pago
- [tesoreria](tesoreria.md) — la cartera calculada desde la contabilidad
- [bancos](bancos.md) — las cuentas bancarias de los pagos y transferencias
- [integraciones](../02_Arquitectura/integraciones.md) — el proveedor tecnológico de la DIAN
- [terceros](terceros.md) — clientes y proveedores
- `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/operations/`
