---
resumen: "Lo que falta, por tipo y numerado (P-01 a P-40): errores y riesgos vistos en el código, huecos en las pruebas, lo que falta construir, deuda técnica y de operación, y lo que espera comprobarse corriendo la app."
tipo: estado
corte: "2026-12-17 · app 415e787"
origen: "Archivo/Migracion/inventario.md (F1, F4, F5); notas de 05_Modulos/ y 03_Reglas/; código de app/ al commit 415e787"
actualizado: 2026-12-18
revisado: 2026-12-18
verificado: false
---

# Pendientes

Nota de estado: cuando un pendiente se resuelve, su fila se borra y queda el hecho en la [bitacora](bitacora.md). El número `P-NN` no se reutiliza. Las preguntas que necesitan una decisión del equipo no van aquí, sino en [abiertas](../06_Decisiones/abiertas.md). Nada de esto se arregla sin un pedido ([trabajo_con_ia](../03_Reglas/trabajo_con_ia.md)).

`F/` abrevia `app/Nuevos_Proyectos/Financiera/apps/api/src/` y `C/` abrevia `app/Nuevos_Proyectos/Comunicaciones/`.

## Errores y riesgos vistos en el código

| ID | Qué | Dónde | Nota |
|---|---|---|---|
| **P-01** | **Urgente, antes del 2027-01-01.** El consecutivo se reinicia cada año, pero el número de comprobante es único por empresa y tipo **sin año**: en 2027 ningún comprobante nuevo de un tipo usado en 2026 podría guardarse. **Comprobado en local el 2026-12-18** en comprobantes (409 en cada intento); las otras 6 rutas que numeran, sin probar corriendo | `F/modules/journal-entries/journal-entries.routes.ts:349-370`; `masivos.routes.ts:361,414`; `operations.routes.ts:202,245,260,302,311`; `@@unique([companyId, type, number])` | [comprobantes](../05_Modulos/comprobantes.md) |
| P-02 | La auditoría se escribe fuera de la transacción; si falla, solo queda un mensaje en la consola | `F/lib/audit.ts:46` | [invariantes](../03_Reglas/invariantes.md) |
| P-04 | Editar una cuenta no revisa si tiene movimientos: se puede cambiar su código o volverla de agrupación | `F/modules/accounts/accounts.routes.ts:194-300` | [plan_de_cuentas](../05_Modulos/plan_de_cuentas.md) |
| P-05 | El DV que llega en la petición no se compara con el calculado | `F/modules/third-parties/third-parties.routes.ts` | [terceros](../05_Modulos/terceros.md) |
| P-07 | Anular una factura no revisa si su periodo está cerrado ni si tiene pagos aplicados. `[sin verificar]` corriendo | `F/modules/operations/operations.routes.ts:410-421` | [facturacion_y_cartera](../05_Modulos/facturacion_y_cartera.md) |
| P-08 | El estado de cuenta de un tercero no pide ningún permiso: lo ve cualquier miembro de la empresa | `F/modules/operations/operations.routes.ts:429` | [facturacion_y_cartera](../05_Modulos/facturacion_y_cartera.md) |
| P-09 | La carga masiva deja cargar comprobantes con solo `assets.write`. `[sin verificar]` corriendo | `F/modules/masivos/masivos.routes.ts` | [carga_masiva](../05_Modulos/carga_masiva.md) |
| P-11 | El calendario de Corporate guarda los eventos en el navegador (`localStorage`): no se comparten ni sobreviven a otro equipo | `app/public/corporate/calendar/calendar.js:26-27,102-103` | [corporate](../05_Modulos/corporate.md) |
| P-12 | Las subidas de Comunicaciones (`multer`) no tienen límite de tamaño | `C/server.js:62` | [herramientas_dian](../05_Modulos/herramientas_dian.md) |
| P-13 | LICENSE_API guarda tokens en memoria: un reinicio obliga a autorizar de nuevo y no admite más de un proceso | `app/Nuevos_Proyectos/LICENSE_API/` | [descargador_facturas](../05_Modulos/descargador_facturas.md) |
| P-17 | La API de Financiera no comprueba el emisor ni la audiencia del JWT; `JWT_ISSUER` y `JWT_AUDIENCE` existen sin uso. Comunicaciones sí los comprueba | `F/config/env.ts:47-48`, `F/middlewares/auth.middleware.ts:63` | [invariantes](../03_Reglas/invariantes.md) |
| P-20 | Cada ejecución de una herramienta DIAN se guarda con la primera empresa del usuario, no con la activa. `[sin verificar]` corriendo | `C/server.js:215` | [aislamiento](../03_Reglas/aislamiento.md) |
| P-21 | Unas 900 líneas del login y la administración viejos siguen en `server.js`: llaman a `readDB()`, que ya no existe, y repiten rutas. No se ejecutan, pero confunden | `C/server.js`, líneas ≈300 a ≈1230 | [herramientas_dian](../05_Modulos/herramientas_dian.md) |
| P-40 | El superadministrador no puede crear comprobantes en la empresa de un cliente: existe solo en Identity y no en `financiera.users`, y `createdByUserId` es una llave foránea (responde 400 «existen dependencias»). Comprobado en local el 2026-12-18 con el administrador que crea la semilla de Identity; `[sin verificar]` si en producción está sincronizado | `F/modules/journal-entries/journal-entries.routes.ts:372-386`; `JournalEntry.createdByUser` | [aislamiento](../03_Reglas/aislamiento.md) |

