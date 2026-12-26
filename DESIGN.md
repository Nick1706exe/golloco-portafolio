---
name: "Golloco — Editorial Gallery System"
description: "Gallery-grade dark-mode editorial design system in deep obsidian-plum surfaces and luminous violet accents for Golloco (Artista Gráfico & Director Visual)."
---

## Overview

Golloco's visual system translates the tactile authority of a contemporary dark-room exhibition and curated art monograph into a responsive digital showcase. **Dark mode is the default active theme across all screens**, pairing deep obsidian-plum surfaces (`#141219`) with luminous violet (`#D2BBFF`) and orchid-purple (`#FBABFF`) accents, monumental display typography (`Syne`), clean body copy (`Lato`), and technical monospace tags (`Spline Sans Mono`). Every element is grounded by crisp 1px tonal rules, generous editorial breathing room, and disciplined hierarchy so photography, packaging, and vertical 9:16 reels remain the undisputed focal point.

## Colors

The palette uses deep obsidian-plum neutrals (`#141219`) instead of pure black to prevent text halation, punctuated by luminous violet and orchid-purple accents for interactive states, badges, active indicators, and highlights.

- **Primary (Luminous Violet):** Anchors primary headlines, high-contrast buttons, and active carousel indicators on dark surfaces.
- **Secondary (Orchid Purple):** Signals creative disciplines, hover highlights, live score pills, and interactive links without competing with client photography.
- **Surface Hierarchy:** Steps outward from `surface` (`#141219`) through `surface-container-low` (`#1D1A22`) and `surface-container` (`#211E26`) to frame photography, carousels, and 9:16 device stages cleanly.

```yaml
colors:
  light:
    primary: "#6E38CE"
    on-primary: "#FFFFFF"
    primary-container: "#8855E9"
    on-primary-container: "#FFFBFF"
    secondary: "#A200BA"
    on-secondary: "#FFFFFF"
    secondary-container: "#EA57FF"
    on-secondary-container: "#580066"
    tertiary: "#7D5400"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#9D6A00"
    on-tertiary-container: "#FFFBFF"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FDF7FF"
    on-background: "#1D1A22"
    surface: "#FDF7FF"
    surface-dim: "#DED8E2"
    surface-bright: "#FDF7FF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F8F1FC"
    surface-container: "#F2ECF6"
    surface-container-high: "#ECE6F0"
    surface-container-highest: "#E6E0EB"
    on-surface: "#1D1A22"
    surface-variant: "#E8DFF3"
    on-surface-variant: "#4A4454"
    outline: "#7B7485"
    outline-variant: "#CCC3D6"
    inverse-surface: "#322F37"
    inverse-on-surface: "#F5EEF9"
    inverse-primary: "#D2BBFF"
  dark:
    primary: "#D2BBFF"
    on-primary: "#3F008E"
    primary-container: "#A476FF"
    on-primary-container: "#2D0069"
    secondary: "#FBABFF"
    on-secondary: "#580065"
    secondary-container: "#AE05C6"
    on-secondary-container: "#FFD8FD"
    tertiary: "#FFBA47"
    on-tertiary: "#442C00"
    tertiary-container: "#C1850E"
    on-tertiary-container: "#311E00"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#141219"
    on-background: "#E6E0EB"
    surface: "#141219"
    surface-dim: "#141219"
    surface-bright: "#3B3840"
    surface-container-lowest: "#0F0D14"
    surface-container-low: "#1D1A22"
    surface-container: "#211E26"
    surface-container-high: "#2B2930"
    surface-container-highest: "#36333B"
    on-surface: "#E6E0EB"
    surface-variant: "#4A4454"
    on-surface-variant: "#CCC3D6"
    outline: "#958D9F"
    outline-variant: "#4A4454"
    inverse-surface: "#E6E0EB"
    inverse-on-surface: "#322F37"
    inverse-primary: "#713BD0"
```

## Typography

A high-contrast editorial pairing balances artistic authority with effortless Spanish legibility. **Syne** commands attention on monumental titles, brand monographs, and section headers; **Lato** delivers clean, warm readability for project narratives and bullet lists; **Spline Sans Mono** anchors technical tags, discipline chips, and live score readouts.

```yaml
typography:
  display-lg:
    fontFamily: "Syne"
    fontSize: 72px
    fontWeight: 800
    lineHeight: 76px
    letterSpacing: -1.5px
  display-lg-mobile:
    fontFamily: "Syne"
    fontSize: 32px
    fontWeight: 800
    lineHeight: 36px
    letterSpacing: -0.75px
  display-md:
    fontFamily: "Syne"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 62px
    letterSpacing: -1px
  display-md-mobile:
    fontFamily: "Syne"
    fontSize: 30px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Syne"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 46px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Syne"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Syne"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  title-lg:
    fontFamily: "Syne"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Lato"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Lato"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Lato"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Lato"
    fontSize: 15px
    fontWeight: 700
    lineHeight: 20px
    letterSpacing: 0.25px
  label-md:
    fontFamily: "Spline Sans Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0.5px
  label-sm:
    fontFamily: "Spline Sans Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.75px
```

## Layout & Spacing

Desktop screens target a `1440px` canvas with a centered `max-w-[1320px]` editorial grid (12 columns, `24px` gutters, `48px` horizontal page padding on desktop, `20px` on mobile). Project monographs follow a sticky left metadata column (4–5 columns) paired with a scrolling right media carousel (7–8 columns), separated by `64px` vertical section rhythm and crisp `1px` horizontal rules.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 48px
```

## Elevation & Depth

Depth is achieved through **Tonal Layering** and **Crisp 1px Hairline Outlines** (`outline-variant`), never heavy drop shadows or glowing blurs. Carousel stages, 9:16 phone frames, and contact cards sit on `surface-container-low` or `surface-container` with `1px` borders, reserving subtle lift only for interactive hover states and sticky navigation.

## Shapes

Crisp gallery geometry balances precision with approachability: `4px` (`sm`) for technical tags and inline badges, `8px` (`DEFAULT`) for buttons and media frames, `12px` (`md`) for project showcase containers, `16px` (`lg`) for 9:16 smartphone stages, and `9999px` (`full`) for discipline chips and carousel pagination dots.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  full: 9999px
```

## Motion & Micro-interaction

Motion is tactile and immediate. Interactive buttons and discipline chips respond within `120ms` on hover and press, carousel slides snap smoothly via native CSS `scroll-snap-type: x mandatory`, and the landing page transitions out with a deliberate `450ms` opacity fade before navigating to the portfolio. Respect `prefers-reduced-motion` across all transitions.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 280ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  page-exit:
    duration: 450ms
    delay: 0ms
    timingFunction: cubic-bezier(0.4, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Confident, direct, and authorial in Spanish—speaking as a working art director and graphic artist without agency buzzwords.
- **Capitalisation:** Title case for brand names and section titles (`Proyectos Seleccionados`, `Golloco Tattoo`), sentence case for descriptions, bullets, and CTAs.
- **Terminology:** Preserve exact brand spellings (`Golloco`, `Apptito`, `QATRO 20`, `Ethlox`, `TikTok & AI Content`, `Animación & Speed Drawing`, `Golloco Tattoo`) and exact local media filenames.
- **Button and action labels:** Action-oriented Spanish phrases (`Continuar al Perfil`, `WhatsApp: 321 964 3621`, `Enviar Correo`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Carousel** → `@components/carousel.html` — `carousel-default`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
