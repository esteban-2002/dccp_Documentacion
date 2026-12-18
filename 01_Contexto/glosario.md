---
resumen: "Glosario: cada término contable o del negocio (en español) con su nombre en el código (en inglés casi siempre) y la nota que lo explica."
tipo: contexto
origen: "esquemas Prisma, rutas y constantes de app/ al commit 415e787; guía «Forma de trabajo y aprendizaje» de Alejandro §6 (2026-12-16)"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Glosario

La interfaz y los mensajes están en español; los modelos, rutas y enums, casi siempre en inglés. Esta tabla cruza los dos para buscar en el código sin adivinar. Las rutas de API van sin el prefijo `/api/v1`. Un término nuevo se agrega en orden alfabético cuando aparezca.

| Término | En el código | Nota |
|---|---|---|
| Acuerdo de pago | `PaymentAgreement`, cuotas `PaymentSchedule` | [facturacion_y_cartera](../05_Modulos/facturacion_y_cartera.md) |
| Activo fijo | `FixedAsset`, estados `AssetStatus`; pestaña `assets` | [activos_fijos](../05_Modulos/activos_fijos.md) |
| Afiliación (EPS, pensión, ARL, caja, cesantías) | `EmployeeAffiliation`, `PayrollAffiliationType` (`HEALTH`, `PENSION`, `ARL`, `COMPENSATION_FUND`, `SEVERANCE_FUND`) | [nomina](../05_Modulos/nomina.md) |
| Anular | `void`, estado `VOIDED` | [comprobantes](../05_Modulos/comprobantes.md) |
| Asentar, contabilizar | `post`, estado `POSTED`; crear ya asentado: `autoPost` | [comprobantes](../05_Modulos/comprobantes.md) |
| Auditoría (pista de cambios) | `AuditLog` y `logAudit` (`lib/audit.ts`); inicios de sesión en `AuthAuditLog` | [invariantes](../03_Reglas/invariantes.md) |
| Balance de prueba | `/reports/trial-balance` | [reportes](../05_Modulos/reportes.md) |
| Balance general | `/reports/balance-sheet` | [reportes](../05_Modulos/reportes.md) |
| Bodega | `Warehouse` | [inventarios](../05_Modulos/inventarios.md) |
| Borrador | estado `DRAFT` | [comprobantes](../05_Modulos/comprobantes.md) |
| Carga masiva | `masivos` | [carga_masiva](../05_Modulos/carga_masiva.md) |
| Cartera por edades | `/operations/receivables/aging`, `/operations/payables/aging` y `/treasury/portfolio-aging` (dos versiones, P-14) | [tesoreria](../05_Modulos/tesoreria.md) |
| Causación de facturas (XML) | `/api/causacion/*` en Comunicaciones; permiso `tool.causacion-xml` | [herramientas_dian](../05_Modulos/herramientas_dian.md) |
| Centro de costo | `CostCenter` | [presupuestos](../05_Modulos/presupuestos.md) |
| Cierre de mes | `POST /periods/:id/close`, `AccountingPeriod.isClosed` | [periodos](../05_Modulos/periodos.md) |
| Clase del PUC (activo, pasivo…) | `AccountType` (`ASSET`, `LIABILITY`, `EQUITY`, `REVENUE`, `EXPENSE`, `COST_OF_SALES`…) | [plan_de_cuentas](../05_Modulos/plan_de_cuentas.md) |
| Comprobante, asiento | `JournalEntry`, ruta `journal-entries` | [comprobantes](../05_Modulos/comprobantes.md) |
| Concepto contable | `AccountingConcept`, ruta `concepts` | [conceptos_y_retenciones](../05_Modulos/conceptos_y_retenciones.md) |
| Conciliación bancaria | `BankReconciliation` | [bancos](../05_Modulos/bancos.md) |
| Consecutivo | `VoucherSequence`, `JournalEntry.number` | [comprobantes](../05_Modulos/comprobantes.md) |
| Conteo de inventario | `InventoryCount`, `InventoryCountLine` | [inventarios](../05_Modulos/inventarios.md) |
| Cuenta auxiliar (de movimiento) | `Account.isMovement = true`; la de agrupación es `false` | [plan_de_cuentas](../05_Modulos/plan_de_cuentas.md) |
| Cupo de usuarios | `includedUsers` del plan, compras en `SubscriptionSeatPurchase` | [planes_y_suscripciones](../05_Modulos/planes_y_suscripciones.md) |
| Débito, crédito | `debit`, `credit` en `JournalEntryLine` | [comprobantes](../05_Modulos/comprobantes.md) |
| Depreciación | `AssetDepreciation`, tipo de comprobante `DEPRECIACION` | [activos_fijos](../05_Modulos/activos_fijos.md) |
| Documento electrónico (factura DIAN) | `ElectronicDocument`, estados `ElectronicDocumentStatus` | [facturacion_y_cartera](../05_Modulos/facturacion_y_cartera.md) |
| Documento soporte | `InvoiceType.SUPPORT_DOCUMENT` | [facturacion_y_cartera](../05_Modulos/facturacion_y_cartera.md) |
| DV (dígito de verificación) | `dv`, `calculateColombianDV` (`packages/shared/src/utils/dian-dv.ts`) | [terceros](../05_Modulos/terceros.md) |
| Empleado | `Employee`, contrato `EmployeeContract` | [nomina](../05_Modulos/nomina.md) |
| Empresa cliente | `Company` en Financiera; `Organization` en Identity | [empresas_y_usuarios](../05_Modulos/empresas_y_usuarios.md) |
| Empresa activa | encabezado `x-company-id`, `request.tenant` | [aislamiento](../03_Reglas/aislamiento.md) |
| Estado de cuenta | `/treasury/account-statement`; de un tercero, `/operations/third-parties/:id/statement` | [tesoreria](../05_Modulos/tesoreria.md) |
| Estado de resultados | `/reports/income-statement` | [reportes](../05_Modulos/reportes.md) |
| Exógena | `/operations/taxes/exogenous` | [impuestos](../05_Modulos/impuestos.md) |
| Extracto bancario | `BankTransaction`, `/operations/bank-transactions/import` | [bancos](../05_Modulos/bancos.md) |
| Factura de venta, de compra | `Invoice` con `InvoiceType` `SALE` o `PURCHASE` | [facturacion_y_cartera](../05_Modulos/facturacion_y_cartera.md) |
| Herramienta de Comunicaciones | `ToolRun`; permisos `tool.organize-dian`, `tool.organize-zip`, `tool.download-facturas`, `tool.causacion-xml`, `tool.corporate` | [herramientas_dian](../05_Modulos/herramientas_dian.md) |
| Libro auxiliar, libro diario | `/reports/auxiliary-book`, `/reports/journal-book` | [reportes](../05_Modulos/reportes.md) |
| Línea o movimiento de un comprobante | `JournalEntryLine` | [comprobantes](../05_Modulos/comprobantes.md) |
| Liquidación de nómina | `PayrollSettlement` | [nomina](../05_Modulos/nomina.md) |
| Membresía (usuario en una empresa) | `Membership`: rol, permisos personalizados y productos | [empresas_y_usuarios](../05_Modulos/empresas_y_usuarios.md) |
| Naturaleza de la cuenta | `AccountNature` (`DEBIT`, `CREDIT`) | [plan_de_cuentas](../05_Modulos/plan_de_cuentas.md) |
| Nota crédito, nota débito | `InvoiceType` `CREDIT_NOTE`, `DEBIT_NOTE` | [facturacion_y_cartera](../05_Modulos/facturacion_y_cartera.md) |
| Novedad de nómina (horas extra, incapacidad…) | `PayrollNovelty`, `PayrollNoveltyType` | [nomina](../05_Modulos/nomina.md) |
| Outbox (eventos pendientes de nómina) | `OutboxEvent`, `modules/payroll/outbox.ts` | [nomina](../05_Modulos/nomina.md) |
| Pago, recaudo, egreso | `Payment`, `PaymentType` (`RECEIPT`, `PAYMENT`, `TRANSFER`); aplicación a facturas en `PaymentAllocation` | [facturacion_y_cartera](../05_Modulos/facturacion_y_cartera.md) |
| Periodo contable (mes) | `AccountingPeriod` | [periodos](../05_Modulos/periodos.md) |
| Periodo de nómina | `PayrollPeriod` | [nomina](../05_Modulos/nomina.md) |
| Periodo tributario | `TaxPeriod`, `TaxLine` | [impuestos](../05_Modulos/impuestos.md) |
| Permiso | texto `<área>.<acción>`, como `journal_entries.write`; catálogo en `packages/shared/src/constants/index.ts` | [planes_y_suscripciones](../05_Modulos/planes_y_suscripciones.md) |
| Plan | `Plan` (Identity), valores por defecto en `SAAS_PLANS` | [planes_y_suscripciones](../05_Modulos/planes_y_suscripciones.md) |
| Plan de cuentas (PUC) | `Account`, semilla `lib/puc-seeder.ts` | [plan_de_cuentas](../05_Modulos/plan_de_cuentas.md) |
| Presupuesto | `Budget`, `BudgetLine` | [presupuestos](../05_Modulos/presupuestos.md) |
| Producto contratado | `FINANCIERA`, `COMUNICACIONES`; `ProductEntitlement`, `productAccess` | [planes_y_suscripciones](../05_Modulos/planes_y_suscripciones.md) |
| Proveedor tecnológico (facturación electrónica) | `TechnologyProviderConfig`, `modules/operations/technology-provider.ts` | [facturacion_y_cartera](../05_Modulos/facturacion_y_cartera.md) |
| Retención en la fuente, ReteIVA, ReteICA | grupos `RETENCION_FUENTE`, `RETENCION_IVA`, `RETENCION_ICA` de `AccountGroup`; tabla en `packages/shared/src/data/colombian-withholding-table.ts` | [conceptos_y_retenciones](../05_Modulos/conceptos_y_retenciones.md) |
| Rol | `Role` (8 valores: `OWNER`, `GLOBAL_ADMIN`, `CLIENT_ADMIN`, `CLIENT_USER`, `ADMIN`, `ACCOUNTANT`, `ASSISTANT`, `VIEWER`) | [empresas_y_usuarios](../05_Modulos/empresas_y_usuarios.md) |
| Sesión revocada | `sessionVersion` del usuario en Identity | [invariantes](../03_Reglas/invariantes.md) |
| Superadministrador | `isSuperAdmin`, módulo `superadmin` | [planes_y_suscripciones](../05_Modulos/planes_y_suscripciones.md) |
| Suscripción | `Subscription` | [planes_y_suscripciones](../05_Modulos/planes_y_suscripciones.md) |
| Tercero (cliente, proveedor, empleado) | `ThirdParty`, ruta `third-parties`; tipo de documento `IdentificationType` (`NIT`, `CC`, `CE`, `PP`, `TI`, `OTHER`) | [terceros](../05_Modulos/terceros.md) |
| Tipo de comprobante | `JournalEntryType` (44: `INGRESO`, `EGRESO`, `NOTA_CONTABLE`, `COMPRA`, `VENTA`, `NOMINA`…) | [comprobantes](../05_Modulos/comprobantes.md) |
| UVT | `UVT_2026_VALUE` en la tabla de retenciones (fija, P-06) | [conceptos_y_retenciones](../05_Modulos/conceptos_y_retenciones.md) |
| World Office (carga) | `/api/causacion/generate-carga-wo` | [herramientas_dian](../05_Modulos/herramientas_dian.md) |

## Ver también

- [restricciones](restricciones.md) — las reglas contables detrás de estos términos
- [datos](../02_Arquitectura/datos.md) — los modelos y cómo se relacionan
- [mapa_codigo](../02_Arquitectura/mapa_codigo.md) — en qué carpeta está cada módulo
- [convenciones](../03_Reglas/convenciones.md) — por qué el código está en inglés y la interfaz en español
- `app/Nuevos_Proyectos/Financiera/prisma/financiera/schema.prisma`
