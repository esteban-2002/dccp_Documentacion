---
resumen: "Bitácora: un hecho por fila, con fecha y commit. Los hitos del historial de app/ desde el 2026-06-26 y, al final, la migración de esta documentación. Solo se agregan filas."
tipo: estado
corte: "2026-12-17 · app 415e787"
origen: "historial de git de app/ (git log) y de dccp_Documentacion; trabajo del 2026-12-17"
actualizado: 2026-12-18
revisado: 2026-12-17
verificado: false
---

# Bitácora

Nota de registro: **solo se agregan filas al final**, en orden de fecha. Una fila no se corrige: si algo estaba mal, se agrega otra que lo dice. Van los hechos (un commit importante, una migración, un despliegue, una corrida de pruebas, un pendiente resuelto); las decisiones van a [tomadas](../06_Decisiones/tomadas.md).

Los hitos de `app/` antes del 2026-12-17 salen del historial de git: son una selección, no los 131 commits. Repositorio: **app** = `contadordccp-ctrl/dccp_WebApp`; **docs** = `esteban-2002/dccp_Documentacion`.

| Fecha | Repositorio | Commit | Hecho |
|---|---|---|---|
| 2026-06-26 | app | `88edb1c` | Primer commit («Refactor Inicial»): la landing DCCP Web |
| 2026-06-27 | app | `b9b018e` | Webhook de despliegue desde GitHub |
| 2026-07-20 | app | `989ae9a` | Entra la carpeta `Nuevos_Proyectos/` |
| 2026-08-01 | app | `0dbe187`, `e2c2484` | Descargador ZIP y límite de usuarios por licencia |
| 2026-08-03 | app | `363ab6a` | Autenticación segura y paso a PostgreSQL de las herramientas (entonces «Unificación») |
| 2026-08-22 | app | `6ec6d27` | Chat corporativo (Corporate) |
| 2026-08-26 | app | `1bd500a`, `02c14df`, `069e2d0` | «Unificación» pasa a llamarse Comunicaciones; Financiera (Conta Cloud) entra a PM2 sin Docker; todo pasa a módulos ES |
| 2026-08-27 | app | `209b609` | Separación de las bases (D-01) |
| 2026-08-28 | app | `20d1d12` | Módulos, periodos y navegación contable de Financiera |
| 2026-09-02 | app | `12ee087`, `2c53f6b`, `6613689` | Gestión de usuarios centralizada en Identity; reportes en Excel y PDF; IVA y validación de cuentas por cobrar |
| 2026-09-10 | app | `a31b5de` | Adaptador del proveedor tecnológico de facturación electrónica (D-05) |
| 2026-09-14 | app | `fc75dfe` | Soporte del superadministrador en las empresas y protección de los comprobantes de pagos |
| 2026-09-16 | app | `d3fbe6a`, `ec0ded1` | Nómina nueva con Outbox (D-02) |
| 2026-09-19 | app | `17201ce` | Las APIs de producción pasan por el dominio del login |
| 2026-09-21 | app | `da8d335` | Variables de entorno centralizadas en la raíz |
| 2026-10-06 | app | `e365de2` | Permisos por pantalla y por plan (D-03) |
| 2026-10-30 | app | `13a286d` | Corporate en todos los planes (D-04) |
| 2026-11-06 | app | `b4d4402` | Actualización en tiempo real (SSE) |
| 2026-11-10 | app | `5ec53d2` | Extensión de Chrome 1.2.1 |
| 2026-12-03 | app | `8adf424` | Calendario integrado a Corporate |
| 2026-12-04 | app | `37d6c2d` | Más tipos de comprobante y nuevo formulario de factura |
| 2026-12-07 | app | `fb319f0`, `3a80944` | Node 20 fijado en producción (D-06) |
| 2026-12-07 | app | `cf8e779`, `dbb43af` | Factura de venta y factura de compra desde el formulario de comprobante |
| 2026-12-09 | app | `47529b7` | Sistema de ventanas en la web |
| 2026-12-15 | app | `415e787` | Último commit del corte de esta documentación |
| 2026-12-17 | — | — | Alejandro entra al proyecto con la cuenta `esteban-2002`: llave SSH, identidad por carpeta y hooks en su PC |
| 2026-12-17 | docs | `89aefcd` a `13eb5bc` | Migración de la documentación, F0 a F2: ficha, inventario de código y documentos, esqueleto |
| 2026-12-17 | docs | `c38fa1f` | F3: routers, índice, protocolos con comando y carpeta de aprendizaje |
| 2026-12-17 | docs | `ae383fb` | F4: las 8 notas de arquitectura |
| 2026-12-17 | — | — | Primera corrida en el PC de Alejandro: instalación, typecheck y lint bien; 51 de 54 pruebas sin base pasan; `accounting.test.ts` y la app sin ejecutar por falta de bases locales |
| 2026-12-17 | docs | `28d1374`, `2582ae7`, `16b77da` | F5: las 20 notas de módulo |
| 2026-12-17 | docs | — | F6: contexto, reglas, diseño, decisiones y estado (16 notas) |
| 2026-12-18 | docs | — | F6 aprobada por Alejandro. F8: `equivalencias.md`, el destino de los 19 documentos viejos de `app/` y de cada identificador |
| 2026-12-18 | — | — | Bases locales creadas en el PC de Alejandro (tres bases, cinco roles) y las 50 migraciones aplicadas; superadministrador de prueba sembrado en Identity |
| 2026-12-18 | — | — | `accounting.test.ts` corrida por primera vez contra la base local: 2 pasan, 42 fallan, 25 se omiten (P-22) |
| 2026-12-18 | — | — | Con las APIs corriendo en local se comprobaron P-01 (409 en cada comprobante de 2027), A-09 (`CLIENT_ADMIN` recibe 403 al reabrir) y P-40 (el superadministrador no crea comprobantes) |
| 2026-12-18 | docs | — | F9: verificación de la documentación (49 notas sin fallas de formato ni enlaces; muestreo 10 de 10; prueba de recorrido corregida para la versión de Node) |
| 2026-12-18 | docs | — | **Migración de la documentación terminada** (F0 a F10, con F7 adaptada a no escribir en `app/`): 59 archivos: 49 notas, router, índice, `CLAUDE.md`, 2 plantillas y 5 archivos de la carpeta de aprendizaje; 3 protocolos con comando. El plan quedó en `Archivo/Migracion/` |

## Ver también

- [estado_actual](estado_actual.md) — cómo quedó todo después de estos hechos
- [tomadas](../06_Decisiones/tomadas.md) — las decisiones que citan estas filas
- [pendientes](pendientes.md) — un pendiente resuelto deja aquí su fila
