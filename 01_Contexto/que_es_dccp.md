---
resumen: "Qué es la plataforma DCCP: sus productos (Financiera, Comunicaciones, Identity), quién la usa, qué hace, cómo se vende y en qué etapa está."
tipo: contexto
origen: "código de app/ al commit 415e787; app/README.md, READMEs de Financiera y Comunicaciones, app/docs/GESTION_PERMISOS_PLANES_SUPERADMIN.md; guía «Forma de trabajo y aprendizaje» de Alejandro (2026-12-16)"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Qué es DCCP

**DCCP** (`dccpsas.co`) es una plataforma contable en la nube (SaaS) para Colombia, en la línea de Siigo, World Office o Alegra. La usan contadores y las empresas cliente cuya contabilidad llevan. No parte de cero: está en producción y en desarrollo activo.

## Los productos

| Producto | Nombre interno | Para qué sirve |
|---|---|---|
| **Financiera** | «Conta Cloud» (el paquete compartido se llama `@conta-cloud/shared`) | La contabilidad de cada empresa: plan de cuentas, terceros, comprobantes, periodos, reportes, y las operaciones que generan asientos (facturación, cartera, bancos, inventarios, activos fijos, presupuestos, impuestos, nómina) |
| **Comunicaciones** | «ContaWeb» | Herramientas para el contador con archivos de la DIAN y cargas a World Office, la extensión de Chrome que descarga facturas, y el chat y calendario corporativo |
| **Identity** | — | Un solo login para todo (con 2FA), las empresas cliente, sus usuarios, los planes y las suscripciones |
| **Landing** | DCCP Web | El sitio público y su formulario de contacto |

Cómo se conectan en ejecución: [vision_general](../02_Arquitectura/vision_general.md).

## Quién la usa

| Persona | Qué hace en la plataforma |
|---|---|
| Contador o auxiliar de una empresa cliente | Registra comprobantes, facturas, pagos y nómina; cierra meses; saca reportes. Es el usuario principal de Financiera |
| Administrador del cliente (`CLIENT_ADMIN`) | Invita usuarios, decide a qué producto entra cada uno y compra cupos |
| Superadministrador de DCCP | Crea clientes, ajusta planes, permisos y cupos, y entra a cualquier empresa a dar soporte |
| Contador que usa World Office | Usa las herramientas de Comunicaciones para ordenar los archivos de la DIAN y armar cargas a World Office, y la extensión para descargar facturas |

Detalle de roles y permisos: [empresas_y_usuarios](../05_Modulos/empresas_y_usuarios.md).

## Cómo se vende

Por planes con código de dos dígitos (`01` Emprendedor, `02` Profesional, `03` Empresarial en el código). Cada plan trae usuarios incluidos, un precio por usuario extra y la lista de permisos y módulos que habilita. Detalle: [planes_y_suscripciones](../05_Modulos/planes_y_suscripciones.md).

La propuesta comercial vive en un PDF («FUNCIONES SEGUN PAQUETES») que no está en el repositorio (A-06), y menciona un plan Básico que el código no tiene (A-05).

## Qué la diferencia

Lo que se ve en el código: junta en un solo login la contabilidad multiempresa y las herramientas que un contador usa a diario con los archivos de la DIAN y World Office, y separa lo que puede hacer cada usuario por rol y por plan. El argumento comercial no está escrito en el repositorio `[sin verificar]`.

## En qué etapa está

- **En producción:** un servidor en OCI con PM2 y Cloudflared, con los dominios `dccpsas.co`, `login.dccpsas.co`, `financiera.dccpsas.co` y `comunicaciones.dccpsas.co` ([despliegue](../02_Arquitectura/despliegue.md)).
- **En desarrollo activo:** 131 commits desde el 2026-06-26; el último del corte es `415e787` (2026-12-15).
- **Lo grande que falta:** la factura electrónica se arma pero no se transmite a la DIAN (el proveedor tecnológico es un adaptador pendiente), y la nómina nueva no contabiliza. Ver [estado_actual](../08_Estado/estado_actual.md).

## Ver también

- [vision_general](../02_Arquitectura/vision_general.md) — las piezas técnicas y cómo se hablan
- [equipo](equipo.md) — quién es quién en el proyecto
- [restricciones](restricciones.md) — las reglas contables y las condiciones que mandan sobre todo
- [estado_actual](../08_Estado/estado_actual.md) — qué está construido y qué frena hoy
- [glosario](glosario.md) — los términos del negocio y su nombre en el código
- `app/`