## Huecos en las pruebas

| ID | Qué | Nota |
|---|---|---|
| P-03 | Ninguna prueba edita ni borra un comprobante asentado, ni cruza el cambio de año | [comprobantes](../05_Modulos/comprobantes.md) |
| P-18 | Ninguna prueba pide, desde la empresa propia, un registro de otra empresa por su id | [aislamiento](../03_Reglas/aislamiento.md) |
| P-19 | 3 pruebas de `plan-permissions.test.ts` fallan porque son anteriores a que Corporate entrara a todos los planes (2026-10-30): esperan un permiso menos | [pruebas_y_ejecucion](../02_Arquitectura/pruebas_y_ejecucion.md) |
| P-22 | `accounting.test.ts` está rota: **corrida en local el 2026-12-18, pasan 2, fallan 42 y se omiten 25 de 69**. Registro y login usan `/api/v1/auth`, que `buildApp()` de Financiera ya no monta (responde 404), y todo lo demás depende de esa sesión. Su limpieza final usa `SET session_replication_role`, que el rol de la app no puede usar: no borra nada (y, con un rol administrador, borraría todas las empresas salvo dos NIT) | [pruebas_y_ejecucion](../02_Arquitectura/pruebas_y_ejecucion.md) |
| P-23 | Sin pruebas: bancos, carga masiva, impuestos, presupuestos, Comunicaciones entera, LICENSE_API, la landing y la web. Ninguna prueba revisa que una escritura deje su auditoría | [restricciones](../01_Contexto/restricciones.md) |

## Lo que falta construir

| ID | Qué | Nota |
|---|---|---|
| P-10 | La nómina nueva no contabiliza (nadie procesa el Outbox) ni calcula los aportes de ley; la nómina electrónica no está implementada | [nomina](../05_Modulos/nomina.md) |
| P-24 | La factura electrónica no se transmite a la DIAN: el proveedor tecnológico es un adaptador pendiente | [facturacion_y_cartera](../05_Modulos/facturacion_y_cartera.md) |
| P-25 | No hay cierre anual (traslado de resultados); el tipo `CIERRE` existe, pero nada lo genera `[sin verificar]` | [periodos](../05_Modulos/periodos.md) |
| P-26 | La depreciación de activos no corre sola cada mes | [activos_fijos](../05_Modulos/activos_fijos.md) |
| P-27 | No se puede editar ni borrar un presupuesto o un centro de costo | [presupuestos](../05_Modulos/presupuestos.md) |
| P-28 | No hay pasarela de pago: comprar licencias o cambiar de plan no cobra `[sin verificar]` | [planes_y_suscripciones](../05_Modulos/planes_y_suscripciones.md) |
| P-29 | No hay presentación electrónica de declaraciones ni formatos oficiales de exógena | [impuestos](../05_Modulos/impuestos.md) |

## Deuda técnica

