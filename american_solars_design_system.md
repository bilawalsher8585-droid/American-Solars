---
name: "AMERICAN SOLARS — Precision Solar Design System"
description: "An authoritative, architectural light-and-navy design system combining Apple-level clarity, Tesla-level precision, and JinkoSolar-grade technical storytelling."
---

## Overview

AMERICAN SOLARS is an international solar technology brand rooted in American engineering confidence and global clean-energy ambition. The interface balances crisp, sunlit architectural whites (`#FFFFFF`, `#F4F7FB`) for technical clarity and product storytelling with deep Midnight Navy (`#0A1628`) for cinematic hero statements, flagship hardware showcases, and the corporate footer. American Flag Red (`#B22234`) and Electric Blue (`#1E6BFF`) act as disciplined, high-contrast accents—never overwhelming the engineering focus or turning corporate pages into political ephemera.

- **Brand Personality:** Confident, engineering-led, patriotic yet global, understated luxury.
- **Visual Style:** Architectural Modernism — generous negative space, razor-sharp hairlines, tabular technical metrics, and cinematic full-bleed photography.

## Colors

The palette pairs **Midnight Navy Blue** (`#0A1628`) as the primary anchor with **American Flag Red** (`#B22234`) as the secondary brand accent, **Electric Blue** (`#1E6BFF` / `#0054D7`) for interactive technology highlights, **Metallic Silver** (`#C0C7D1`) for precision hardware trim, and **Pure White** (`#FFFFFF`) for open architectural canvases.

- **Primary (`#0A1628`):** Midnight Navy Blue. Anchors primary actions, headings, and dark architectural bands.
- **Secondary (`#B22234`):** American Flag Red. Reserved for high-intent CTAs, patriotic accents, and key highlights.
- **Tertiary (`#0054D7` / `#1E6BFF`):** Electric Blue. Signals active technical states, solar efficiency data, and interactive links.
- **Metallic Silver (`#C0C7D1`):** Precision hardware borders, technical diagrams, and subtle metallic dividers.

```yaml
colors:
  electric-blue: "#1E6BFF"
  metallic-silver: "#C0C7D1"
  flag-red: "#B22234"
  midnight-navy: "#0A1628"
  pure-white: "#FFFFFF"
  success: "#137333"
  on-success: "#FFFFFF"
  warning: "#B06000"
  on-warning: "#FFFFFF"
  error: "#BA1A1A"
  on-error: "#FFFFFF"
  light:
    primary: "#0A1628"
    on-primary: "#FFFFFF"
    primary-container: "#162642"
    on-primary-container: "#D7E3FC"
    secondary: "#B22234"
    on-secondary: "#FFFFFF"
    secondary-container: "#FFDAD9"
    on-secondary-container: "#680014"
    tertiary: "#0054D7"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#DBE1FF"
    on-tertiary-container: "#001849"
    surface: "#FFFFFF"
    surface-dim: "#EBF0F8"
    surface-bright: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F4F7FB"
    surface-container: "#EBF0F8"
    surface-container-high: "#DFE7F4"
    surface-container-highest: "#D4DFEF"
    on-surface: "#0A1628"
    on-surface-variant: "#454E5E"
    outline: "#757E8E"
    outline-variant: "#D0D7E2"
  dark:
    primary: "#D7E3FC"
    on-primary: "#0A1628"
    primary-container: "#162642"
    on-primary-container: "#D7E3FC"
    secondary: "#FF888B"
    on-secondary: "#400009"
    secondary-container: "#920121"
    on-secondary-container: "#FFDAD9"
    tertiary: "#8AA8FF"
    on-tertiary: "#001849"
    tertiary-container: "#002B75"
    on-tertiary-container: "#DBE1FF"
    surface: "#07111E"
    surface-dim: "#050B14"
    surface-bright: "#192944"
    surface-container-lowest: "#050B14"
    surface-container-low: "#0A1628"
    surface-container: "#101D33"
    surface-container-high: "#192944"
    surface-container-highest: "#233554"
    on-surface: "#F4F7FB"
    on-surface-variant: "#C0C7D1"
    outline: "#8F98A8"
    outline-variant: "#27354D"
```

