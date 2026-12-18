---
resumen: "El sistema visual de la web de Financiera: colores y variables CSS, tipografía, clases propias, el marco de la app (barra lateral, barra superior, ventanas), los componentes compartidos, el tema claro y oscuro, montos e impresión. Comunicaciones tiene su propia hoja de estilos."
tipo: diseno
origen: "código de app/ al commit 415e787: Financiera/apps/web/src/app/globals.css, tailwind.config.js, components/layout/, components/ui/, lib/theme-context.tsx, lib/utils.ts"
actualizado: 2026-12-17
revisado: 2026-12-17
verificado: false
---

# Sistema visual

No hay una guía de diseño escrita: esto es lo que el código hace. `web/` abrevia `app/Nuevos_Proyectos/Financiera/apps/web/src/`. Para una pantalla nueva, se copia la estructura de una vecina que ya use `ModuleHeader` y `app-card` (por ejemplo `web/app/periods/page.tsx`).

## Principios que se ven en el código

- **Tailwind primero.** Las pantallas se arman con clases de Tailwind; las clases propias de `globals.css` son pocas y cubren lo repetido (cabecera de módulo, tarjeta, tabla, campo).
- **Claro y sobrio:** fondo gris azulado, superficies blancas, azul como color de acción y una barra lateral azul noche.
- **Denso, para trabajo contable:** letra base de 14 px y tablas de 12 px.

## Colores

| Uso | Valor | Dónde |
|---|---|---|
| Fondo de la app | `#f4f7fb` (`--background`) | `web/app/globals.css:11-20` |
| Texto | `#172033` (`--foreground`, `--ink`) | ídem |
| Texto secundario | `#667085` (`--muted`) | ídem |
| Bordes | `#e5eaf1` (`--line`) | ídem |
| Superficies | `#ffffff` (`--surface`) | ídem |
| Barra lateral | `#0d1728`, cabecera `#0a1322` | `components/layout/Sidebar.tsx:86-87` |
| Acción, enlaces, foco | la escala `blue` de Tailwind (`blue-600` en botones) | en las pantallas |
| Grises | la escala `slate` de Tailwind | en las pantallas |

> [!NOTE]
> `tailwind.config.js` define una paleta `brand` (50 a 950) y `globals.css` una variable `--brand: #2563eb`, pero **ninguna pantalla las usa**: hay 0 usos de `brand-*`, frente a unos 930 de `blue-*` y 2.450 de `slate-*`. El azul real es el `blue` de Tailwind.

## Tipografía

`Inter` con la pila del sistema como respaldo, 14 px, un leve espaciado negativo (`globals.css:22-28`). Títulos de módulo entre 1,35 y 1,75 rem, peso 750. Etiquetas pequeñas en mayúsculas con espaciado amplio (`module-eyebrow`, encabezados de tabla).

## Clases propias (`web/app/globals.css`)

| Clase | Para qué |
|---|---|
| `.input` | Campo de formulario: borde, esquinas de 12 px, foco azul |
| `.app-shell`, `.app-main` | El marco y el área de contenido (con un leve degradado azul arriba a la derecha) |
| `.module-header`, `.module-eyebrow`, `.module-title`, `.module-title-icon`, `.module-description`, `.module-actions` | La cabecera de cada módulo |
| `.module-tabs`, `.module-tab`, `.module-tab-active` | Pestañas de un módulo |
| `.module-toolbar` | Barra de filtros y acciones |
| `.app-card`, `.app-card-interactive` | Tarjeta blanca con borde y esquinas de 16 px |
| `.module-table` | Tabla densa con encabezado gris en mayúsculas |
| `.app-eyebrow` | Etiqueta pequeña genérica |
| `.no-print`, `.print-only`, `.print-page-break` | Impresión de comprobantes y reportes |

## El marco de la app

`components/layout/AppLayout.tsx` envuelve toda pantalla autenticada: redirige a `/login` sin sesión y al portal al superadministrador sin empresa.