| ID | Qué | Nota |
|---|---|---|
| P-06 | La tabla de retenciones y la UVT de 2026 están escritas en el código: hay que cambiarlas cada año | [conceptos_y_retenciones](../05_Modulos/conceptos_y_retenciones.md) |
| P-14 | Dos carteras por edades con fuentes distintas (facturas y comprobantes) que pueden no coincidir | [tesoreria](../05_Modulos/tesoreria.md) |
| P-15 | Los permisos `concepts.read` y `concepts.write` están en el catálogo y las plantillas, pero ninguna ruta los revisa | [conceptos_y_retenciones](../05_Modulos/conceptos_y_retenciones.md) |
| P-16 | Las rutas de miembros y suscripción de `/companies` en Financiera solo las usan las pruebas (ligado a A-02) | [empresas_y_usuarios](../05_Modulos/empresas_y_usuarios.md) |
| P-30 | Operaciones, reportes, nómina, inventarios y activos calculan dinero con números de JavaScript y redondeo a centavos, no con `Decimal` | [restricciones](../01_Contexto/restricciones.md), regla 4 |
| P-31 | La base no hace cumplir ninguna regla contable (una sola restricción `CHECK` en todo el proyecto) | [datos](../02_Arquitectura/datos.md) |
| P-32 | El build de la API usa `mkdir -p` y `cp -R`, que no corren con el shell por defecto de Windows | [pruebas_y_ejecucion](../02_Arquitectura/pruebas_y_ejecucion.md) |
| P-33 | `next build` y `next dev` reescriben `apps/web/next-env.d.ts`, que está versionado | [pruebas_y_ejecucion](../02_Arquitectura/pruebas_y_ejecucion.md) |
| P-34 | `npm run dev` de Comunicaciones usa `nodemon`, que no está en sus dependencias | [pruebas_y_ejecucion](../02_Arquitectura/pruebas_y_ejecucion.md) |
| P-35 | `.env.example` no trae `CONTAWEB_INTERNAL_URL`, `SMTP_*` ni `PUSH_VAPID_*`, y nombra las contraseñas de los roles distinto de como las pide `create-postgres-dbs.sh` | [entorno_local](../02_Arquitectura/entorno_local.md) |
| P-36 | `pnpm lint` da 21 avisos (dependencias de hooks de React, `<img>` sin optimizar) | [pruebas_y_ejecucion](../02_Arquitectura/pruebas_y_ejecucion.md) |
| P-37 | Tesorería expone dos rutas de exportación por reporte que hacen lo mismo | [tesoreria](../05_Modulos/tesoreria.md) |

## Operación y documentos de `app/`

| ID | Qué | Nota |
|---|---|---|
| P-38 | Los adjuntos del chat viven en el disco del servidor: hay que respaldarlos aparte de la base | [corporate](../05_Modulos/corporate.md), [despliegue](../02_Arquitectura/despliegue.md) |
| P-39 | De los 19 documentos de `app/`, 10 están desactualizados en parte y 1 obsoleto (por ejemplo, el README de Financiera dice Next.js 14 y usa 15.5; el del host nativo dice extensión 1.3.0 y es 1.3.1). Son de Juan: no se corrigen sin pedirlo | [equivalencias](../equivalencias.md) |

## Lo que espera correr la app

Las bases locales existen desde el 2026-12-18 y ya se comprobaron P-01, P-22, A-09 y P-40. Falta comprobar corriendo ([pruebas](../09_Protocolos/pruebas.md)): P-07, P-09, P-20, las otras 6 rutas de P-01 y si el usuario demo de la semilla (`prisma/seed.ts`) puede entrar, ya que se crea solo en la base `financiera` y el login vive en Identity.

Para ver todas las marcas `[sin verificar]`: `grep -rn "\[sin verificar\]" --include=*.md . | grep -v Archivo/`.

## Ver también

- [estado_actual](estado_actual.md) — el resumen por módulo que cita estos números
- [abiertas](../06_Decisiones/abiertas.md) — lo que necesita una decisión, no un arreglo
- [restricciones](../01_Contexto/restricciones.md) — las reglas contables que varios de estos rompen
- [pruebas](../09_Protocolos/pruebas.md) — cómo se corre lo que falta comprobar
- [bitacora](bitacora.md) — adónde va un pendiente cuando se resuelve
