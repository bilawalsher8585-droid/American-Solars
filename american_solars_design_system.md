---
name: "AMERICAN SOLARS — Precision Solar Design System"
description: "An authoritative, high-contrast international solar technology design system pairing Midnight Navy Blue, Pure White, Technology Blue, and American Red."
---

## Overview

**AMERICAN SOLARS** embodies the visual authority of an established international solar technology manufacturer—combining precision engineering clarity, architectural restraint, and confident American-inspired corporate identity. The interface balances deep Midnight Navy (`#071B35`) flagship hero and engineering sections with crisp Pure White (`#FFFFFF`) technical documentation, product catalogues, and verification surfaces.

- **Brand Personality:** Premium, Innovative, Powerful, Reliable, Modern, International.
- **Target Audience:** Utility-scale EPCs, commercial developers, residential homeowners, agricultural operators, and field installers verifying product authenticity.
- **Design Style:** Corporate Modernism with high-contrast typographic hierarchy, hairline technical grids, and controlled motion.

## Colors

The palette preserves the exact **AMERICAN SOLARS** brand colors: **Midnight Navy Blue** (`#071B35`) as the primary structural anchor, **Pure White** (`#FFFFFF`) for clean technical surfaces, **American Red** (`#D62828`) for high-priority accents and flag-inspired details, **Technology Blue** (`#168BFF`) for interactive technical highlights and data visualization, and **Metallic Silver** (`#C7D0DA`) for precision borders and anodized-frame metallic cues.

- **Primary (`#071B35`):** Deep Midnight Navy used for primary buttons, sticky scrolled navigation, flagship dark sections, and high-contrast typography on light surfaces.
- **Technology Blue (`#168BFF`) & Deep Tech Blue (`#005EB2`):** Used for interactive technology diagrams, active states, and technical callouts. Use `#005EB2` (`tech-blue-dark`) when pairing with white text to maintain WCAG AA contrast.
- **American Red (`#D62828`):** Reserved for strategic flag-inspired accents, critical alerts, and primary conversion highlights.
- **Metallic Silver (`#C7D0DA`):** Used for structural hairline dividers, table rules, and subtle technical framing.

```yaml
colors:
  primary: "#071B35"
  on-primary: "#FFFFFF"
  primary-container: "#1F314C"
  on-primary-container: "#D5E3FF"
  midnight-navy: "#071B35"
  pure-white: "#FFFFFF"
  american-red: "#D62828"
  on-american-red: "#FFFFFF"
  technology-blue: "#168BFF"
  on-technology-blue: "#071B35"
  tech-blue-dark: "#005EB2"
  on-tech-blue-dark: "#FFFFFF"
  metallic-silver: "#C7D0DA"
  on-metallic-silver: "#071B35"
  surface: "#FFFFFF"
  on-surface: "#071B35"
  surface-container-low: "#F5F8FC"
  surface-container: "#EFF2F7"
  surface-container-high: "#E1E6EE"
  on-surface-variant: "#3F4850"
  dark-surface: "#071B35"
  on-dark-surface: "#FFFFFF"
  dark-surface-container: "#0E2544"
  on-dark-surface-variant: "#C7D0DA"
  outline: "#6F7881"
  outline-variant: "#C7D0DA"
  success: "#0F7B48"
  on-success: "#FFFFFF"
  success-container: "#E6F4EC"
  on-success-container: "#094D2C"
  warning: "#B45309"
  on-warning: "#FFFFFF"
  error: "#D62828"
  on-error: "#FFFFFF"
```

## Typography

**Mona Sans** drives display headlines and technical section titles with engineered geometric authority. **Commissioner** provides high-legibility humanist sans-serif body copy across datasheets, solution pages, and mobile verification screens. **Source Code Pro** renders serial numbers, model codes, wattage ratings, and electrical telemetry with `tabular-nums`.

```yaml
typography:
  display-xl:
    fontFamily: "Mona Sans"
    fontSize: 64px
    fontWeight: 700
    lineHeight: 70px
    letterSpacing: -1.2px
  display-xl-mobile:
    fontFamily: "Mona Sans"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.5px
  display-lg:
    fontFamily: "Mona Sans"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 54px
    letterSpacing: -0.8px
  display-lg-mobile:
    fontFamily: "Mona Sans"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.4px
  headline-lg:
    fontFamily: "Mona Sans"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 42px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Mona Sans"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.3px
  headline-md:
    fontFamily: "Mona Sans"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.2px
  title-lg:
    fontFamily: "Mona Sans"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.1px
  title-md:
    fontFamily: "Mona Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Commissioner"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Commissioner"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Commissioner"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Mona Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.3px
  label-sm:
    fontFamily: "Mona Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.6px
  mono-md:
    fontFamily: "Source Code Pro"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0.2px
```

## Layout & Spacing

The desktop experience uses a **12-column Fixed-Max-Width Grid** (`max-w-7xl`, 1280px container) with `24px` gutters and generous `80px–96px` vertical section rhythm. Mobile viewports (`390px`) collapse to a single-column fluid grid with `16px` horizontal page margins and touch-friendly `44px+` interactive targets.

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

Hierarchy is established primarily through **tonal surface contrast** (alternating `#FFFFFF`, `#F5F8FC`, and `#071B35` full-width bands) and **1px hairline structural borders** (`#C7D0DA` on light, `#1F314C` on dark), rather than heavy drop shadows. Elevated overlays and sticky scrolled headers use crisp `1px` borders with subtle tinted ambient shadows.

## Shapes

Architectural precision calls for **tight, disciplined corner radii**—avoiding overly soft, bubbly cards. Primary buttons and product cards use `4px` to `8px` corners; status badges and pill filters use `9999px` only when indicating compact tags.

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

Motion is crisp, purposeful, and engineered—never bouncy or decorative. Interactive state transitions resolve in `150ms` with `ease-out`; scroll-triggered reveals and tab panels enter smoothly in `300ms`. All motion honors `prefers-reduced-motion` and animates only `transform`, `opacity`, and `color`.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 300ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of Voice:** Authoritative, technical, transparent, and future-focused. Avoid hype or unverified claims; lead with verifiable engineering metrics and clear architectural benefits.
- **Capitalisation:** Headline display titles use uppercase or title case; navigation links use crisp uppercase tracking (`HOME`, `PRODUCTS`, `VERIFY PRODUCT`); body copy and buttons use clear sentence or title case.
- **Terminology:** Use *Solar Module* or *Solar Panel* consistently, *N-Type TOPCon*, *Serial Number (`AS-XXXXXX`)*, and *Product Verification*.
- **Numbers & Units:** Always format wattage (`630W`), efficiency (`25.5%`), voltage (`1500V DC`), and serial numbers (`AS-000001`) with `tabular-nums` and exact units.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
