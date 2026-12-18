---
resumen: "Corporate: chat de equipo por espacios de trabajo, con adjuntos, recibos de entrega y lectura y avisos push, y un calendario que hoy guarda sus eventos solo en el navegador."
tipo: modulo
modulo: comunicaciones (corporate)
codigo: ["app/Nuevos_Proyectos/Comunicaciones/server/corporate-chat.js", "app/Nuevos_Proyectos/Comunicaciones/server.js", "app/public/corporate/calendar/"]
origen: "código de app/ al commit 415e787; Comunicaciones/README.md (vigente)"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Corporate (chat y calendario)

En esta nota, `chat.js` es `app/Nuevos_Proyectos/Comunicaciones/server/corporate-chat.js` y `server.js` es `app/Nuevos_Proyectos/Comunicaciones/server.js`.

## Para qué existe

Para que los empleados de una empresa cliente conversen y se organicen dentro de la plataforma, sin salir a otra aplicación. Está incluido en todos los planes desde el 2026-10-30 (D-04).

## Reglas de negocio

1. **Acceso:** sesión global, suscripción activa de Comunicaciones y el módulo `corporate` (`server.js:132`); las páginas `/corporate…` revisan lo mismo (`requireCorporatePage`, `server.js:202-205`).
2. **Espacios de trabajo** (`CorporateWorkspace`) de una organización, con miembros y roles; un usuario no se repite en un espacio (base de datos). Se puede transferir el dueño y borrar el espacio (`chat.js:446-546`).
3. **Los usuarios vienen de Identity:** el chat guarda UUID de usuario y organización, y el directorio se consulta a Identity con `IDENTITY_SERVICE_SECRET` (`chat.js:105`, ruta `/directory`).
4. **Mensajes y adjuntos:** los mensajes van a la base; los adjuntos, a una carpeta del disco (`COMUNICACIONES_CHAT_UPLOAD_DIR`), y el navegador nunca ve la ruta local (`/attachments/:id/download`).
5. **Entregado y leído:** al abrir el chat se marca entregado; al mostrar los mensajes, leído (`CorporateMessageReceipt`, único por mensaje y usuario).
6. **Avisos en vivo y push:** los cambios se avisan por SSE, y Comunicaciones pide a Identity los avisos push de quienes tienen la preferencia activa. Sin claves VAPID el chat funciona igual, sin push.

> [!WARNING]
> **El calendario no guarda nada en el servidor:** `app/public/corporate/calendar/calendar.js` guarda eventos y calendarios en el `localStorage` del navegador (claves `dccp-corporate-calendar-events-v1` y `dccp-corporate-calendars-v1`, líneas 26-27 y 102-103). Los eventos no se comparten entre empleados y se pierden al cambiar de equipo o borrar los datos del navegador. `[sin verificar]` si es a propósito; la revisión de octubre lo marcaba como «próximo sprint».

## Cómo está construido

**Pantallas:** `/corporate`, `/corporate/chat` y `/corporate/calendar` (servidas por Comunicaciones); el calendario se carga embebido desde `app/public/corporate/calendar/` (una carpeta de la landing).

| Método | Ruta (`/api/corporate`) | Qué hace |
|---|---|---|
| GET | `/directory` | Usuarios de la organización (desde Identity) |
| GET, POST | `/workspaces` | Espacios de trabajo |
| GET, POST | `/workspaces/:id/messages` | Mensajes |
| POST | `/workspaces/:id/read` | Marca leídos |
| POST, DELETE, PATCH | `/workspaces/:id/members…`, `/transfer-owner` | Miembros, roles y dueño |
| DELETE | `/workspaces/:id` | Borra el espacio |
| GET | `/attachments/:id/download` | Descarga un adjunto |

Todas piden el módulo `corporate`.

## Lo que falta o no está claro

- **P-11:** El calendario (advertencia de arriba).
- **P-38:** Los adjuntos viven en el disco del servidor: hay que respaldarlos aparte de la base ([despliegue](../02_Arquitectura/despliegue.md)).
- **P-23:** Sin pruebas automáticas.

## Ver también

- [herramientas_dian](herramientas_dian.md) — el otro producto de Comunicaciones
- [empresas_y_usuarios](empresas_y_usuarios.md) — de dónde salen los usuarios del chat
- [integraciones](../02_Arquitectura/integraciones.md) — Web Push y las claves VAPID
- [datos](../02_Arquitectura/datos.md) — las tablas `Corporate*`
- `app/Nuevos_Proyectos/Comunicaciones/server/`
