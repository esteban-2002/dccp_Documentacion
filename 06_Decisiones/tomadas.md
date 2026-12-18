---
resumen: "Registro de decisiones tomadas (D-01 a D-08): fecha, qué se decidió, quién, la evidencia y dónde quedó. Solo se agregan filas."
tipo: decision
origen: "documentos de app/ juzgados vigentes o históricos en F1 (rutas en cada fila), historial de git, decisiones de Alejandro (2026-12-17)"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Decisiones tomadas

Nota de registro: **solo se agregan filas al final**, con el número siguiente. Una decisión que cambia no se borra: se agrega otra que la reemplaza y dice cuál. Cuando no se sabe la fecha exacta, va «antes de» con el commit o el documento que la evidencia. «Quién» sale del autor del commit o del documento; cuando no consta, lleva `[sin verificar]`.

| ID | Fecha | Decisión | Quién | Evidencia | Dónde quedó |
|---|---|---|---|---|---|
| D-01 | Antes de 2026-09-21 | **Tres bases y un login global.** Cada producto tiene su base con su propio rol (`financiera`, `dccp_identity`, `dccp_comunicaciones`), e Identity es el único login de la plataforma: emite el JWT que aceptan todos. Comunicaciones retiró su login propio (responde 410) | Sergio y Juan `[sin verificar]` | `app/docs/PROPUESTA-UNIFICACION-DB-AUTENTICACION.md` (2026-09-21); commits `209b609` «Separacion db» (2026-08-27) y `12ee087` «Centraliza gestion de usuarios y sincroniza identidades» (2026-09-02) | [vision_general](../02_Arquitectura/vision_general.md), [datos](../02_Arquitectura/datos.md) |
| D-02 | 2026-09-16 | **Nómina como monolito modular con Outbox.** La nómina vive dentro de la API de Financiera, en su propio módulo, y avisa a los demás con eventos en la tabla `OutboxEvent`, en vez de ser un servicio aparte | Juan `[sin verificar]` (autor del commit) | `app/Nuevos_Proyectos/Financiera/docs/payroll-architecture.md`; migración `0025_payroll_hrms_foundation`; commit `d3fbe6a` | [nomina](../05_Modulos/nomina.md) |
| D-03 | 2026-10-06 a 2026-10-30 | **Permisos por plan, versionados.** Cada plan guarda los permisos que habilita y una versión de política (`permissionPolicyVersion`); los planes usan códigos de dos dígitos (`01` a `03`) que la base exige con un `CHECK` | Sergio | `app/docs/REVISION_PERMISOS_PLANES_SUPERADMIN.md`; migraciones `0007` a `0009` de Identity; commits `e365de2` «Permisos por pantalla» (2026-10-06) y `13a286d` (2026-10-30) | [planes_y_suscripciones](../05_Modulos/planes_y_suscripciones.md) |
| D-04 | 2026-10-30 | **Corporate en todos los planes.** El chat y el calendario corporativo vienen incluidos en cualquier plan | Sergio | Commit `13a286d` «fix permisos y comunicaciones»; `app/docs/REVISION_PERMISOS_PLANES_SUPERADMIN.md` | [planes_y_suscripciones](../05_Modulos/planes_y_suscripciones.md), [corporate](../05_Modulos/corporate.md) |
| D-05 | Antes de 2026-09-10 | **La DIAN, a través de un proveedor tecnológico.** La facturación electrónica no se integra directo con la DIAN: pasa por un proveedor tecnológico detrás de un adaptador. Hoy el adaptador es `PendingTechnologyProviderAdapter`, que no transmite | Juan `[sin verificar]` (autor del commit) | `app/docs/API-PROVEEDOR-TECNOLOGICO.md` (2026-09-10); commit `a31b5de` | [facturacion_y_cartera](../05_Modulos/facturacion_y_cartera.md), [integraciones](../02_Arquitectura/integraciones.md) |
| D-06 | 2026-12-07 | **Node 20 en producción.** Se fija Node 20 (`.nvmrc`) y PM2 arranca las apps con el Node activo; los `package.json` piden 20 o superior | Sergio | Commits `fb319f0` «Fix subscription badge and pin Node 20» y `3a80944` «Pin PM2 apps to the active Node runtime» | [stack](../02_Arquitectura/stack.md), [despliegue](../02_Arquitectura/despliegue.md) |
| D-07 | 2026-12-17 | **Las condiciones de Juan.** Alejandro trabaja con una cuenta secundaria (`esteban-2002`), nunca con la personal, y sin ningún rastro de IA en el repositorio | Juan, comunicado por Alejandro | Guía «Contexto de configuración» de Alejandro (v2, 2026-12-17) | [restricciones](../01_Contexto/restricciones.md), [git](../03_Reglas/git.md) |
| D-08 | 2026-12-17 | **Documentación privada, aparte del código.** La documentación vive en el repositorio privado `esteban-2002/dccp_Documentacion` (de Alejandro y Sergio), nunca en `app/`, con commits directos a `main`. Incluye una carpeta de aprendizaje de Alejandro que Sergio puede ver, pero que ningún agente abre salvo con el protocolo de aprendizaje | Alejandro | Ficha de la migración (`Archivo/Migracion/inventario.md`) | [documentacion](../03_Reglas/documentacion.md), [aprendizaje](../09_Protocolos/aprendizaje.md) |

## Ver también

- [abiertas](abiertas.md) — lo que todavía no está decidido
- [bitacora](../08_Estado/bitacora.md) — los hechos con fecha, que no son decisiones
- [equivalencias](../equivalencias.md) — qué documento viejo de `app/` respalda cada decisión
