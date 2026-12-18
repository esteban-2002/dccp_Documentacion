---
resumen: "Periodos contables mensuales de cada empresa: cómo se generan, qué exige el cierre (sin borradores), qué bloquea un periodo cerrado y quién puede reabrirlo."
tipo: modulo
modulo: periods
codigo: ["app/Nuevos_Proyectos/Financiera/apps/api/src/modules/periods/periods.routes.ts", "app/Nuevos_Proyectos/Financiera/apps/api/src/lib/periods.ts", "app/Nuevos_Proyectos/Financiera/apps/web/src/app/periods/"]
origen: "código de app/ al commit 415e787; Financiera/docs/accounting-rules.md §4 como pista"
actualizado: 2026-12-18
revisado: 2026-12-18
verificado: false
---

# Periodos

En esta nota, `routes.ts` es `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/periods/periods.routes.ts` y `test` es `Financiera/apps/api/tests/accounting.test.ts`.

## Para qué existe

La contabilidad se lleva por meses. Cerrar un mes congela lo registrado: ya no se puede cambiar, y los informes de ese mes no se mueven después de entregados. Lo usa el contador al terminar cada mes.

## Reglas de negocio

1. **Doce periodos mensuales por año fiscal.** Al consultar la lista se crean los meses que falten del año fiscal de la empresa (`ensureCompanyPeriods`, `lib/periods.ts:12`, llamado en `routes.ts:18-59`). `POST /generate-year` crea los de otro año sin duplicar. Un periodo es único por empresa, año y mes (base de datos).
2. **No se cierra con borradores:** si el mes tiene comprobantes en `DRAFT`, el cierre falla hasta asentarlos o borrarlos — `routes.ts:111-122`.
3. **Un periodo cerrado bloquea** crear, asentar, editar, anular y borrar comprobantes de ese mes ([comprobantes](comprobantes.md), regla 6). Prueba `test:800`.
4. **Cerrar** pide `periods.close` y guarda quién y cuándo (`closedAt`, `closedByUserId`). Prueba `test:785`.
5. **Reabrir solo pueden los roles `OWNER` o `ADMIN`**, comprobando el rol dentro de la ruta, no un permiso — `routes.ts:156-166`. Queda en auditoría como `REOPEN_PERIOD`. Prueba `test:824`.

> [!WARNING]
> Las empresas nuevas crean a su administrador con el rol `CLIENT_ADMIN` (`modules/auth/global-auth.routes.ts:307`, `modules/internal/internal.routes.ts:102`), que la regla 5 no incluye. Por eso un administrador de cliente no puede reabrir un periodo: comprobado en local el 2026-12-18, responde 403. Solo lo reabre el superadministrador, que entra como `OWNER` (`middlewares/tenant.middleware.ts:90`). Ver A-09 en [abiertas](../06_Decisiones/abiertas.md).

## Cómo está construido

**Pantalla:** `/periods` (`Financiera/apps/web/src/app/periods/page.tsx`): lista los meses con su estado y los botones de cerrar y reabrir.

| Método | Ruta (`/api/v1/periods`) | Qué hace | Permiso |
|---|---|---|---|
| GET | `/` | Lista los periodos y completa los meses que falten | `reports.read` |
| POST | `/generate-year` | Crea los 12 meses de un año | `periods.close` |
| POST | `/:id/close` | Cierra el mes | `periods.close` |
| POST | `/:id/reopen` | Reabre el mes | rol `OWNER` o `ADMIN` |

## Lo que falta o no está claro

- A-09: quién puede reabrir con los roles actuales.
- **P-25:** No hay cierre anual (traslado de resultados) en este módulo. Existe el tipo de comprobante `CIERRE`, que los reportes separan junto con `APERTURA` (`reports.routes.ts:572`), pero no se encontró ningún proceso que lo genere: se haría a mano `[sin verificar]`.

## Ver también

- [comprobantes](comprobantes.md) — todo lo que un periodo cerrado bloquea
- [reportes](reportes.md) — los informes que se apoyan en meses cerrados
- [invariantes](../03_Reglas/invariantes.md) — cómo se revisan roles y permisos
- [empresas_y_usuarios](empresas_y_usuarios.md) — qué rol recibe cada usuario
- `app/Nuevos_Proyectos/Financiera/apps/api/src/modules/periods/`
