---
resumen: "Servicios externos y piezas fuera del servidor: DIAN (proveedor tecnológico y nómina electrónica, aún sin conexión real), correo SMTP, Web Push, la extensión de Chrome con su host nativo y licencias, respaldos pg_dump, Cloudflared y GitHub. Con los nombres de sus variables."
tipo: arquitectura
origen: "código de app/ al commit 415e787; app/docs/API-PROVEEDOR-TECNOLOGICO.md y Comunicaciones/README.md como apoyo"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Integraciones

Solo nombres de variables, nunca valores. Todas se leen del `.env` de la raíz de `app/` (ver [despliegue](despliegue.md)). `Financiera/` abrevia `app/Nuevos_Proyectos/Financiera/` y `Comunicaciones/` abrevia `app/Nuevos_Proyectos/Comunicaciones/`.

| Integración | Estado | Dónde | Variables |
|---|---|---|---|
| Facturación electrónica DIAN, vía proveedor tecnológico | **Preparada, sin transmisión real.** Los documentos quedan en estado `READY`; el adaptador de desarrollo no abre conexiones | `Financiera/apps/api/src/modules/operations/technology-provider.ts` (`PendingTechnologyProviderAdapter`, línea 55) | `PROVIDER_ENCRYPTION_KEY` (cifra la clave de API del proveedor guardada en la base) |
| Nómina electrónica DIAN | **Solo contratos:** tipos, interfaz del proveedor y firma del XML, sin implementación | `Financiera/apps/api/src/modules/payroll/epayroll.provider.ts`, `outbox.ts` | — |
| Correo SMTP | Activo si hay credenciales. Bienvenida a clientes y avisos de Identity; formulario de contacto de la landing | `Financiera/apps/api/src/lib/mailer.ts`, `app/server/mailer.js` | `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM`, `MAIL_FROM`, `CONTACT_EMAIL_TO`, `APP_URL` |
| Notificaciones Web Push | Activo si hay claves VAPID; sin ellas, el chat sigue funcionando sin avisos | `Financiera/apps/api/src/modules/notifications/` (Identity) | `PUSH_VAPID_PUBLIC_KEY`, `PUSH_VAPID_PRIVATE_KEY`, `PUSH_VAPID_SUBJECT`, `COMUNICACIONES_PUBLIC_URL` |
| Extensión de Chrome «Descargador de facturas» | Activa. Descarga facturas desde el catálogo de la DIAN (`catalogo-vpfe.dian.gov.co`, y su ambiente de habilitación) usando la sesión que el usuario abrió a mano | `Comunicaciones/DescargadorFacturas/` (Manifest V3, 1.3.1) | — |
| Host nativo de Windows | Activo. La extensión le pasa los archivos por *native messaging* y él los escribe en la carpeta elegida; no envía nada al servidor | `Comunicaciones/DescargadorFacturas/NativeHost/` (Go) | — |
| Licencias de la extensión | Activo. La extensión canjea y valida su licencia en LICENSE_API, que pregunta a Comunicaciones en cada validación | `app/Nuevos_Proyectos/LICENSE_API/server.js`, rutas `/api/extension/*` de Comunicaciones | `LICENSE_GRANT_SECRET`, `LICENSE_SERVICE_SECRET`, `CONTAWEB_INTERNAL_URL` |
| World Office | Sin conexión: Comunicaciones genera una plantilla Excel compatible para cargarla a mano | `Comunicaciones/server.js` (`/api/causacion/generate-carga-wo`) | — |
| Respaldos de la base | Activo. `pg_dump` en formato `custom` a una carpeta local del servidor | `Financiera/apps/api/src/lib/database-backup.ts`, `GET`/`POST /operations/backups` | `PG_DUMP_BIN`, `FINANCIERA_BACKUP_DIR` |
| Automatización (lectura de facturas, consultas en lenguaje natural) | **Puntos de extensión sin proveedor externo:** no se envía información contable a ningún servicio de IA | `/operations/automation/*` | — |
| Cloudflared | Publica los subdominios sin abrir puertos (ver [despliegue](despliegue.md)) | configuración del servidor, no está en el repositorio | — |
| GitHub | El webhook recibe el `push` a `main` y despliega | `app/DCCPWebHookGit/` | `DCCP_WEBHOOK_SECRET`, `DCCP_WEBHOOK_PATH`, `BRANCH`, `DEPLOY_SCRIPT` |

> [!NOTE]
> `CONTAWEB_INTERNAL_URL`, las variables `SMTP_*` y `PUSH_VAPID_*` no están en `app/.env.example`, aunque el código las lee. Va a [pendientes](../08_Estado/pendientes.md).

## Secretos compartidos entre servicios

| Variable | La comparten | Para qué |
|---|---|---|
| `JWT_SECRET` (con `JWT_ISSUER`, `JWT_AUDIENCE`) | Identity, Financiera y Comunicaciones | Firmar y verificar el token de sesión global |
| `IDENTITY_SERVICE_SECRET` | Identity, Financiera y Comunicaciones | Llamadas internas `/api/v1/internal/*` |
| `LICENSE_SERVICE_SECRET`, `LICENSE_GRANT_SECRET` | Comunicaciones y LICENSE_API | Validar licencias de la extensión |
| `TOTP_ENCRYPTION_KEY` | Identity | Cifrar los secretos 2FA. No se cambia mientras haya usuarios con 2FA |

## Ver también

- [vision_general](vision_general.md) — cómo se llaman entre sí los servicios propios
- [facturacion_y_cartera](../05_Modulos/facturacion_y_cartera.md) — el módulo que usa el proveedor tecnológico
- [descargador_facturas](../05_Modulos/descargador_facturas.md) — la extensión y sus licencias
- [despliegue](despliegue.md) — dónde viven el `.env` y los secretos en producción
- `app/.env.example`
