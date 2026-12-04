---
name: "Terracotta Notebook"
description: "Warm lab-notebook design system for a second-year Engineering Physics student portfolio and technical blog, pairing crisp technical framing with editorial readability."
---

## Overview

Terracotta Notebook is a light-mode editorial and technical design system built for a second-year Engineering Physics student's portfolio and blog. It balances the curiosity of a personal lab notebook with the clarity co-op recruiters and engineering peers need when scanning projects, coursework builds, and technical essays. Rather than dark-mode clichés, it uses warm drafting-paper surfaces, terracotta ink accents, olive lab-tag highlights, and sharp 2px structural frames softened by pill-shaped topic filters.

## Colors

The palette pairs warm paper surfaces (`#FFF8F5` and `#FCF2EB`) with deep terracotta (`#9B2F00` / `#C2410C`) for primary actions and olive green (`#456818`) for secondary lab and topic tags. Dark ink (`#1F1B17`) ensures comfortable long-form reading across essays and derivations.

- **Primary:** Terracotta ink for primary buttons, active links, and key highlights.
- **Secondary:** Olive green for topic tags, lab status indicators, and subtle category accents.
- **Surface & Containers:** Layered warm paper tones (`surface`, `surface-container-low`, `surface-container`, `surface-container-lowest`) that separate sections without heavy borders or drop shadows.

```yaml
colors:
  light:
    primary: "#9B2F00"
    on-primary: "#FFFFFF"
    primary-container: "#C2410C"
    on-primary-container: "#FFECE7"
    secondary: "#456818"
    on-secondary: "#FFFFFF"
    secondary-container: "#C2ED8D"
    on-secondary-container: "#496D1C"
    tertiary: "#0051AF"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#0069DE"
    on-tertiary-container: "#ECF0FF"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FFF8F5"
    on-background: "#1F1B17"
    surface: "#FFF8F5"
    surface-dim: "#E2D8D2"
    surface-bright: "#FFF8F5"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#FCF2EB"
    surface-container: "#F6ECE6"
    surface-container-high: "#F0E6E0"
    surface-container-highest: "#EAE1DA"
    on-surface: "#1F1B17"
    surface-variant: "#FFDBD0"
    on-surface-variant: "#59413A"
    outline: "#8D7168"
    outline-variant: "#E1BFB5"
    inverse-surface: "#342F2B"
    inverse-on-surface: "#F9EFE8"
    inverse-primary: "#FFB59D"
  dark:
    primary: "#FFB59D"
    on-primary: "#5D1800"
    primary-container: "#C2410C"
    on-primary-container: "#FFECE7"
    secondary: "#A9D477"
    on-secondary: "#1E3700"
    secondary-container: "#305201"
    on-secondary-container: "#9CC56A"
    tertiary: "#ADC6FF"
    on-tertiary: "#002E69"
    tertiary-container: "#0069DE"
    on-tertiary-container: "#ECF0FF"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#17130F"
    on-background: "#EAE1DA"
    surface: "#17130F"
    surface-dim: "#17130F"
    surface-bright: "#3E3834"
    surface-container-lowest: "#110D0A"
    surface-container-low: "#1F1B17"
    surface-container: "#231F1B"
    surface-container-high: "#2E2925"
    surface-container-highest: "#393430"
    on-surface: "#EAE1DA"
    surface-variant: "#59413A"
    on-surface-variant: "#E1BFB5"
    outline: "#A88A81"
    outline-variant: "#59413A"
    inverse-surface: "#EAE1DA"
    inverse-on-surface: "#342F2B"
    inverse-primary: "#AC3400"
```

## Typography

**Space Grotesk** gives display titles and section headings a geometric, engineering-drafting character. **Inter** handles body prose, project summaries, and navigation labels for effortless legibility. **IBM Plex Mono** formats dates, reading times, course codes, and technical stack tags. Every level above `32px` defines a `-mobile` counterpart.

```yaml
typography:
  display-lg:
    fontFamily: "Space Grotesk"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 54px
    letterSpacing: -1px
  display-lg-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Space Grotesk"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 42px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Space Grotesk"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.25px
  title-lg:
    fontFamily: "Space Grotesk"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0.2px
  mono-sm:
    fontFamily: "IBM Plex Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0.3px
```

## Layout & Spacing

Desktop layouts use a centered max-width container (`1152px`) with `24px`–`32px` page padding and generous `48px`–`64px` vertical rhythm between sections. Mobile collapses multi-column project grids into a single column with `16px`–`20px` horizontal margins. An `8px` base unit governs all component spacing.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 56px
  page-margin: 32px
```

## Elevation & Depth

Visual hierarchy relies on **tonal surface layering** and **1px hairline rules** (`outline-variant`), never heavy drop shadows or frosted glass. Cards sit on `surface-container-lowest` (`#FFFFFF`) or `surface-container-low` (`#FCF2EB`) with a crisp `1px` border and subtle hover border emphasis.

## Shapes

Cards, media frames, and input fields use sharp **2px** technical corners (`sm: 2px`, `DEFAULT: 2px`) reminiscent of drafting sheets and lab plots, contrasted with **9999px** pill shapes (`full`) for topic filter chips and status tags.

```yaml
rounded:
  sm: 2px
  DEFAULT: 2px
  md: 4px
  lg: 6px
  full: 9999px
```

## Motion & Micro-interaction

Motion is crisp and understated. Button and chip state changes resolve in `120ms`, while hover transitions on project cards and article rows settle smoothly in `200ms`. No decorative looping animations.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Curious, grounded, and technically honest. Write as a second-year Engineering Physics student sharing what they built, what broke in the lab, and what math clicked—never claiming professional research or inflated corporate buzzwords.
- **Capitalisation:** Sentence case for headings, buttons, and filter chips (`Read build log`, `View all notes`); title case only for proper course or project titles.
- **Terminology:** Use `Projects` for hardware/software/coursework builds and `Blog` (or `Notes`) for articles on physics, math, and engineering.
- **Numbers & dates:** Use ISO-style or clean month-year dates (`Nov 2026`, `6 min read`) with `tabular-nums`.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Searchbar** → `@components/searchbar.html` — `searchbar-standard`, `searchbar-with-suggestions`