| Pieza | Archivo | Qué hace |
|---|---|---|
| Barra lateral | `components/layout/Sidebar.tsx` | Menú de Financiera (Inicio, Contabilidad, Masivos, Terceros, Facturación y cartera, Centro operativo, Reportes, Tesorería, Periodos, Planes y licencia, Auditoría) y, según permisos, Usuarios y Configuración. El superadministrador ve su propio menú. Se contrae, con descripciones emergentes, y en pantallas pequeñas es un cajón |
| Barra superior | `components/layout/Navbar.tsx` | Nombre, NIT y año fiscal de la empresa activa; el título del comprobante que se está creando; el menú del usuario (perfil, salir) y, para el superadministrador, el aviso de que está dando soporte a una empresa |
| Ventanas | `components/layout/AppWindows.tsx` | Pestañas de pantallas abiertas, como en un programa de escritorio. Se guardan en `localStorage` por empresa (`conta-cloud:windows:<empresa>`) |
| Cabecera de módulo | `components/layout/ModuleChrome.tsx` | `ModuleHeader` (ícono, etiqueta, título, descripción, acciones, pestañas), `ModuleTabs` y `ModuleToolbar` |

`/users` se muestra sin el marco: es una pantalla del portal, no de Financiera.

## Componentes compartidos

| Componente | Archivo | Uso |
|---|---|---|
| `ModuleHeader` | `components/layout/ModuleChrome.tsx` | 11 pantallas |
| `Modal` | `components/ui/Modal.tsx` | 2 archivos; muchas pantallas arman su propio diálogo |
| `AccountCombobox` | `components/AccountCombobox.tsx` | Buscar y elegir una cuenta del PUC |
| `ColombiaLocationFields` | `components/ColombiaLocationFields.tsx` | Departamento y municipio |
| Formularios de comprobante | `components/journal-entries/` | `NewJournalEntryForm`, `VoucherEntryForm`, `SalesInvoiceForm`, `OperationalPaymentVoucherForm` ([comprobantes](../05_Modulos/comprobantes.md)) |

- **Íconos:** `lucide-react`, uno por entrada de menú y por cabecera de módulo.
- **Clases:** se combinan con `cn()` (`web/lib/utils.ts`).
- **Montos:** `formatCurrency` (`web/lib/utils.ts`) en pesos colombianos con formato `es-CO`, sin decimales si no hacen falta. Se usa en 18 archivos; otros 25 lugares formatean a mano con `toLocaleString('es-CO')`.

## Tema claro y oscuro

- `web/lib/theme-context.tsx` guarda la preferencia (`system`, `light`, `dark`) en `localStorage` (`dccp-theme`) y pone la clase `dark` y `data-theme` en `<html>`. Tailwind usa `darkMode: 'class'`.
- El selector (`ThemeToggle`) solo aparece en las páginas públicas: la entrada (`web/app/page.tsx`), el login, el portal y la aceptación de invitaciones. Esas páginas se diseñaron oscuras y `globals.css:207-256` les da una versión clara.
- **Las pantallas contables son solo claras:** únicamente 3 archivos usan variantes `dark:`.

## Comunicaciones

Tiene su propia interfaz sin framework: `app/Nuevos_Proyectos/Comunicaciones/public/index.html`, `styles.css` y `app.js`. El calendario de Corporate vive en `app/public/corporate/calendar/` y tiene modo oscuro propio ([corporate](../05_Modulos/corporate.md)). No comparte clases ni componentes con Financiera.

## Ver también

- [convenciones](../03_Reglas/convenciones.md) — nombres de componentes y alias `@/`
- [mapa_codigo](../02_Arquitectura/mapa_codigo.md) — qué pantalla está en qué carpeta
- [comprobantes](../05_Modulos/comprobantes.md) — los formularios más complejos de la web
- [stack](../02_Arquitectura/stack.md) — versiones de Next.js, React y Tailwind
- `app/Nuevos_Proyectos/Financiera/apps/web/src/components/layout/`
