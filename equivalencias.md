---
resumen: "Dónde quedó cada documento viejo de app/ (19 documentos, con lo que sigue valiendo y lo que no), las guías de Alejandro, los nombres viejos del proyecto, las contradicciones del inventario y qué es cada identificador (D-NN, A-NN, P-NN)."
tipo: indice
origen: "Archivo/Migracion/inventario.md (veredictos de F1 contra el commit 415e787 y contradicciones); notas escritas en F3 a F6"
actualizado: 2026-12-18
revisado: 2026-12-18
verificado: false
---

# Equivalencias

Los documentos viejos **no se movieron**: son de Juan y siguen en `app/` con su ruta (las rutas de abajo son relativas a `app/`). Esta tabla dice qué nota recoge lo que sigue valiendo de cada uno y qué ya no vale. Si un documento viejo y una nota no coinciden, manda la nota, que se contrastó con el código; y si la nota y el código no coinciden, manda el código.

## Documentos anteriores

Veredicto contra el código al commit `415e787`. ⚠ = trae datos que no se copian.

| Documento | Fecha | Veredicto | Lo vigente está en | Lo que ya no vale |
|---|---|---|---|---|
| `README.md` | 2026-10-06 | Parcial | [despliegue](02_Arquitectura/despliegue.md), [pruebas_y_ejecucion](02_Arquitectura/pruebas_y_ejecucion.md), [vision_general](02_Arquitectura/vision_general.md) (la landing) | Dice que PM2 levanta dos apps: son siete |
| `INSTALACION_LINUX_OCI.md` ⚠ | 2026-09-10 | Parcial | [despliegue](02_Arquitectura/despliegue.md) | Una sola base `dccp_db` con `dccp_user` (hoy son tres con roles); `db:init` no crea la tabla, solo verifica la conexión. Trae un correo personal en un ejemplo |
| `DCCPWebHookGit/README.md` | 2026-09-10 | Parcial | [despliegue](02_Arquitectura/despliegue.md) | No dice que `deploy.sh` hace `git clean -fd` ni que no compila Financiera (A-03) |
| `docs/API-PROVEEDOR-TECNOLOGICO.md` | 2026-09-10 | Vigente | [facturacion_y_cartera](05_Modulos/facturacion_y_cartera.md), [integraciones](02_Arquitectura/integraciones.md), D-05 | — |
| `docs/GESTION_PERMISOS_PLANES_SUPERADMIN.md` | 2026-10-30 | Histórico | [planes_y_suscripciones](05_Modulos/planes_y_suscripciones.md), D-03 | Es la propuesta; la reemplaza `REVISION_…`. Usa códigos de plan viejos (`PLAN_EMPRENDEDOR`). Su matriz de planes sale de un PDF que no está en el repositorio (A-06) |
| `docs/PROPUESTA-UNIFICACION-DB-AUTENTICACION.md` | 2026-09-21 | Histórico | [vision_general](02_Arquitectura/vision_general.md), [datos](02_Arquitectura/datos.md), D-01 | §8 (ninguna base de dominio guarda contraseñas) no se cumplió: A-02 |
| `docs/REVISION_PERMISOS_PLANES_SUPERADMIN.md` | 2026-10-30 | Vigente | [planes_y_suscripciones](05_Modulos/planes_y_suscripciones.md), D-03, D-04 | §9: el chat ya no usa datos de demostración y el calendario ya existe ([corporate](05_Modulos/corporate.md)) |
| `docs/SETUP-POSTGRES-OCI.md` | 2026-09-21 | Vigente | [despliegue](02_Arquitectura/despliegue.md), [entorno_local](02_Arquitectura/entorno_local.md), [vision_general](02_Arquitectura/vision_general.md) | El paso 7 tiene un párrafo metido en medio de la lista. Dice que no hay credenciales demo (contradicción 5) |
| `outputs/plantilla-carga-contable/GUIA_CARGA_CONTABLE_PLANO.md` | 2026-09-16 | Vigente | [carga_masiva](05_Modulos/carga_masiva.md) | — |
| `Nuevos_Proyectos/Financiera/README.md` ⚠ | 2026-11-06 | Parcial | [stack](02_Arquitectura/stack.md), [vision_general](02_Arquitectura/vision_general.md), [pruebas_y_ejecucion](02_Arquitectura/pruebas_y_ejecucion.md) | Next.js 14 (es 15.5), un solo `prisma/schema.prisma` (son dos), 8 módulos (son 18). Trae las credenciales demo de la semilla |
| `Nuevos_Proyectos/Financiera/docs/accounting-rules.md` | 2026-08-26 | Parcial | [restricciones](01_Contexto/restricciones.md), [comprobantes](05_Modulos/comprobantes.md), [plan_de_cuentas](05_Modulos/plan_de_cuentas.md), [periodos](05_Modulos/periodos.md) | §3 (un asentado no se edita ni se borra) no lo cumple el código: A-01 |
| `Nuevos_Proyectos/Financiera/docs/api.md` | 2026-08-28 | Parcial | La tabla de endpoints de cada nota de `05_Modulos/`; [mapa_codigo](02_Arquitectura/mapa_codigo.md) | `POST /companies` no existe; no menciona la cookie `token`; cubre unos 25 de los ≈230 endpoints |
| `Nuevos_Proyectos/Financiera/docs/architecture.md` | 2026-09-16 | Parcial | [aislamiento](03_Reglas/aislamiento.md), [invariantes](03_Reglas/invariantes.md) | 5 roles (son 8) y 10 permisos (son 35) |
| `Nuevos_Proyectos/Financiera/docs/database.md` | 2026-12-04 | Parcial | [datos](02_Arquitectura/datos.md) | Cubre 11 de los 49 modelos de `financiera` |
| `Nuevos_Proyectos/Financiera/docs/payroll-architecture.md` | 2026-09-16 | Vigente | [nomina](05_Modulos/nomina.md), D-02 | No menciona la nómina de `/operations` (A-04) |
| `Nuevos_Proyectos/Financiera/docs/roadmap.md` | 2026-08-26 | Obsoleto | Lo que sigue faltando, en [pendientes](08_Estado/pendientes.md) (P-24) | Marca como pendientes las fases 2 a 6, que ya están construidas en buena parte. Sus menciones de PEPS y MT940 quedaron como pistas en [inventarios](05_Modulos/inventarios.md) y [bancos](05_Modulos/bancos.md) |
| `Nuevos_Proyectos/Comunicaciones/README.md` | 2026-12-04 | Vigente | [herramientas_dian](05_Modulos/herramientas_dian.md), [descargador_facturas](05_Modulos/descargador_facturas.md), [corporate](05_Modulos/corporate.md), [integraciones](02_Arquitectura/integraciones.md) | — |
| `Nuevos_Proyectos/Comunicaciones/DEPLOY_LINUX.md` | 2026-11-11 | Parcial | [despliegue](02_Arquitectura/despliegue.md), [descargador_facturas](05_Modulos/descargador_facturas.md) | Dice 4 apps (son 7); las secciones 7 y 8 están repetidas |
| `Nuevos_Proyectos/Comunicaciones/DescargadorFacturas/NativeHost/README.txt` | 2026-11-11 | Parcial | [descargador_facturas](05_Modulos/descargador_facturas.md) | Dice extensión 1.3.0; es 1.3.1 |

