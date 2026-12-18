---
resumen: "Las tres bases y sus cuatro esquemas Prisma (68 modelos): qué guarda cada una, las entidades centrales de la contabilidad y lo que la base hace cumplir y lo que no."
tipo: arquitectura
origen: "esquemas Prisma de app/ al commit 415e787 (prisma/schema.prisma, Financiera/prisma/financiera y identity, Comunicaciones/prisma); app/Nuevos_Proyectos/Financiera/docs/database.md como pista"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Datos

`Financiera/` abrevia `app/Nuevos_Proyectos/Financiera/`. Todos los esquemas usan PostgreSQL con Prisma 5.22; las tablas tienen nombre en inglés y en plural (`@@map`, por ejemplo `JournalEntry` → `journal_entries`).

## Las bases

| Base | Esquema Prisma | Modelos | Migraciones | La usa |
|---|---|---|---|---|
| `financiera` | `Financiera/prisma/financiera/schema.prisma` | 49 | 34 | Financiera API |
| `dccp_identity` | `Financiera/prisma/identity/schema.prisma` | 12 | 10 | Identity API |
| `dccp_comunicaciones` (esquema `public`) | `app/Nuevos_Proyectos/Comunicaciones/prisma/schema.prisma` | 6 | 5 | Comunicaciones |
| `dccp_comunicaciones` (esquema `landing`) | `app/prisma/schema.prisma` | 1 | 1 | Landing |

Entre bases no hay llaves foráneas: Financiera y Comunicaciones guardan el UUID del usuario y de la organización de Identity. Financiera tiene además su propia copia de `users`, `companies` y `memberships`, que Identity mantiene sincronizada (ver [vision_general](vision_general.md)).

## `financiera`: los modelos por área

| Área | Modelos | Módulo |
|---|---|---|
| Empresa y acceso | `User`, `Company`, `Membership`, `CompanyBranch`, `CostCenter`, `AuditLog` | [empresas_y_usuarios](../05_Modulos/empresas_y_usuarios.md) |
| Contabilidad | `Account`, `AccountingConcept`, `ThirdParty`, `AccountingPeriod`, `VoucherSequence`, `JournalEntry`, `JournalEntryLine` | [comprobantes](../05_Modulos/comprobantes.md) y vecinos |
| Facturación y cartera | `Invoice`, `InvoiceLine`, `Payment`, `PaymentAgreement`, `PaymentSchedule`, `PaymentAllocation`, `ElectronicDocument`, `TechnologyProviderConfig` | [facturacion_y_cartera](../05_Modulos/facturacion_y_cartera.md) |
| Bancos | `BankAccount`, `BankTransaction`, `BankReconciliation` | [bancos](../05_Modulos/bancos.md) |
| Inventarios | `Product`, `Warehouse`, `InventoryMovement`, `InventoryBalance`, `InventoryCount`, `InventoryCountLine` | [inventarios](../05_Modulos/inventarios.md) |
| Nómina | `Employee`, `EmployeeContract`, `EmployeeAffiliation`, `EmployeeDocument`, `PayrollPeriod`, `PayrollSettlement`, `PayrollItem`, `PayrollNovelty`, `PayrollConcept`, `PayrollRuleSet`, `PayrollRule`, `PayrollDetail`, `OutboxEvent` | [nomina](../05_Modulos/nomina.md) |
| Activos fijos | `FixedAsset`, `AssetDepreciation` | [activos_fijos](../05_Modulos/activos_fijos.md) |
| Presupuestos | `Budget`, `BudgetLine` | [presupuestos](../05_Modulos/presupuestos.md) |
| Impuestos | `TaxPeriod`, `TaxLine` | [impuestos](../05_Modulos/impuestos.md) |

### El corazón contable

