---
resumen: "Reportes financieros y libros: balance de prueba, estado de resultados, balance general, libro diario, libro auxiliar, flujo de efectivo, cambios en el patrimonio y el tablero gerencial, con exportación a Excel, PDF y CSV."
tipo: modulo
modulo: reports
codigo: ["app/Nuevos_Proyectos/Financiera/apps/api/src/modules/reports/reports.routes.ts", "app/Nuevos_Proyectos/Financiera/apps/api/src/modules/reports/reports.pdf.ts", "app/Nuevos_Proyectos/Financiera/apps/web/src/app/reports/", "app/Nuevos_Proyectos/Financiera/apps/web/src/app/dashboard/"]
origen: "código de app/ al commit 415e787"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Reportes

En esta nota, `routes.ts` es `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/reports/reports.routes.ts` y `test` es `Financiera/apps/api/tests/accounting.test.ts`.

## Para qué existe

Es lo que el contador entrega: los libros oficiales y los estados financieros de la empresa en un periodo, y un tablero con indicadores para la gerencia. Todo sale de los comprobantes asentados.

## Reglas de negocio

1. **Solo cuentan los comprobantes asentados** (`POSTED`): los borradores y los anulados no aparecen. Todas las consultas de comprobantes filtran por estado (`routes.ts:260`, `:383`, `:518` y siguientes).
2. **Balance de prueba:** suma débitos y créditos por cuenta en un rango de fechas, hasta el nivel pedido, con saldo anterior y, si se pide, desglose por tercero (`withThirdParties`). Marca si cuadra con una tolerancia de un centavo — `generateTrialBalanceData`, `routes.ts:1575-1925`. Pruebas `test:844`, `test:1146`.
3. **Estado de resultados:** ingresos menos costos y gastos del rango; muestra utilidad bruta, resultado operacional y resultado neto — `routes.ts:238-361`, `generateIncomeStatementData` `:1264`. Prueba `test:861`.
4. **Balance general** a una fecha de corte: activo, pasivo y patrimonio acumulados desde el inicio, con el resultado del ejercicio; comprueba **Activo = Pasivo + Patrimonio** con tolerancia de un centavo — `routes.ts:362-504`, `:1347-1411`. Prueba `test:877`.
5. **Libro diario y libro auxiliar** (este agrupado por cuenta, con filtros de rango de cuentas) — `routes.ts:505`, `:639`, `generateAuxiliaryBookData` `:974`. Prueba `test:1102`.
6. **Flujo de efectivo simplificado:** toma las cuentas de tesorería (grupo `TESORERIA` o código que empieza por `11`) y clasifica cada movimiento como *Financiación* si viene de un comprobante de apertura o cierre, y como *Operación* en todo lo demás — `routes.ts:564-581`. No tiene categoría de inversión. ⚠ Contrastar con lo que pide la NIIF.
7. **Tablero gerencial** (`/management-summary` y `/management-insights`): efectivo en bancos, cartera y cuentas por pagar de facturas no anuladas, endeudamiento, margen bruto, EBITDA y punto de equilibrio — `routes.ts:594-638`.
8. **Exportar:** Excel (`exceljs`), PDF (`reports.pdf.ts`) y CSV (`routes.ts:961`). Pruebas `test:1130`, `test:1169` y `tests/reports.pdf.test.ts`.
9. **Permiso único:** todas las rutas piden `reports.read`, y todas se calculan solo con los datos de la empresa activa.

> [!NOTE]
> Los montos se leen de la base en `Decimal` pero los totales de los reportes se suman como números de JavaScript y se redondean a centavos (`money`, `routes.ts:21`). Por eso las comparaciones usan una tolerancia de 0,01. Ver [invariantes](../03_Reglas/invariantes.md).

## Cómo está construido

**Pantallas:** `/reports` (`Financiera/apps/web/src/app/reports/page.tsx`, 845 líneas) y `/dashboard` (resumen, últimos comprobantes y tablero gerencial).

| Método | Ruta (`/api/v1/reports`) | Qué hace |
|---|---|---|
| GET | `/trial-balance` | Balance de prueba |
| GET | `/income-statement` | Estado de resultados |
| GET | `/balance-sheet` | Balance general a una fecha |
| GET | `/journal-book`, `/auxiliary-book` | Libro diario y libro auxiliar |
| GET | `/cash-flow`, `/equity-changes` | Flujo de efectivo y cambios en el patrimonio |
| GET | `/management-summary`, `/management-insights` | Tablero gerencial |
| GET | `/export/<reporte>-excel`, `/export/<reporte>-pdf`, `/export/:reportType` | Descargas en Excel, PDF y CSV (11 rutas) |

Todas piden `reports.read`.

## Lo que falta o no está claro

- El flujo de efectivo es simplificado (regla 6) `[sin verificar]` si basta para lo que exige la norma.
- **P-30:** Totales con números de JavaScript (nota de arriba).

## Ver también

- [comprobantes](comprobantes.md) — de dónde salen todos los movimientos
- [periodos](periodos.md) — los meses cerrados sobre los que se reporta
- [tesoreria](tesoreria.md) — estados de cuenta, vencimientos y cartera por edades
- [plan_de_cuentas](plan_de_cuentas.md) — tipos y niveles de cuenta con los que se agrupa
- `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/reports/`
