---
name: "Dar Al-Asala — Design System"
description: "Editorial Algerian heritage boutique design system pairing Cool Pearl surfaces, Deep Teal primary, and Warm Amber accents with Amiri and IBM Plex Sans Arabic typography."
---

## Overview

**Dar Al-Asala (دار الأصالة)** is an editorial, minimalist-sharp e-commerce design system crafted for modern Algerian traditional fashion. Built for mobile-first right-to-left (`dir="rtl"`) Arabic shopping experiences, it balances cultural prestige with effortless direct-to-door ordering (Cash on Delivery across 58 Wilayas).

The aesthetic avoids cluttered discount banners and loud timers, relying instead on generous Cool Pearl breathing room, high-contrast Amiri display typography, crisp `8px` (`rounded-md`) framing, and borderless tonal blocks.

## Colors

The palette anchors on **Deep Teal** (`#003441` / `#0F4C5C`) for authoritative actions and **Warm Amber** (`#D1883C`) for subtle heritage accents, resting on **Cool Pearl** (`#F9F9FA`) surfaces.

- **Primary:** Deep Teal (`#003441` light / `#9ACEE1` dark) drives primary CTAs, active selections, and key interactive controls.
- **Secondary / Accent:** Warm Amber (`#8C5000` / `#D1883C`) highlights craftsmanship badges, ratings, and artisanal details sparingly.
- **Surfaces:** Tonal steps (`surface`, `surface-container-low`, `surface-container`) separate sections cleanly without heavy borders.

```yaml
colors:
  accent: "#D1883C"
  success: "#0E7A55"
  on-success: "#FFFFFF"
  light:
    primary: "#003441"
    on-primary: "#FFFFFF"
    primary-container: "#0F4C5C"
    on-primary-container: "#87BBCE"
    secondary: "#8C5000"
    on-secondary: "#FFFFFF"
    secondary-container: "#FDAD5D"
    on-secondary-container: "#734000"
    tertiary: "#482700"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#623D13"
    on-tertiary-container: "#DDA975"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F9F9FA"
    on-background: "#191C1D"
    surface: "#F9F9FA"
    surface-dim: "#D9DADB"
    surface-bright: "#F9F9FA"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F3F4F5"
    surface-container: "#EDEEEF"
    surface-container-high: "#E7E8E9"
    surface-container-highest: "#E1E2E4"
    on-surface: "#191C1D"
    surface-variant: "#DCE4E7"
    on-surface-variant: "#40484B"
    outline: "#70787C"
    outline-variant: "#C0C8CB"
    inverse-surface: "#2E3132"
    inverse-on-surface: "#F0F1F2"
    inverse-primary: "#9ACEE1"
  dark:
    primary: "#9ACEE1"
    on-primary: "#003542"
    primary-container: "#0F4C5C"
    on-primary-container: "#87BBCE"
    secondary: "#FFB874"
    on-secondary: "#4B2800"
    secondary-container: "#894D00"
    on-secondary-container: "#FFCB9C"
    tertiary: "#F3BC87"
    on-tertiary: "#492901"
    tertiary-container: "#623D13"
    on-tertiary-container: "#DDA975"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#111415"
    on-background: "#E1E2E4"
    surface: "#111415"
    surface-dim: "#111415"
    surface-bright: "#37393B"
    surface-container-lowest: "#0C0F10"
    surface-container-low: "#191C1D"
    surface-container: "#1D2021"
    surface-container-high: "#282A2B"
    surface-container-highest: "#333536"
    on-surface: "#E1E2E4"
    surface-variant: "#40484B"
    on-surface-variant: "#C0C8CB"
    outline: "#8A9295"
    outline-variant: "#40484B"
    inverse-surface: "#E1E2E4"
    inverse-on-surface: "#2E3132"
    inverse-primary: "#306576"
```

## Typography

An **Editorial Heritage** pairing for Arabic (`dir="rtl"`): **Amiri** brings classical calligraphic poise to product titles and section headings, while **IBM Plex Sans Arabic** delivers crisp, legible UI labels, form fields, and `tabular-nums` DZD pricing.

```yaml
typography:
  display-lg:
    fontFamily: "Amiri"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 52px
    letterSpacing: 0px
  display-lg-mobile:
    fontFamily: "Amiri"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: 0px
  headline-lg:
    fontFamily: "Amiri"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: 0px
  headline-lg-mobile:
    fontFamily: "Amiri"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: 0px
  headline-sm:
    fontFamily: "Amiri"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "IBM Plex Sans Arabic"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "IBM Plex Sans Arabic"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-md:
    fontFamily: "IBM Plex Sans Arabic"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  label-lg:
    fontFamily: "IBM Plex Sans Arabic"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-sm:
    fontFamily: "IBM Plex Sans Arabic"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

A **Fluid Grid** tailored to `390px` mobile viewports with `16px` horizontal page margins and a strict `4px`/`8px` spacing scale. Sections breathe with `24px`–`32px` vertical rhythm, while internal card padding stays at `16px`.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 40px
  page-margin: 16px
```

## Elevation & Depth

**Minimalist Sharp & Tonal Layering**: Hierarchy relies on subtle tonal shifts (`surface` → `surface-container-low` → `surface-container`) and crisp `1px` `outline-variant` dividers rather than heavy drop shadows. Only the sticky quick-order bar uses a subtle top hairline border and solid opaque surface (no backdrop blur).

## Shapes

Controlled, architectural corners: `8px` (`rounded-md`) for product image frames, cards, and inputs, paired with `full` (`9999px`) pills for color swatches and size chips.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 8px
  lg: 12px
  xl: 16px
  full: 9999px
```

## Motion & Micro-interaction

Fast, understated transitions: color swatch selection crossfades product imagery smoothly within `200ms`, and button presses respond in `100ms` without layout shifts.

```yaml
motion:
  state-change:
    duration: 100ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Language & Direction:** Modern, refined Algerian-friendly Arabic (`dir="rtl"`). Warm, trustworthy, and clear without exaggerated hype.
- **Currency & Numbers:** Prices in Algerian Dinar (`د.ج`) with `tabular-nums` formatting (e.g., `8,500 د.ج`).
- **Action Labels:** Specific outcome-driven verbs (`اطلبي الآن — الدفع عند الاستلام`, `تأكيد الطلب`).
- **Trust Signals:** Explicit mention of Cash on Delivery (الدفع عند الاستلام), 58-Wilaya delivery (التوصيل لـ 58 ولاية), and inspection before payment (إمكانية المعاينة قبل الدفع).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Select** → `@components/select.html` — `select-native`, `select-custom`