## Typography

A three-font architectural pairing: **Wix Madefor Display** for geometric, commanding headlines; **Instrument Sans** for clean, high-legibility body copy and navigation; and **Source Code Pro** for model numbers, power ratings, and engineering specifications.

```yaml
typography:
  display-xl:
    fontFamily: "Wix Madefor Display"
    fontSize: 64px
    fontWeight: 700
    lineHeight: 70px
    letterSpacing: -1.5px
  display-xl-mobile:
    fontFamily: "Wix Madefor Display"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.5px
  display-lg:
    fontFamily: "Wix Madefor Display"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 54px
    letterSpacing: -1px
  display-lg-mobile:
    fontFamily: "Wix Madefor Display"
    fontSize: 30px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Wix Madefor Display"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 42px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Wix Madefor Display"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Wix Madefor Display"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-sm:
    fontFamily: "Wix Madefor Display"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Instrument Sans"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0.1px
  body-lg:
    fontFamily: "Instrument Sans"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.5px
  label-md:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.6px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.8px
  mono-md:
    fontFamily: "Source Code Pro"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0.2px
  mono-sm:
    fontFamily: "Source Code Pro"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.3px
```

## Layout & Spacing

The layout uses a **12-column Fixed-Max-Width Grid** (`max-w-7xl`, 1280px) for corporate and technical sections, with full-bleed `100%` edge-to-edge bands for cinematic hero photography and dark-navy product showcases. A strict 8px spacing rhythm ensures every card, specification table, and section aligns cleanly across desktop, tablet, and mobile viewports.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section-sm: 48px
  section-lg: 80px
  page-margin: 24px
```

## Elevation & Depth

Depth is conveyed through **tonal surface layering** (`surface` → `surface-container-low` → `surface-container`) and crisp `1px` `outline-variant` hairlines rather than heavy drop shadows. Interactive product cards elevate subtly on hover with a soft ambient navy shadow (`0 12px 32px rgba(10, 22, 40, 0.08)`).

## Shapes

The shape language is **architectural and restrained**—no bubbly or overly rounded cards. Buttons and technical containers use crisp `4px` to `8px` corners, while full-width media frames use clean `8px` or `12px` radii.

```yaml
rounded:
  none: 0px
  sm: 4px
  DEFAULT: 6px
  md: 8px
  lg: 12px
  full: 9999px
```

## Motion & Micro-interaction

Motion is **cinematic yet disciplined**. Hero flag and landscape parallax elements drift slowly to evoke scale and calm authority; scroll-triggered section reveals decelerate smoothly; interactive buttons and product cards respond within `180ms`. All animations honour `prefers-reduced-motion` and animate only `transform`, `opacity`, and color.

```yaml
motion:
  state-change:
    duration: 180ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-enter:
    duration: 420ms
    delay: 0ms
    timingFunction: cubic-bezier(0.16, 1, 0.3, 1)
  hero-pan:
    duration: 1800ms
    delay: 0ms
    timingFunction: ease-out
```

## Voice & Content Strategy

- **Tone of Voice:** Authoritative, forward-looking, technically precise. Avoids hype or political slogans; speaks with the calm confidence of an engineering leader.
- **Capitalisation:** Display headlines and primary navigation use crisp uppercase (`POWERING A BRIGHTER TOMORROW.`); section subheadings and body copy use sentence case.
- **Action Labels:** Verb-led and specific (`EXPLORE OUR TECHNOLOGY`, `DISCOVER OUR PRODUCTS`, `REQUEST A QUOTE`, `DOWNLOAD DATASHEET`).
- **Numbers & Claims:** All unverified specifications, efficiency figures, or warranty terms are clearly marked as illustrative or placeholder pending verified engineering datasheets. Never fabricate certifications, awards, or facility histories.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
