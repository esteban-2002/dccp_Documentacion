---
resumen: "Carga masiva de comprobantes y activos fijos desde un CSV: plantilla, validación completa antes de guardar, creación en una sola transacción y qué permisos pide."
tipo: modulo
modulo: masivos
codigo: ["app/Nuevos_Proyectos/Financiera/apps/api/src/modules/masivos/masivos.routes.ts", "app/outputs/plantilla-carga-contable/", "app/Nuevos_Proyectos/Financiera/apps/web/src/app/masivos/"]
origen: "código de app/ al commit 415e787; app/outputs/plantilla-carga-contable/GUIA_CARGA_CONTABLE_PLANO.md (vigente)"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Carga masiva

En esta nota, `routes.ts` es `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/masivos/masivos.routes.ts`.

## Para qué existe

Para pasar muchos comprobantes de una vez, por ejemplo al migrar una empresa desde otro programa, en vez de digitarlos uno por uno. También carga activos fijos con su comprobante de compra.

## Reglas de negocio

1. **Formato:** CSV en UTF-8, separado por punto y coma, fechas `AAAA-MM-DD`, valores con punto decimal y sin separador de miles, máximo **5 MB** (`routes.ts:342`). Las filas que empiezan por `#` son ejemplos y se ignoran. El detalle completo está en `app/outputs/plantilla-carga-contable/GUIA_CARGA_CONTABLE_PLANO.md`.
2. **Las filas con el mismo `id_comprobante` forman un comprobante**, que debe cuadrar y cumplir las mismas reglas que uno manual: cuentas auxiliares y activas (`routes.ts:278`), periodo existente y abierto (`:317`, `:358`).
3. **Primero se valida todo el archivo** (`/import/preview`) y se devuelven los errores por fila; si hay uno solo, no se guarda nada (`routes.ts:443`).
4. **Todo o nada:** la confirmación (`/import/commit`) crea todos los comprobantes y activos dentro de una sola transacción (`routes.ts:445`). Se pueden crear asentados o en borrador.
5. **Activos fijos:** la vida útil no puede superar el máximo fiscal y las retenciones no pueden superar el costo (`routes.ts:387`, `:400`). Cada activo genera su comprobante de adquisición, siempre asentado, con referencia `ASSET:<id>:ACQUISITION` (`routes.ts:415`).
6. **Consecutivos:** usa la misma numeración por empresa, tipo y año que [comprobantes](comprobantes.md), con el mismo problema al cambiar de año (P-01).
7. **Permisos, revisados dentro del módulo** (`requireAnyImportPermission`, `routes.ts:64-70`): consultar pide `journal_entries.read` **o** `assets.read`; confirmar pide `journal_entries.write` **o** `assets.write`; si el archivo trae activos, además `assets.write` (`routes.ts:444`).
8. Cada comprobante y activo creado queda en auditoría con `source: 'BULK_IMPORT'`.

## Cómo está construido

**Pantallas:** `/masivos` y `/masivos/importar` (`Financiera/apps/web/src/app/masivos/`).

| Método | Ruta (`/api/v1/masivos`) | Qué hace | Permiso |
|---|---|---|---|
| GET | `/import/template` | Descarga la plantilla CSV con ejemplos | `journal_entries.read` o `assets.read` |
| POST | `/import/preview` | Valida el archivo y muestra errores | igual |
| POST | `/import/commit` | Crea todo en una transacción | `journal_entries.write` o `assets.write` |

## Lo que falta o no está claro

- **P-09:** Por la regla 7, alguien con solo `assets.write` podría cargar comprobantes contables sin tener `journal_entries.write`. `[sin verificar]` corriendo. Ver [pendientes](../08_Estado/pendientes.md).
- **P-23:** No tiene pruebas automáticas.

## Ver también

- [comprobantes](comprobantes.md) — las reglas que debe cumplir cada comprobante cargado
- [activos_fijos](activos_fijos.md) — qué pasa con los activos después de cargarlos
- [periodos](periodos.md) — por qué un mes cerrado rechaza la carga
- [plan_de_cuentas](plan_de_cuentas.md) — los códigos de cuenta que espera el archivo
- `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/masivos/`
