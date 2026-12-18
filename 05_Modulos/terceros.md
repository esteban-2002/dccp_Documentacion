---
resumen: "Terceros de cada empresa (clientes, proveedores, empleados): identificación única, cálculo del dígito de verificación (DV) del NIT y su historial de movimientos."
tipo: modulo
modulo: third-parties
codigo: ["app/Nuevos_Proyectos/Financiera/apps/api/src/modules/third-parties/third-parties.routes.ts", "app/Nuevos_Proyectos/Financiera/packages/shared/src/utils/dian-dv.ts", "app/Nuevos_Proyectos/Financiera/apps/web/src/app/third-parties/"]
origen: "código de app/ al commit 415e787"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Terceros

En esta nota, `routes.ts` es `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/third-parties/third-parties.routes.ts` y `test` es `Financiera/apps/api/tests/accounting.test.ts`.

## Para qué existe

Un tercero es la persona o empresa con la que se hace una operación: el cliente al que se le vende, el proveedor al que se le compra, el empleado al que se le paga. Casi todo movimiento contable va ligado a un NIT o una cédula, y de ahí salen la cartera, los certificados y la información para la DIAN.

## Reglas de negocio

1. **Una identificación por empresa:** no se repite el mismo tipo y número de documento — `routes.ts:103`, `:220` y la base (`ThirdParty [companyId, identificationNumber]`). El número se limpia antes de guardarlo (`normalizeIdentificationNumber`).
2. **DV automático para NIT:** si el tipo es `NIT` y no se envía el DV, se calcula con el algoritmo módulo 11 de la DIAN — `packages/shared/src/utils/dian-dv.ts`, llamado en `routes.ts:89` (al crear) y `:214` (al editar). Pruebas `test:61` y `test:341`. ⚠ Algoritmo de la DIAN: verificar contra la fuente oficial.
3. **Si se envía un DV, no se comprueba** contra el calculado. `[sin verificar]` si es a propósito.
4. **Un mismo tercero puede ser cliente, proveedor y empleado a la vez** (`isCustomer`, `isSupplier`, `isEmployee`). Ser cliente importa: una venta a cuentas por cobrar exige un tercero marcado como cliente ([comprobantes](comprobantes.md), regla 8).
5. **Usa los permisos del plan de cuentas:** leer pide `accounts.read` y crear o editar, `accounts.write`. No hay permiso propio de terceros.
6. Crear y editar dejan registro de auditoría (`logAudit`).

## Cómo está construido

**Pantalla:** `/third-parties` (`Financiera/apps/web/src/app/third-parties/page.tsx`), con campos de ubicación de Colombia (`components/ColombiaLocationFields.tsx`, datos en `packages/shared/src/data/colombia-locations.json`).

| Método | Ruta (`/api/v1/third-parties`) | Qué hace | Permiso |
|---|---|---|---|
| GET | `/` | Directorio con búsqueda por documento, nombre o correo y filtros de cliente, proveedor y empleado | `accounts.read` |
| POST | `/` | Crea un tercero (con DV automático) | `accounts.write` |
| GET | `/:id` | Detalle con sus últimos 20 movimientos contables | `accounts.read` |
| PATCH | `/:id` | Edita | `accounts.write` |

No hay ruta para borrar un tercero.

## Lo que falta o no está claro

- **P-05:** La regla 3 (DV enviado sin comprobar). Ver [pendientes](../08_Estado/pendientes.md).

## Ver también

- [comprobantes](comprobantes.md) — las líneas que llevan tercero y la regla de cuentas por cobrar
- [facturacion_y_cartera](facturacion_y_cartera.md) — clientes y proveedores en facturas y estados de cuenta
- [nomina](nomina.md) — los empleados tienen además su propia ficha
- [glosario](../01_Contexto/glosario.md) — NIT, DV, tercero
- `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/third-parties/`
