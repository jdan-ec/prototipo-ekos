---
name: "Ekos — Sistema de Diseño"
description: "Sistema de diseño minimalista y editorial para Ekos (Iglesia, familia y hogar), inspirado en la claridad espacial de Apple y Google con la identidad azul marino y dorado cálido de Ekos."
---

## Overview

Ekos es una comunidad cristiana centrada en la iglesia, la familia y el hogar. Su interfaz combina una estética minimalista de alta claridad —inspirada en las páginas editoriales de Apple y la precisión funcional de Google— con la identidad gráfica oficial de Ekos: azul marino profundo, dorado cálido y blanco nítido.

El diseño prioriza el espacio en blanco generoso, la jerarquía tipográfica contundente y el descubrimiento progresivo para que tanto quienes visitan por primera vez como los miembros activos encuentren horarios, eventos, liderazgo y ministerios (Ekos Kids, Ekos Juvenil y Ekos de Pesca) sin fricción.

## Colors

La paleta oficial de Ekos se articula en tres colores base: **Primario (`#0A192F`)** como fondo principal de encabezados, portadas y secciones de alto impacto; **Secundario (`#E4A61D`)** como acento dorado para acciones clave, insignias y detalles interactivos; y **Terciario (`#F8FAFC`)** para alternar secciones luminosas y respirables, evitando que toda la página sea oscura.

- **Brand Navy (`brand-navy`):** `#0A192F` — color primario dominante para fondos principales y navegación.
- **Brand Gold (`brand-gold`):** `#E4A61D` — color secundario para botones destacados, etiquetas y microinteracciones.
- **Brand Light (`brand-light`):** `#F8FAFC` — color terciario para secciones alternas de alto descanso visual y texto sobre fondos oscuros.

```yaml
colors:
  primary: "#0A192F"
  secondary: "#E4A61D"
  tertiary: "#F8FAFC"
  brand-navy: "#0A192F"
  brand-gold: "#E4A61D"
  brand-light: "#F8FAFC"
  light:
    primary: "#0A192F"
    on-primary: "#FFFFFF"
    primary-container: "#D6E3FF"
    on-primary-container: "#0D1C32"
    secondary: "#E4A61D"
    on-secondary: "#0A192F"
    secondary-container: "#FFDEA8"
    on-secondary-container: "#271900"
    tertiary: "#F8FAFC"
    on-tertiary: "#0A192F"
    tertiary-container: "#E2E8F0"
    on-tertiary-container: "#0A192F"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F8FAFC"
    on-background: "#0A192F"
    surface: "#F8FAFC"
    surface-dim: "#E2E8F0"
    surface-bright: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F1F5F9"
    surface-container: "#E2E8F0"
    surface-container-high: "#CBD5E1"
    surface-container-highest: "#94A3B8"
    on-surface: "#0A192F"
    surface-variant: "#E2E8F0"
    on-surface-variant: "#334155"
    outline: "#64748B"
    outline-variant: "#CBD5E1"
    inverse-surface: "#0A192F"
    inverse-on-surface: "#F8FAFC"
    inverse-primary: "#E4A61D"
  dark:
    primary: "#0A192F"
    on-primary: "#F8FAFC"
    primary-container: "#13233B"
    on-primary-container: "#F8FAFC"
    secondary: "#E4A61D"
    on-secondary: "#0A192F"
    secondary-container: "#5E4200"
    on-secondary-container: "#FFDEA8"
    tertiary: "#F8FAFC"
    on-tertiary: "#0A192F"
    tertiary-container: "#192A44"
    on-tertiary-container: "#F8FAFC"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#0A192F"
    on-background: "#E4E2E4"
    surface: "#0D1C32"
    surface-dim: "#0A192F"
    surface-bright: "#233148"
    surface-container-lowest: "#081426"
    surface-container-low: "#13233B"
    surface-container: "#192A44"
    surface-container-high: "#233148"
    surface-container-highest: "#2E3D56"
    on-surface: "#F2F0F2"
    surface-variant: "#39475F"
    on-surface-variant: "#C5C6CD"
    outline: "#8F9097"
    outline-variant: "#39475F"
    inverse-surface: "#FBF9FB"
    inverse-on-surface: "#1B1B1D"
    inverse-primary: "#0A192F"
```