Resumen: 6 vigentes, 10 parciales, 1 obsoleto y 2 históricos. Corregirlos es cosa de Juan (P-39).

## Fuentes fuera de `app/`

| Fuente | Dónde quedó |
|---|---|
| Guía «Proyecto Juan - Forma de trabajo y aprendizaje» de Alejandro (2026-12-16) | Las 7 reglas contables en [restricciones](01_Contexto/restricciones.md); [trabajo_con_ia](03_Reglas/trabajo_con_ia.md); el protocolo de [aprendizaje](09_Protocolos/aprendizaje.md) |
| Guía «Proyecto Juan - Contexto de configuración» de Alejandro (v2, 2026-12-17) | [git](03_Reglas/git.md), [entorno_local](02_Arquitectura/entorno_local.md), D-07 |
| Plan «Documentación eficiente para agentes de IA» (`plan_documentacion_inteligente.md`) | [documentacion](03_Reglas/documentacion.md), [actualizar_documentacion](09_Protocolos/actualizar_documentacion.md); al terminar se copia a `Archivo/Migracion/` |

## Nombres viejos

| En commits o documentos viejos | Hoy |
|---|---|
| «Unificación», `UNIFICACION` | Comunicaciones (renombrado el 2026-08-26) |
| «Conta Cloud», `@conta-cloud/*` | Financiera |
| «ContaWeb» | Comunicaciones |
| `PLAN_EMPRENDEDOR` y demás códigos de texto | Planes `01`, `02`, `03` |
| `dccp_db`, `dccp_user` | Las bases `financiera`, `dccp_identity` y `dccp_comunicaciones`, cada una con su rol |
| `/journal-entries/new` | Redirige a `/journal-entries/new_v1`, que es la pantalla vigente |

## Contradicciones del inventario

| # en `Archivo/Migracion/inventario.md` | Tema | Quedó |
|---|---|---|
| 1 | Comprobantes asentados | A-01 |
| 2 | `passwordHash` en `financiera.users` | A-02 |
| 3 | El webhook no compila Financiera | A-03 |
| 4 | Dos nóminas | A-04 |
| 5 | Credenciales demo de la semilla | Por comprobar corriendo la app ([pendientes](08_Estado/pendientes.md)) |
| 6 a 11 | Roles, `POST /companies`, base única, apps de PM2, roadmap, chat de demostración | Documentos viejos: las notas dicen lo que hace el código |

## Identificadores

| Identificador | Qué es | Dónde vive | Hoy |
|---|---|---|---|
| `D-NN` | Decisión tomada | [tomadas](06_Decisiones/tomadas.md) | D-01 a D-08 |
| `A-NN` | Pregunta abierta; un agente no la resuelve | [abiertas](06_Decisiones/abiertas.md). Al responderse sale de ahí y entra a `tomadas` con un `D-NN` | A-01 a A-10 |
| `P-NN` | Pendiente: error, hueco de pruebas, falta construir o deuda | [pendientes](08_Estado/pendientes.md). Al resolverse sale de ahí y deja una fila en la [bitacora](08_Estado/bitacora.md) | P-01 a P-40 |

- Los números no se reutilizan. Si un identificador no está en su nota, ya se cerró: búscalo en `tomadas` o en la `bitacora`.
- Para ver dónde se cita uno: `grep -rn "P-07" --include=*.md .`
- No hay riesgos (`R-NN`) ni tickets todavía. Cuando exista el tablero de Notion o Trello, sus identificadores irán en `08_Estado/trabajo.md`.

## Ver también

- [README](README.md) — el índice de todas las notas
- [documentacion](03_Reglas/documentacion.md) — por qué los documentos viejos no se movieron y cómo se usan los identificadores
- [pendientes](08_Estado/pendientes.md) — P-39, los documentos de `app/` desactualizados
- `app/docs/`
