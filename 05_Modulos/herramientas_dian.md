---
resumen: "Herramientas contables de Comunicaciones (ContaWeb): organizar el reporte de la DIAN, organizar ZIP, causación desde XML de facturas electrónicas, plantilla de carga para World Office, renombrar PDF y exportar terceros."
tipo: modulo
modulo: comunicaciones (herramientas)
codigo: ["app/Nuevos_Proyectos/Comunicaciones/server.js", "app/Nuevos_Proyectos/Comunicaciones/server/global-auth.js", "app/Nuevos_Proyectos/Comunicaciones/public/"]
origen: "código de app/ al commit 415e787; Comunicaciones/README.md (vigente) para el detalle de cada herramienta"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Herramientas DIAN (Comunicaciones)

En esta nota, `server.js` es `app/Nuevos_Proyectos/Comunicaciones/server.js` y `global-auth.js` es `app/Nuevos_Proyectos/Comunicaciones/server/global-auth.js`.

## Para qué existe

Son las tareas repetitivas del contador con los archivos que entrega la DIAN, convertidas en una página web. Antes eran scripts `.bat` y `.ps1` de Windows (`Historico/`, ignorado por Git). El orden del menú sigue el flujo de trabajo de Juan.

## Reglas de negocio

1. **Herramientas** (detalle en `Comunicaciones/README.md`):
   - **Organizar reporte DIAN** (`organize-dian`): parte el Excel de la DIAN en hojas por tipo de documento (factura de compra y venta, documento soporte, nómina emitida y recibida, acuses) con «Subtotal IVA» y formato contable.
   - **Organizar ZIP** (`organize-zip`): devuelve el ZIP ordenado en carpetas `PDF/`, `XML/` y `ZIP/`.
   - **Causación XML** (`causacion-xml`): lee XML UBL de facturas, notas crédito y notas débito, sueltos o en ZIP, y devuelve un JSON con descripciones, terceros y totales.
   - **Carga World Office, renombrar PDF y exportar terceros:** plantilla Excel para World Office, PDF renombrados del CUFE al consecutivo de World Office, y Excel con los terceros de los XML. Las tres piden el módulo `causacion-xml`.
2. **Cada ruta pide sesión global, suscripción activa de Comunicaciones y el módulo de la herramienta** — `requireGlobalAuth`, `requireActiveSubscription`, `requireModule(...)` en `global-auth.js:72-100`, usados en `server.js:1241`, `:1304`, `:1762`, `:1901`, `:1965`, `:2039`. Sin módulo: 403 «Este módulo no está incluido en su suscripción».
3. **Qué módulos trae cada plan** lo decide [planes_y_suscripciones](planes_y_suscripciones.md) (por ejemplo, la causación es del plan Empresarial según la plantilla).
4. **Cada ejecución queda registrada** en la tabla `tool_runs` (inicio, fin, estado) y se avisa en vivo, sin datos del archivo — `server.js:188-231`.
5. **Los archivos no se guardan:** se reciben en `uploads/`, se procesan y se borran (`server.js:1247-1295`). No hay base de datos de facturas aquí.
6. **No tiene login propio:** sus rutas viejas de login y administración responden 410 (`server.js:236`).

## Cómo está construido

Express (`server.js`, 2187 líneas) con una interfaz propia en `Comunicaciones/public/` (`index.html`, `app.js`). Se entra desde el portal de Financiera o desde `comunicaciones.dccpsas.co`.

| Método | Ruta | Qué hace | Módulo |
|---|---|---|---|
| POST | `/api/tools/organize-dian` | Organiza el Excel de la DIAN | `organize-dian` |
| POST | `/api/tools/organize-zip` | Organiza un ZIP | `organize-zip` |
| POST | `/api/causacion/process-xmls` | Lee los XML | `causacion-xml` |
| POST | `/api/causacion/generate-carga-wo` | Plantilla World Office | `causacion-xml` |
| POST | `/api/causacion/rename-pdfs` | Renombra PDF | `causacion-xml` |
| POST | `/api/causacion/export-terceros` | Excel de terceros | `causacion-xml` |

## Lo que falta o no está claro

- **P-12:** Las subidas usan `multer` sin límite de tamaño (`server.js:62`); el único límite sería el del proxy `[sin verificar]`.
- **P-21:** Unas 900 líneas del sistema viejo siguen en `server.js` sin ejecutarse (llaman a `readDB()`, que ya no existe). Ver [pendientes](../08_Estado/pendientes.md).
- **P-23:** Sin pruebas automáticas.

## Ver también

- [descargador_facturas](descargador_facturas.md) — la extensión que trae los archivos de la DIAN
- [corporate](corporate.md) — el otro producto dentro de Comunicaciones
- [planes_y_suscripciones](planes_y_suscripciones.md) — qué módulos tiene cada plan
- [integraciones](../02_Arquitectura/integraciones.md) — World Office y la DIAN
- [vision_general](../02_Arquitectura/vision_general.md) — cómo Comunicaciones verifica la sesión global
- `app/Nuevos_Proyectos/Comunicaciones/`
