---
resumen: "Lo que manda sobre todo: la normativa contable y tributaria colombiana, las 7 reglas contables que deben cumplirse y probarse (con su estado real en el código) y las condiciones de Juan."
tipo: contexto
origen: "guía «Forma de trabajo y aprendizaje» de Alejandro §6-7 (2026-12-16); guía «Contexto de configuración» (2026-12-17); app/Nuevos_Proyectos/Financiera/docs/accounting-rules.md; código de app/ al commit 415e787"
actualizado: 2026-12-18
revisado: 2026-12-18
verificado: false
---

# Restricciones

Lo que está aquí manda sobre cualquier pedido. Si una tarea choca con una de estas reglas, se para y se pregunta ([trabajo_con_ia](../03_Reglas/trabajo_con_ia.md)).

**Principio:** lo que la norma prohíbe no debe poder hacerse en el sistema, con ningún rol. No se programa como un permiso que se le niega a alguien: si el superadministrador puede hacerlo, la regla no se cumple.

## Las 7 reglas contables

Son las de la guía de Alejandro: cada una debe cumplirse **y** tener una prueba. Si la plataforma viola alguna, es un hallazgo para reportarle a Juan.

| # | Regla | Estado en el código (al commit `415e787`) | Prueba |
|---|---|---|---|
| 1 | **Balance:** todo comprobante cumple débitos = créditos | **Cumple al asentar**, en la API. Un borrador puede guardarse descuadrado; la base no lo exige ([comprobantes](../05_Modulos/comprobantes.md), reglas 1 y 5) | Sí (`accounting.test.ts:403`, `:441`) |
| 2 | **Inmutabilidad:** un comprobante asentado no se edita ni se borra; se anula o se reversa con otro | **No cumple.** La API y la pantalla dejan editar un asentado y borrar uno en cualquier estado si el mes está abierto. Es A-01 | No (P-03) |
| 3 | **Periodo cerrado:** nada se registra ni se modifica en un mes cerrado | **Cumple casi siempre:** comprobantes, facturas, pagos, inventario, nómina, activos (`operations.routes.ts:171`, `:211`, `:256`, `:285`, `:310`) y carga masiva (`masivos.routes.ts:317`) lo revisan. **Excepción:** anular una factura (P-07). Quién reabre: A-09 | Sí, solo comprobantes (`accounting.test.ts:800`) |
| 4 | **Dinero exacto:** decimales exactos en la base y en el código, nunca `float`; redondeo definido | **Parcial.** La base usa `Decimal` en todo el dinero. En el código, comprobantes, conceptos y carga masiva calculan con `Decimal`; operaciones, reportes, nómina, inventarios y activos fijos pasan a números de JavaScript y redondean a centavos, y los reportes comparan con una tolerancia de 0,01. No hay una regla de redondeo única | Parcial (`operations.calculations.test.ts`) |
| 5 | **Trazabilidad:** cada cambio deja quién, cuándo y qué | **Parcial.** Cada escritura llama a `logAudit` (tabla `AuditLog`, con los campos sensibles tachados), pero se escribe fuera de la transacción: si falla, solo queda un mensaje en la consola (P-02). Los inicios de sesión van a `AuthAuditLog` en Identity | No: ninguna prueba revisa que una escritura deje su registro |
| 6 | **Aislamiento:** la empresa A nunca ve ni toca datos de la empresa B | **Cumple** en la API de Financiera: empresa activa obligatoria y filtro por `companyId` en cada consulta ([aislamiento](../03_Reglas/aislamiento.md)) | Parcial: prueba entrar a una empresa ajena (`accounting.test.ts:230`), no pedir por id un registro de otra (P-18) |
| 7 | **Cuadre de reportes:** el balance de prueba cuadra y activo = pasivo + patrimonio | **Se informa, no se impone:** el balance de prueba y el balance general dicen si cuadran, con tolerancia de un centavo ([reportes](../05_Modulos/reportes.md)) | Sí (`accounting.test.ts:844`, `:877`) |

