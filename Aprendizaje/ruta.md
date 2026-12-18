---
resumen: "Ruta para aprender la plataforma DCCP: 14 pasos en orden, cada uno con su nota del proyecto, su código y su estado."
tipo: aprendizaje
origen: "Guía «Forma de trabajo y aprendizaje» de Alejandro §5 y §6 (2026-12-16), módulos de Archivo/Migracion/esqueleto.md"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Ruta de aprendizaje

Estado de cada paso: **pendiente** → **visto** (hubo sesión) → **verificado** (comprobé en el código lo que dicen sus notas). El protocolo de aprendizaje lo actualiza al cerrar cada sesión.

Las rutas al código son relativas a `dccp/`. Las de Financiera empiezan en `app/Nuevos_Proyectos/Financiera/` y se abrevian `Financiera/`.

| # | Paso | Notas del proyecto | Dónde se ve en el código | Estado |
|---|---|---|---|---|
| 1 | **Stack y arranque:** qué lenguajes y frameworks hay, cómo se corre en local y cómo se despliega. Meta: ver la app corriendo en este PC | [stack](../02_Arquitectura/stack.md), [entorno_local](../02_Arquitectura/entorno_local.md), [pruebas_y_ejecucion](../02_Arquitectura/pruebas_y_ejecucion.md), [despliegue](../02_Arquitectura/despliegue.md) | `app/package.json`, `app/ecosystem.config.cjs`, `Financiera/package.json` | pendiente |
| 2 | **Modelo de datos, el corazón:** empresa, cuenta, tercero, comprobante y sus líneas, periodo, y cómo se relacionan | [datos](../02_Arquitectura/datos.md), [vision_general](../02_Arquitectura/vision_general.md) | `Financiera/prisma/financiera/schema.prisma` | pendiente |
| 3 | **Partida doble y estados de un comprobante:** débito, crédito, naturaleza; borrador, asentado y anulado. Incluye la pregunta abierta A-01 | [comprobantes](../05_Modulos/comprobantes.md), [restricciones](../01_Contexto/restricciones.md) | `Financiera/apps/api/src/modules/journal-entries/journal-entries.routes.ts` | pendiente |
| 4 | **Plan Único de Cuentas (PUC):** clases, niveles, cuentas de movimiento | [plan_de_cuentas](../05_Modulos/plan_de_cuentas.md) | `Financiera/apps/api/src/modules/accounts/`, `Financiera/packages/shared/` | pendiente |
| 5 | **Terceros y dígito de verificación** | [terceros](../05_Modulos/terceros.md) | `Financiera/apps/api/src/modules/third-parties/` | pendiente |
| 6 | **Un flujo de punta a punta: crear una factura de venta**, desde el botón hasta el asiento guardado | [facturacion_y_cartera](../05_Modulos/facturacion_y_cartera.md), [comprobantes](../05_Modulos/comprobantes.md) | `Financiera/apps/web/src/components/journal-entries/SalesInvoiceForm.tsx`, `Financiera/apps/api/src/modules/operations/operations.routes.ts` | pendiente |
| 7 | **Las pruebas que ya existen:** qué consideró importante quien construyó esto | [pruebas_y_ejecucion](../02_Arquitectura/pruebas_y_ejecucion.md) | `Financiera/apps/api/tests/` | pendiente |
| 8 | **Multiempresa y permisos:** cómo se aíslan los datos entre empresas y qué puede hacer cada rol y cada plan | [aislamiento](../03_Reglas/aislamiento.md), [invariantes](../03_Reglas/invariantes.md), [planes_y_suscripciones](../05_Modulos/planes_y_suscripciones.md) | `Financiera/apps/api/src/middlewares/` | pendiente |
| 9 | **Retenciones e impuestos:** IVA, retención en la fuente, ReteICA. ⚠ La norma cambia: verificar la vigente | [conceptos_y_retenciones](../05_Modulos/conceptos_y_retenciones.md), [impuestos](../05_Modulos/impuestos.md) | `Financiera/apps/api/src/modules/concepts/` | pendiente |
| 10 | **Cierre de periodo y reportes:** balance de prueba, estado de resultados, balance general | [periodos](../05_Modulos/periodos.md), [reportes](../05_Modulos/reportes.md) | `Financiera/apps/api/src/modules/periods/`, `Financiera/apps/api/src/modules/reports/` | pendiente |
| 11 | **Tesorería, bancos y cartera** | [tesoreria](../05_Modulos/tesoreria.md), [bancos](../05_Modulos/bancos.md), [facturacion_y_cartera](../05_Modulos/facturacion_y_cartera.md) | `Financiera/apps/api/src/modules/treasury/` | pendiente |
| 12 | **Facturación electrónica DIAN y las herramientas de Comunicaciones:** CUFE, XML UBL, causación. ⚠ Norma vigente | [facturacion_y_cartera](../05_Modulos/facturacion_y_cartera.md), [herramientas_dian](../05_Modulos/herramientas_dian.md), [descargador_facturas](../05_Modulos/descargador_facturas.md) | `app/Nuevos_Proyectos/Comunicaciones/server.js` | pendiente |
| 13 | **Nómina colombiana.** ⚠ Norma vigente | [nomina](../05_Modulos/nomina.md) | `Financiera/apps/api/src/modules/payroll/` | pendiente |
| 14 | **Inventarios, activos fijos y presupuestos** | [inventarios](../05_Modulos/inventarios.md), [activos_fijos](../05_Modulos/activos_fijos.md), [presupuestos](../05_Modulos/presupuestos.md) | `Financiera/apps/api/src/modules/operations/` | pendiente |

## Contabilidad mínima para empezar

Ideas de la guía de Alejandro que cada paso profundiza. ⚠ Lo colombiano se verifica contra la norma vigente en cada módulo.

- **Partida doble:** todo movimiento sale de un lado y entra a otro. Vendo $100 de contado: Caja +100 (débito), Ingresos +100 (crédito). Débitos = créditos, siempre.
- **PUC:** catálogo numerado de cuentas. La primera cifra es la clase: 1 activo, 2 pasivo, 3 patrimonio, 4 ingresos, 5 gastos, 6 costos.
- **Comprobante o asiento:** el documento que agrupa los débitos y créditos de una operación.
- **Terceros:** cada movimiento suele ir ligado a un NIT o una cédula (cliente, proveedor, empleado).
- **Periodos y cierres:** un mes cerrado no se modifica.

## Ver también

- [README](README.md) — índice de esta carpeta y cómo funciona
- [aprendizaje](../09_Protocolos/aprendizaje.md) — el ciclo de cada sesión
- [restricciones](../01_Contexto/restricciones.md) — las reglas contables que la plataforma debe cumplir