## Typography

La tipografía combina **Plus Jakarta Sans** para titulares y declaraciones de gran formato (con proporciones geométricas limpias y apertura moderna estilo Apple/Google) con **Instrument Sans** para lectura continua, navegación y metadatos. **Red Hat Mono** se reserva para horarios tabulares y fechas precisas. Los íconos utilizan exclusivamente **Material Symbols Outlined** de Google Icons con transiciones sutiles de escala y peso al interactuar.

```yaml
typography:
  display-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 64px
    letterSpacing: -1.2px
  display-lg-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.6px
  display-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 52px
    letterSpacing: -0.8px
  display-md-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.4px
  headline-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 44px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.3px
  headline-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.25px
  title-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.15px
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Instrument Sans"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.3px
  mono-md:
    fontFamily: "Red Hat Mono"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
```

## Layout & Spacing

El sistema utiliza una cuadrícula fluida en dispositivos móviles (`390px`–`767px`) y una cuadrícula centrada de ancho máximo `1200px` en escritorio (`1024px+`), con márgenes laterales generosos y una escala estricta basada en múltiplos de `4px` y `8px`. Las secciones se separan principalmente mediante espacio negativo amplio (`48px`–`96px`) en lugar de líneas divisorias pesadas. En móvil, la navegación superior colapsa en un menú desplegable limpio y las grillas de múltiples columnas pasan a una sola columna con ritmo vertical claro.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  section-lg: 96px
  page-margin: 24px
```

## Elevation & Depth

La jerarquía visual se construye mediante **capas tonales** (`surface` → `surface-container-low` → `surface-container-lowest`) y bordes sutiles de bajo contraste (`outline-variant`), evitando sombras pesadas. Las tarjetas interactivas sobre fondo claro utilizan blanco puro (`#FFFFFF`) sobre superficie clara (`#F8FAFC` / `#F1F5F9`) con una sombra ambiental mínima al pasar el cursor, manteniendo la ligereza característica de Apple y Google.

## Shapes

Las formas equilibran precisión moderna y calidez humana. Botones principales e insignias utilizan bordes tipo píldora (`9999px`) al estilo Apple/Google, mientras que tarjetas de eventos, ministerios y contenedores fotográficos usan esquinas redondeadas amplias (`16px` y `24px`) para suavizar la geometría.

```yaml
rounded:
  sm: 8px
  DEFAULT: 12px
  md: 16px
  lg: 24px
  xl: 32px
  full: 9999px
```

## Motion & Micro-interaction

El movimiento es sereno, preciso y funcional. Los íconos de Google (`Material Symbols Outlined`) responden al hover con una transición suave de escala (`scale(1.08)`) o desplazamiento direccional (`translateX(3px)` en flechas) y cambio de relleno (`FILL 0` a `FILL 1`), siempre respetando `prefers-reduced-motion` y animando únicamente `transform`, `opacity` y `color`.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  icon-hover:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-enter:
    duration: 300ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tono de voz:** Cercano, claro y sereno, en español natural. Evita clichés grandilocuentes o tecnicismos religiosos innecesarios; habla como una familia que te da la bienvenida a casa.
- **Capitalización:** Tipo oración (*sentence case*) en titulares, botones y navegación para mantener un tono humano y moderno.
- **Etiquetas de acción:** Verbos claros orientados al resultado (*Planear tu visita*, *Ver horarios*, *Explorar Ekos Kids*, *Inscribirse al encuentro*).
- **Números y horarios:** Formato tabular claro (`Domingos · 09:00 h`) con tipografía monoespaciada en metadatos clave.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