> [!WARNING]
> Las pruebas de `accounting.test.ts` que cita la tabla existen, pero **hoy fallan** antes de llegar a lo que prueban: el login que usan ya no existe en la app de Financiera (P-22, corrida del 2026-12-18). Hasta que se arreglen, ninguna de estas reglas tiene una prueba que corra.

> [!IMPORTANT]
> La base de datos no hace cumplir ninguna de estas reglas: todo depende del código de la API ([datos](../02_Arquitectura/datos.md)). Un script o una migración que escriba directo en la base puede romperlas sin que nada lo detenga.

## Normativa colombiana

> [!WARNING]
> Las normas tributarias cambian cada año. Lo de esta tabla dice **qué hace la plataforma**, no qué exige hoy la ley. Antes de dar una tarifa, un tope o una norma como hecho, se avisa que puede haber cambiado y se verifica en la fuente oficial (DIAN, Consejo Técnico de la Contaduría Pública).

| Tema | Qué hace la plataforma | Nota |
|---|---|---|
| Plan Único de Cuentas (PUC) | Cada empresa nace con un PUC de 3.141 cuentas; la primera cifra es la clase | [plan_de_cuentas](../05_Modulos/plan_de_cuentas.md) |
| NIIF | Clasifica cuentas en corriente y no corriente (`AccountClassification`); los estados financieros siguen esa forma `[sin verificar]` que cumplan un marco NIIF concreto | [reportes](../05_Modulos/reportes.md) |
| Dígito de verificación del NIT | Módulo 11 de la DIAN; el código cita el artículo 555-1 del Estatuto Tributario (Decreto 624 de 1989) en `packages/shared/src/utils/dian-dv.ts` | [terceros](../05_Modulos/terceros.md) |
| Retención en la fuente, ReteIVA, ReteICA y UVT | Tabla de retenciones y valor de la UVT de 2026 escritos en el código (P-06) | [conceptos_y_retenciones](../05_Modulos/conceptos_y_retenciones.md) |
| IVA y periodos tributarios | Resumen del mes, cierre y pago de cada periodo | [impuestos](../05_Modulos/impuestos.md) |
| Información exógena | Una versión preliminar del año | [impuestos](../05_Modulos/impuestos.md) |
| Facturación electrónica | Se arman los documentos, pero no se transmiten: el proveedor tecnológico es un adaptador pendiente (D-05) | [facturacion_y_cartera](../05_Modulos/facturacion_y_cartera.md) |
| Nómina electrónica y aportes | Hay un proveedor de nómina electrónica en el código; la nómina nueva no calcula aportes de ley (P-10) | [nomina](../05_Modulos/nomina.md) |
| Depreciación | Tasas fiscales por tipo de activo | [activos_fijos](../05_Modulos/activos_fijos.md) |

## Las condiciones de Juan

Juan las puso para dejar trabajar a Alejandro en su repositorio. No se negocian (D-07):

1. **Cuenta secundaria:** todo se hace con la cuenta de GitHub `esteban-2002`. La cuenta personal de Alejandro no aparece nunca en el proyecto: ni en commits, ni en llaves, ni en el navegador.
2. **Cero rastro de IA** en `app/`: ningún archivo de IA versionado, ninguna firma ni mención de herramientas de IA en commits, ramas ni pull requests.

Cómo se cumplen en la práctica: [git](../03_Reglas/git.md) y [trabajo_con_ia](../03_Reglas/trabajo_con_ia.md).

## Ver también

- [invariantes](../03_Reglas/invariantes.md) — cómo hace cumplir el código lo que sí cumple
- [comprobantes](../05_Modulos/comprobantes.md) — dónde viven las reglas 1 a 3
- [abiertas](../06_Decisiones/abiertas.md) — A-01 (inmutabilidad) y A-09 (reapertura)
- [pendientes](../08_Estado/pendientes.md) — P-02, P-03, P-06, P-07, P-10 y P-18
- [glosario](glosario.md) — qué es cada término contable
- `app/Nuevos_Proyectos/Financiera/apps/api/src/`
