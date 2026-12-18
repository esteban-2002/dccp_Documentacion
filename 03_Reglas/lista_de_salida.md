---
resumen: "Lo que se comprueba antes de dar algo por terminado: alcance, la forma de una ruta, reglas contables, los comandos reales de revisión y prueba de cada proyecto, que app/ quede limpio y sin rastro de IA, y actualizar la documentación."
tipo: regla
origen: "scripts de los package.json de app/ al commit 415e787; corrida del 2026-12-17; plan_documentacion_inteligente.md F6"
actualizado: 2026-12-18
revisado: 2026-12-18
verificado: false
---

# Lista de salida

Antes de decir «listo», se recorre esta lista. Lo que no se pudo comprobar se dice en la entrega, con el motivo. `Financiera/` abrevia `app/Nuevos_Proyectos/Financiera/`.

## 1. El alcance

- [ ] Se hizo solo lo pedido. Lo que faltaba fuera del pedido quedó avisado, no hecho ([trabajo_con_ia](trabajo_con_ia.md)).
- [ ] Nada de lo hecho decide algo de [abiertas](../06_Decisiones/abiertas.md) sin una respuesta del equipo.

## 2. Si se tocó la API de Financiera

- [ ] La ruta tiene `authenticate`, `requireTenant` y `requirePermission` (o una razón escrita para no tenerlos).
- [ ] **Toda** consulta filtra por `request.tenant.companyId`, y los IDs del cuerpo se comprueban contra la empresa ([aislamiento](aislamiento.md)).
- [ ] El cuerpo y la consulta se validan con Zod; los errores salen con `AppError`, mensaje en español y código propio.
- [ ] Lo que escribe en varias tablas va en una transacción; el dinero se calcula con `Decimal`.
- [ ] Cada escritura deja su `logAudit`.
- [ ] Si hay migración: está en la carpeta de su esquema, corre en una base local y se avisó al equipo.
- Detalle de cada punto: [invariantes](invariantes.md).

## 3. Si toca una regla contable

- [ ] No rompe ninguna de las 7 reglas de [restricciones](../01_Contexto/restricciones.md), o lo dice en la entrega.
- [ ] Hay una prueba que la cubre, o se dice que falta.

## 4. Los comandos

Desde la carpeta de cada proyecto, con Git Bash en Windows. Se corre lo del proyecto que se tocó:

| Proyecto | Comando | Debe dar |
|---|---|---|
| Financiera (`Financiera/`) | `pnpm typecheck` | Sin errores |
| | `pnpm lint` | 0 errores y no más de los 21 avisos de hoy |
| | `pnpm --filter @conta-cloud/api exec vitest run tests/operations.calculations.test.ts tests/payroll.outbox.test.ts tests/plan-permissions.test.ts tests/reports.pdf.test.ts tests/technology-provider.test.ts` (las que no usan base) | 51 de 54 pasan; las 3 que fallan son las de P-19. Ninguna falla nueva |
| | `pnpm test` (incluye `accounting.test.ts`) | Solo contra una base local desechable. Hoy `accounting.test.ts` está rota (P-22: 2 de 69 pasan); mientras siga así, no sirve para comprobar un cambio |
| | `npm_config_script_shell="C:\Program Files\Git\bin\bash.exe" pnpm build`, si se tocó la web o el build | Compila. Después: restaurar `apps/web/next-env.d.ts` |
| Comunicaciones (`app/Nuevos_Proyectos/Comunicaciones/`) | `npm run check` | Sin errores |
| API de licencias (`app/Nuevos_Proyectos/LICENSE_API/`) | `npm run check` | Sin errores |
| Landing (`app/`) | `npm run check` | Sin errores |
| Cambio visible en pantalla | Abrir la app y probar el flujo a mano | Funciona; si no se pudo abrir, se dice |

Comandos completos y el último resultado: [pruebas_y_ejecucion](../02_Arquitectura/pruebas_y_ejecucion.md). Procedimiento: [pruebas](../09_Protocolos/pruebas.md) (`/probar`).

## 5. `app/` limpio y sin rastro de IA

- [ ] `git -C app status --short` muestra solo los archivos del cambio. Si `next build` tocó `next-env.d.ts`: `git -C app checkout -- Nuevos_Proyectos/Financiera/apps/web/next-env.d.ts`.
- [ ] Ningún archivo de IA ni de esta documentación dentro de `app/`.
- [ ] Ningún secreto ni valor de `.env` en el cambio.
- [ ] Si hubo commit: en una rama (no en `main`), con el correo de `esteban-2002` (`git -C app log -1 --format='%ae'`) y sin marcas de IA en el mensaje. Los hooks lo frenan, pero se mira igual ([git](git.md)).

## 6. La documentación

- [ ] Si cambió código, una decisión o el estado: `/actualizar-docs` ([actualizar_documentacion](../09_Protocolos/actualizar_documentacion.md)).

## 7. La entrega

Qué archivos se tocaron, qué hace cada pieza, qué decisión técnica hay, qué se corrió y con qué resultado, y qué quedó sin comprobar.

## Ver también

- [invariantes](invariantes.md) — lo que revisa el punto 2
- [pruebas_y_ejecucion](../02_Arquitectura/pruebas_y_ejecucion.md) — los comandos y su último resultado
- [git](git.md) — lo que revisa el punto 5
- [actualizar_documentacion](../09_Protocolos/actualizar_documentacion.md) — el punto 6
- `app/Nuevos_Proyectos/Financiera/package.json`
