---
resumen: "Descargador de facturas DIAN: extensión de Chrome que descarga en lote desde el catálogo de la DIAN usando la sesión del usuario, el host nativo de Windows que guarda los archivos y la API de licencias que valida cada uso."
tipo: modulo
modulo: comunicaciones (descargador), LICENSE_API
codigo: ["app/Nuevos_Proyectos/Comunicaciones/DescargadorFacturas/", "app/Nuevos_Proyectos/LICENSE_API/server.js", "app/Nuevos_Proyectos/Comunicaciones/server.js"]
origen: "código de app/ al commit 415e787; Comunicaciones/README.md y DEPLOY_LINUX.md como apoyo"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Descargador de facturas

`Comunicaciones/` abrevia `app/Nuevos_Proyectos/Comunicaciones/`.

## Para qué existe

El contador necesita descargar cientos de facturas electrónicas del portal de la DIAN. La DIAN pide entrar a mano (con token y un antibot), así que no se puede automatizar desde el servidor: la extensión trabaja dentro del Chrome del usuario, con la sesión que él abrió, y descarga todo en lote.

## Reglas de negocio

1. **La extensión** (Manifest V3, versión 1.3.1) trabaja sobre `catalogo-vpfe.dian.gov.co` y su ambiente de habilitación (`Comunicaciones/DescargadorFacturas/`).
2. **Autorización en tres pasos:**
   1. La extensión abre `/api/extension/authorize` en ContaWeb. Exige sesión global, el módulo `download-facturas` y un destino de redirección válido para esa extensión; devuelve un permiso firmado y de corta duración (`Comunicaciones/server.js:250-270`).
   2. La extensión lo canjea en LICENSE_API (`POST /v1/extension/exchange`): cada permiso sirve **una sola vez** y se cambia por un token de **5 minutos** (`LICENSE_API/server.js:24`, `:41-55`).
   3. En cada uso, LICENSE_API valida el token (`POST /v1/extension/validate`) y **vuelve a preguntar a ContaWeb** si el usuario sigue con licencia (`/api/internal/extension/entitlement`, `server.js:271`). Una licencia revocada deja de servir al instante.
3. **Firmas y comparaciones seguras:** HMAC-SHA256 con `LICENSE_GRANT_SECRET` y comparación en tiempo constante (`LICENSE_API/server.js:34-42`); ContaWeb y LICENSE_API comparten `LICENSE_SERVICE_SECRET`.
4. **Host nativo de Windows** (Go, `NativeHost/`): la extensión le pasa los archivos por *native messaging* y él escribe uno por cada XML o PDF en la carpeta que eligió el usuario. No envía nada al servidor. Se instala con `Install.cmd`, sin permisos de administrador. En macOS no hay host: usa la carpeta de Descargas de Chrome (`ContaWeb/`).
5. **Distribución:** los paquetes `DescargadorFacturas.zip` y `ContaWebNativeHost-Windows.zip` se descargan desde ContaWeb (`Comunicaciones/public/downloads/`), solo con sesión.

## Cómo está construido

| Pieza | Dónde | Rutas |
|---|---|---|
| Extensión | `Comunicaciones/DescargadorFacturas/` (`manifest.json`, `background.js`, `app.js`, `app.html`) | — |
| Host nativo | `Comunicaciones/DescargadorFacturas/NativeHost/` (`main.go`, instaladores) | — |
| Autorización en ContaWeb | `Comunicaciones/server.js` | `GET /api/extension/authorize`, `GET /api/internal/extension/entitlement` |
| API de licencias (:3002, solo `127.0.0.1`) | `app/Nuevos_Proyectos/LICENSE_API/server.js` (142 líneas) | `POST /v1/extension/exchange`, `POST /v1/extension/validate`, `GET /health` |

## Lo que falta o no está claro

- **P-13:** LICENSE_API guarda tokens y permisos usados **en memoria**: si se reinicia, los usuarios deben autorizar de nuevo, y no admite más de un proceso `[sin verificar]` si importa.
- **P-35:** `CONTAWEB_INTERNAL_URL`, que LICENSE_API exige, no está en `app/.env.example`.
- **P-39:** El README del host dice versión 1.3.0; el `manifest.json` dice 1.3.1.
- **P-23:** Sin pruebas automáticas.

## Ver también

- [herramientas_dian](herramientas_dian.md) — qué se hace después con los archivos descargados
- [integraciones](../02_Arquitectura/integraciones.md) — secretos y variables de la extensión
- [planes_y_suscripciones](planes_y_suscripciones.md) — el módulo `download-facturas`
- [despliegue](../02_Arquitectura/despliegue.md) — LICENSE_API en el servidor
- `app/Nuevos_Proyectos/Comunicaciones/DescargadorFacturas/`