```mermaid
erDiagram
  Company ||--o{ Account : "PUC propio"
  Company ||--o{ ThirdParty : "terceros"
  Company ||--o{ AccountingPeriod : "12 meses por año"
  Company ||--o{ JournalEntry : "comprobantes"
  Account ||--o{ Account : "padre e hijas"
  AccountingPeriod ||--o{ JournalEntry : "agrupa"
  JournalEntry ||--|{ JournalEntryLine : "líneas"
  Account ||--o{ JournalEntryLine : "se imputa"
  ThirdParty ||--o{ JournalEntryLine : "opcional"
  CostCenter ||--o{ JournalEntryLine : "opcional"
```

- Cada empresa tiene **su propio plan de cuentas** (`Account` con `companyId`), sus terceros y sus periodos.
- Un comprobante (`JournalEntry`) tiene tipo, número, fecha, estado (`DRAFT`, `POSTED`, `VOIDED`) y totales. El enum `JournalEntryType` tiene 44 tipos: desde `INGRESO`, `EGRESO`, `NOTA_CONTABLE`, `COMPRA` y `VENTA` hasta `NOMINA`, `DEPRECIACION` y `PUNTO_VENTA`.
- Cada línea (`JournalEntryLine`) lleva una cuenta, un débito y un crédito, y opcionalmente un tercero y un centro de costo.
- El consecutivo sale de `VoucherSequence`, uno por empresa, tipo y año.

## Lo que la base hace cumplir

- **Dinero en decimal exacto, nunca `float`:** 73 campos `Decimal(18,2)`, más algunos `Decimal(18,4)` y `(18,6)` para cantidades, tasas y costos. Ningún campo `Float` en los cuatro esquemas.
- **Unicidad por empresa** (30 restricciones compuestas en `financiera`), por ejemplo: un código de cuenta por empresa (`Account [companyId, code]`), un número de comprobante por empresa y tipo (`JournalEntry [companyId, type, number]`), un tercero por identificación, un periodo por año y mes, un NIT por país en `Company`.
- **Borrado:** las líneas se borran con su comprobante (`Cascade`); una cuenta con movimientos no se puede borrar (`Restrict` desde `JournalEntryLine`); al borrar un tercero o un centro de costo, la línea queda sin él (`SetNull`).
- **Una sola restricción `CHECK`** en todas las migraciones: `plans_code_numeric_check` en Identity (códigos de plan de dos dígitos).

> [!IMPORTANT]
> La base **no** hace cumplir las reglas contables: ni que débitos sean iguales a créditos, ni que una línea no tenga débito y crédito a la vez, ni que los valores no sean negativos, ni que un periodo cerrado no reciba comprobantes. Todo eso vive solo en el código de la API. Ver [restricciones](../01_Contexto/restricciones.md).

## `dccp_identity`

`User` (credenciales, 2FA, `sessionVersion`), `Organization` (la empresa cliente), `Membership` (rol y productos de cada usuario en cada organización), `Plan` (con `permissionPolicyVersion`), `Subscription`, `SubscriptionSeatPurchase` (cupos de usuario comprados), `ProductEntitlement` (qué producto y módulo tiene cada suscripción), `UserInvitation`, `Session`, `AuthAuditLog`, `PushSubscription`, `NotificationPreference`.

## `dccp_comunicaciones`

`ToolRun` (cada ejecución de una herramienta), y el chat: `CorporateWorkspace`, `CorporateWorkspaceMember`, `CorporateMessage`, `CorporateMessageAttachment` (los archivos van al disco, no a la base), `CorporateMessageReceipt` (entrega y lectura). En el esquema `landing`: `ContactLead` (`contact_leads`).

## Ver también

- [vision_general](vision_general.md) — qué proceso usa cada base y cómo se sincronizan
- [despliegue](despliegue.md) — cómo se aplican las migraciones
- [restricciones](../01_Contexto/restricciones.md) — las reglas contables que la base no hace cumplir
- [abiertas](../06_Decisiones/abiertas.md) — A-02, `passwordHash` en `financiera.users`
- `app/Nuevos_Proyectos/Financiera/prisma/`
