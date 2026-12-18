---
resumen: "Nómina en dos implementaciones: el módulo nuevo /payroll (empleados, contratos, afiliaciones, novedades, periodos y liquidación con cola Outbox, sin asiento contable) y la nómina simple de /operations, que sí contabiliza. No calcula sola los aportes de ley."
tipo: modulo
modulo: payroll
codigo: ["app/Nuevos_Proyectos/Financiera/apps/api/src/modules/payroll/payroll.routes.ts", "app/Nuevos_Proyectos/Financiera/apps/api/src/modules/payroll/outbox.ts", "app/Nuevos_Proyectos/Financiera/apps/api/src/modules/payroll/epayroll.provider.ts", "app/Nuevos_Proyectos/Financiera/apps/api/src/modules/operations/operations.routes.ts", "app/Nuevos_Proyectos/Financiera/apps/api/src/modules/operations/operations.calculations.ts"]
origen: "código de app/ al commit 415e787; Financiera/docs/payroll-architecture.md (vigente) como apoyo"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Nómina

En esta nota, `payroll.ts` es `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/payroll/payroll.routes.ts` y `operations.ts` es `…/modules/operations/operations.routes.ts`.

> [!IMPORTANT]
> Hay **dos nóminas** en el código y no está claro cuál es la vigente (A-04). Esta nota describe las dos.

## Para qué existe

Para pagarles a los empleados lo que les corresponde cada periodo, con sus deducciones, los aportes que paga la empresa y las provisiones de prestaciones, y llevar la hoja de vida laboral de cada uno. En Colombia además debe emitirse la nómina electrónica a la DIAN.

## Reglas de negocio: módulo `/payroll` (el nuevo)

1. **Hoja de vida laboral:** empleados (identificación única por empresa, `payroll.ts:269`), filiales, contratos, afiliaciones a salud, pensión, ARL, caja de compensación y cesantías (`payroll.ts:25`), y documentos de hasta 5 MB (`payroll.ts:303`).
2. **Conceptos y reglas versionadas** por empresa (`PayrollConcept`, `PayrollRuleSet` con nombre y versión únicos).
3. **Novedades** (horas extra, recargos, bonificaciones, ausencias…) con aprobación o rechazo; una vez procesadas no cambian (`payroll.ts:431`). Una novedad externa no se repite (`PayrollNovelty [companyId, externalId]`).
4. **Ciclo del periodo:** abierto → aprobar novedades → **calcular** (queda `LIQUIDATED` y bloqueado) → **cerrar** (`CLOSED`). Solo se cierra un periodo liquidado y bloqueado (`payroll.ts:422`); un periodo ya liquidado no se recalcula, se crea otra versión (`payroll.ts:451`).
5. **El cálculo suma lo que recibe:** salario base (el del empleado si no se envía), extras, recargos, bonificaciones y ausencias aprobadas; resta las deducciones y suma al costo de la empresa los aportes, parafiscales y provisiones — `calculatePeriod`, `payroll.ts:436-500`, con `calculatePayrollItem` de `operations.calculations.ts`. **No calcula por sí mismo** los porcentajes de salud, pensión, parafiscales ni provisiones: si no se envían, valen 0. El campo `transportAllowanceEligible` existe pero ningún cálculo lo usa.
6. **Todo en una transacción:** liquidación, detalle por concepto, novedades aplicadas y el evento `payroll.calculated` en la cola Outbox (`payroll.ts:448-471`).
7. **Nadie procesa la cola:** `publishPendingPayrollEvents` (`outbox.ts:29`) no se llama desde ningún lado. Por eso **este módulo no genera asiento contable** ni envía nómina electrónica. El proveedor de nómina electrónica es solo una interfaz (`epayroll.provider.ts`).
8. **Permisos:** `payroll.read` y `payroll.write`.

## Reglas de negocio: nómina en `/operations` (la simple)

9. **Periodo de nómina** con sus ítems por empleado y **asiento automático** (`autoPost` por defecto) con referencia `PAYROLL:<id>`, contra gasto de nómina y pasivo — `createPayrollJournal`, `operations.ts:280-305`. El periodo contable debe estar abierto (`operations.ts:285`).
10. **Liquidación de contrato:** vacaciones (salario ÷ 30 × días), salarios pendientes, bonificaciones, cesantías, intereses y deducciones — `calculatePayrollSettlement`, `operations.calculations.ts`.

⚠ Todo lo laboral (porcentajes, topes, SMMLV, auxilio de transporte) es norma colombiana que cambia cada año: verificar la vigente.

## Cómo está construido

**Pantalla:** pestaña `payroll` de `/operations` `[sin verificar]` a cuál de las dos API llama cada parte.

| Método | Ruta | Qué hace | Permiso |
|---|---|---|---|
| GET, POST, PATCH | `/api/v1/payroll/branches`, `/employees`, `/employees/:id`, `/employees/:id/profile` | Filiales y empleados | `payroll.*` |
| POST, GET, DELETE | `/api/v1/payroll/employees/:employeeId/documents…` | Documentos del empleado | `payroll.*` |
| POST, PATCH | `/api/v1/payroll/…/contracts`, `/…/affiliations` | Contratos y afiliaciones | `payroll.write` |
| GET, POST | `/api/v1/payroll/concepts`, `/rule-sets` | Conceptos y reglas | `payroll.*` |
| GET, POST | `/api/v1/payroll/novelties`, `/:id/approve`, `/:id/reject` | Novedades | `payroll.*` |
| GET, POST | `/api/v1/payroll/periods`, `/:id/approve-novelties`, `/:id/calculate`, `/:id/close` | Periodos y liquidación | `payroll.*` |
| GET, POST | `/api/v1/operations/employees`, `/payroll/periods`, `/payroll/settlements` | La nómina simple | `payroll.*` |

Pruebas: `tests/operations.calculations.test.ts` (cálculo de ítem y liquidación) y `tests/payroll.outbox.test.ts` (solo la espera entre reintentos).

## Lo que falta o no está claro

- **A-04:** ¿cuál de las dos nóminas es la vigente? Ver [abiertas](../06_Decisiones/abiertas.md).
- **P-10:** El módulo nuevo no contabiliza ni calcula los aportes de ley (reglas 5 y 7). Ver [pendientes](../08_Estado/pendientes.md).
- Nómina electrónica DIAN sin implementar.

## Ver también

- [comprobantes](comprobantes.md) — el asiento `PAYROLL:` de la nómina simple
- [terceros](terceros.md) — cada empleado puede ligarse a un tercero
- [tomadas](../06_Decisiones/tomadas.md) — D-02, monolito modular con Outbox
- [integraciones](../02_Arquitectura/integraciones.md) — la nómina electrónica pendiente
- [restricciones](../01_Contexto/restricciones.md) — la norma laboral que manda
- `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/payroll/`
