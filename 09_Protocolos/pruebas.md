---
resumen: "Cómo preparar el entorno local, correr el proyecto o sus pruebas sin tocar app/, y dónde se anota el resultado. Comando: /probar."
tipo: protocolo
origen: "Pedido de Alejandro (2026-12-17); scripts de los package.json de app/ al commit 415e787"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Protocolo: pruebas

Comando: `/probar <qué>`. Ejemplos: `/probar financiera`, `/probar todo`, `/probar la factura de venta`.

> [!NOTE]
> Los comandos concretos, lo que necesita cada proyecto y el resultado de la última corrida viven en `02_Arquitectura/pruebas_y_ejecucion.md`. Este protocolo dice **cómo** se corre, no repite esos comandos.

## Pasos

1. **Leer** `02_Arquitectura/pruebas_y_ejecucion.md` y `02_Arquitectura/entorno_local.md`.
2. **Revisar el entorno** sin cambiar nada: versión de Node, `pnpm`, servicio de PostgreSQL, si existen `node_modules/` y el `.env` local.
3. **Preparar solo lo que falte:**
   - Dependencias desde los lockfiles, sin modificarlos: `npm ci` donde hay `package-lock.json`, `pnpm install --frozen-lockfile` en Financiera. Nunca `npm install` a secas, porque puede reescribir el lockfile de Juan.
   - Bases locales y `.env` local según `entorno_local.md`. El `.env` está ignorado por Git: se crea desde `.env.example` con valores de desarrollo, nunca con secretos de producción.
4. **Correr** lo pedido: las pruebas, el typecheck, el lint o la app.
5. **Comprobar que `app/` quedó limpio:** `git -C app status --short` no debe mostrar cambios. Si aparece alguno, se informa y no se commitea.
6. **Anotar:**
   - En `pruebas_y_ejecucion.md`: fecha, commit, comando, resultado y conteo (pasan, fallan, omitidas).
   - Una fila en `08_Estado/bitacora.md`.
   - Cada falla nueva, en `08_Estado/pendientes.md` con su `P-NN`.
7. **Informar** en el chat qué se corrió, qué pasó y qué falló, con el mensaje de error resumido.

## Reglas

- Se puede instalar lo que pidan los manifiestos del proyecto y las herramientas para correrlo (`pnpm`, por ejemplo). Alejandro lo autorizó el 2026-12-17. Una dependencia **nueva** en un `package.json` de `app/` no: eso es un cambio al código de Juan y se pregunta.
- Nunca contra bases de producción ni con credenciales reales. Solo PostgreSQL local.
- Una prueba que falla no se arregla dentro de este protocolo: se anota y se informa. Arreglarla es otra tarea.
- No se cambia ningún archivo versionado de `app/`. Lo que genera la ejecución (`node_modules/`, `dist/`, `.next/`, clientes de Prisma) ya está ignorado por su `.gitignore`.

## Ver también

- [lista_de_salida](../03_Reglas/lista_de_salida.md) — qué pruebas se corren antes de dar algo por terminado
- [actualizar_documentacion](actualizar_documentacion.md) — el resto de notas que se tocan después de una corrida
- [aprendizaje](aprendizaje.md) — usa la app corriendo para recorrer flujos
