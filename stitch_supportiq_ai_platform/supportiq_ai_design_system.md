---
name: "SupportIQ AI — Enterprise SaaS Design System"
description: "Clean, high-trust B2B SaaS design system for SupportIQ AI, inspired by Linear, Stripe Dashboard, and Intercom with crisp borders, Inter typography, and #635BFF electric indigo-violet accents."
---

## Overview

SupportIQ AI is an enterprise AI customer support automation platform. The interface projects clarity, operational precision, and calm authority — built for support managers, business administrators, and support agents who live in their workspace all day.

The visual language is **Minimalist Corporate SaaS**: crisp `#FFFFFF` cards and sidebar resting on a cool `#F8FAFC` canvas, separated by fine `1px` `#E5E7EB` hairline borders and whisper-quiet elevation. Electric purple (`#635BFF`) is reserved strictly for primary actions, active navigation states, and key AI intelligence indicators. Excessive gradients, glassmorphism, decorative blobs, and cartoon motifs are explicitly forbidden.

## Colors

The palette preserves SupportIQ AI's exact brand and semantic hexes, using `#635BFF` as the primary interactive accent and `#F1F0FF` for soft active highlights, paired with high-contrast slate neutrals and semantic status tokens.

- **Primary (`#635BFF`) & Hover (`#5046E5`):** Used for primary buttons, active tabs, and AI resolution accents.
- **Canvas (`#F8FAFC`) & Card/Sidebar (`#FFFFFF`):** Creates clean structural separation without heavy drop shadows.
- **Text (`#111827` primary, `#64748B` secondary):** Ensures effortless scanning of dense metrics, tables, and conversations.
- **Semantic Status:** `#16A34A` (Success / AI Resolved), `#F59E0B` (Warning / Escalated / Processing), `#EF4444` (Danger / Failed / Urgent).

```yaml
colors:
  primary: "#635BFF"
  on-primary: "#FFFFFF"
  primary-hover: "#5046E5"
  primary-soft: "#F1F0FF"
  on-primary-soft: "#321ED2"
  surface: "#F8FAFC"
  on-surface: "#111827"
  surface-card: "#FFFFFF"
  on-surface-muted: "#64748B"
  border: "#E5E7EB"
  neutral-subtle: "#F1F5F9"
  on-neutral-subtle: "#334155"
  success: "#16A34A"
  on-success: "#272727"
  success-soft: "#DCFCE7"
  on-success-soft: "#14532D"
  warning: "#F59E0B"
  on-warning: "#111827"
  warning-soft: "#FEF3C7"
  on-warning-soft: "#78350F"
  danger: "#EF4444"
  on-danger: "#1C1C1C"
  danger-soft: "#FEE2E2"
  on-danger-soft: "#7F1D1D"
```

## Typography

**Inter** serves as both the headline and body typeface for its crisp legibility at small UI sizes, tabular numerals (`tabular-nums`) for metrics and timestamps, and balanced geometric proportions. **Source Code Pro** is used for API keys, embed snippets, and technical identifiers.

Icons: Lucide

```yaml
typography:
  display-lg:
    fontFamily: "Inter"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.75px
  display-lg-mobile:
    fontFamily: "Inter"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Inter"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.4px
  headline-md:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: -0.2px
  title-md:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: -0.1px
  body-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.3px
  mono-sm:
    fontFamily: "Source Code Pro"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

The application uses a persistent `256px` left sidebar and a `64px` top utility bar on desktop (`>=1024px`), collapsing into a slide-over drawer on tablet and mobile. Content sits on a fluid 12-column grid with `24px` page gutters (`16px` on mobile) and a `1440px` max-width container. Spacing follows a strict `4px` / `8px` scale.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 32px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy is established primarily through **surface contrast** (`#FFFFFF` cards on `#F8FAFC` canvas) and **1px hairline borders** (`#E5E7EB`). Cards and dropdowns use minimal, diffused shadows (`0 1px 2px rgba(17, 24, 39, 0.04)`) rather than heavy drop shadows. Never pair glassmorphism or `backdrop-blur` with cards.

## Shapes

Corners are crisp and modern: `8px` (`DEFAULT`) for buttons, inputs, and interactive controls; `12px` (`md`) for dashboard cards, charts, and panels; `16px` (`lg`) for modals and chat widgets; and `9999px` (`full`) for status badges and avatars.

```yaml
rounded:
  sm: 6px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  full: 9999px
```

## Motion & Micro-interaction

Interactions are immediate and mechanical: `100ms` ease-out for hover states, button presses, and toggle switches; `200ms` cubic-bezier(0.2, 0, 0, 1) for drawers, modals, and dropdowns. No looping decorative animations or pulsing dots.

```yaml
motion:
  state-change:
    duration: 100ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

Copy is direct, crisp, and operational. Use sentence case for headings, buttons, and navigation items. Label actions with clear verb-noun pairs ("Add New Agent", "Export CSV", "Upload Documents"). Always mark initial demonstration metrics clearly as sample demonstration data.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`

## Do's and Don'ts

- **Do:** Use Lucide-style outline icons with uniform `1.75px` stroke weight, `tabular-nums` on all metrics and timestamps, and `1px` `#E5E7EB` borders.
- **Do:** Keep purple (`#635BFF`) focused on primary CTAs, active nav items (`#F1F0FF` fill + `#635BFF` text/icon), and key chart series.
- **Don't:** Use cartoon robots, excessive gradients, glassmorphism (`backdrop-blur`), neon glows, or overly colorful rainbow dashboards.
- **Don't:** Present sample demonstration figures as real live business results without a clear sample data indicator.
