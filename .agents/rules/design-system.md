---
trigger: always_on
description: Finanzas visual design system, color palette, typography, iconography, dark mode, and Tailwind CSS 4 token conventions
---

# Rule: Finanzas Visual Design System (`frontend/`)

All UI views and shared components in `frontend/` follow the **Warm Sketchbook Fintech ("Finanzas")** aesthetic established in [docs/mockups/](../../docs/mockups/) and implemented in [src/styles.css](../../src/styles.css).

## 1. Tailwind CSS v4 Architecture

- **CSS-First Configuration Only**: All tokens, variants, and custom utilities live in [src/styles.css](../../src/styles.css) via `@theme`, `@theme inline`, `@custom-variant dark`, and `@utility`. **Never** create `tailwind.config.js` or use legacy `@tailwind` v3 directives.
- **No Raw Hex Literals in Templates**: Use semantic or brand theme utilities instead of arbitrary hex classes (e.g., use `bg-card text-ink` instead of `bg-[#E8E1D1] text-[#1E1B18]`).
- **Dark Mode Selector**: Controlled via `.dark` or `data-theme="dark"` on `<html>` (`@custom-variant dark`). Respect `prefers-color-scheme` on initial load when no user preference is stored.

## 2. Adaptive Semantic Tokens (Default Choice)

Prefer adaptive semantic utilities that switch automatically between **Light Mode** (warm parchment + espresso ink) and **Dark Mode** (warm espresso + cream ink) without repeating `dark:*` classes:

- **Surfaces**:
  - `bg-canvas`: Outer paper backdrop (`#efe9dc` light / `#141210` dark) — pair optionally with `bg-paper-grain`.
  - `bg-page`: Main screen/window background (`#f6f1e5` light / `#1c1917` dark).
  - `bg-card`: Primary card & section container fill (`#e8e1d1` light / `#2a2521` dark).
  - `bg-input`: Form inputs & OTP digit slots (`#faf6ec` light / `#221e1b` dark).
  - `bg-elevated`: Raised inner chips or hover surfaces (`#faf6ec` light / `#3d3630` dark).
  - `bg-active-pill` + `text-on-active-pill`: Active segmented tab or filter pill (`#231f1c` fill with light text in Light Mode; `#f5f0e6` fill with dark text in Dark Mode).
- **Typography & Status Text** (WCAG AA compliant on `bg-page` and `bg-card`):
  - `text-ink` (primary), `text-ink-secondary` (subtitles/labels), `text-ink-muted` (captions/placeholders).
  - `text-positive` (income/gains), `text-negative` (expenses/alerts), `text-warning` (timers/cautions), `text-info` (security/metadata).
- **Ink Strokes & Tactile Shadows**:
  - `border-ink`: Signature `1.75px` solid outline (`#231f1c` light / `#6e6459` dark) for cards, inputs, and outlined pills.
  - `border-ink-accent`: `1.75px` solid `#1e1b18` outline for filled brand accent buttons/badges.
  - `border-ink-subtle`: `1.5px` solid subtle divider for list/table rows.
  - `shadow-ink-sm` / `shadow-ink` / `shadow-ink-lg`: Crisp vertical ink offset shadows. **Avoid** blurry gray drop shadows (`shadow-md`, `shadow-xl`).
  - `shadow-focus-sage` / `shadow-focus-ochre`: Accessible focus rings for inputs, buttons, and active OTP slots.

## 3. Brand Color Scales & Domain Mapping

| Scale | Base (`500`) | Domain & UI Usage |
| :--- | :--- | :--- |
| `sage-*` | `#849d7d` | Primary CTAs (`Iniciar Sesión`, `+ Movimiento`), income (`+ Ingreso`), active bottom/top nav pill, checking account (`Corriente`), validation check chips. |
| `ochre-*` | `#d29d54` | Brand wallet logo, savings account (`Ahorros`), secondary actions (`Exportar`, `Presupuestos`, OTP resend cooldown), moderate alerts. |
| `terracotta-*` | `#c9735b` | Expense actions (`+ Gasto`), budget near-limit/over-limit alerts, destructive actions. |
| `slate-blue-*` | `#758ba3` | Credit card account (`Tarjeta`), transport/utility badges, security indicators. |
| `paper-*` / `ink-*` | — | Underlying warm parchment (`50`–`600`) and espresso (`50`–`950`) neutral scales when fixed non-adaptive shades are needed. |

- **Contrast Rule on Filled Accent Pills**: Filled `*-500` buttons and pills (`bg-sage-500`, `bg-ochre-500`, `bg-terracotta-500`, `bg-slate-blue-500`) **must** use `text-on-accent` (`#1e1b18`) and `border-ink-accent` in **both** light and dark themes so contrast stays `>= 4.5:1` (WCAG AA) and matches the mockups.

## 4. Typography, Shapes & Component Conventions

- **Fonts**: `font-display` (`Plus Jakarta Sans`, tight `-0.02em` tracking) for headings; `font-sans` (`Plus Jakarta Sans`) for body/UI; `font-mono` (`Maple Mono` via self-hosted `@fontsource/maple-mono`) for code/OTP tokens.
- **Numeric Alignment**: Always apply `tabular-financial` to currency amounts, percentages, dates, and timers (and `font-mono` or `tabular-financial` on 6-digit OTP inputs) to prevent horizontal jitter.
- **Border Radii**:
  - `rounded-card` (`1.25rem` / `20px`): Cards, panels, modals, and form containers.
  - `rounded-field` (`0.75rem` / `12px`): Text inputs, selects, and individual OTP digit boxes.
  - `rounded-chip` (`0.625rem` / `10px`): Small inline category squares and compact indicators.
  - `rounded-pill` (`9999px`): All buttons, segmented tabs, filter chips, status badges, and active navigation items.
- **Navigation Chrome**: Authenticated views use a 4-item bottom pill bar on mobile and a top bar with the wallet logo, pill links, search input, and sun/moon theme toggle on desktop; unauthenticated auth screens (`login`, `register`, `verify-code`) omit main navigation tabs.

## 5. Iconography (`@ng-icons/core` + `@ng-icons/phosphor-icons`)

- **Library & Tree-Shaking**: Use `<ng-icon>` from `@ng-icons/core` with icons from `@ng-icons/phosphor-icons`. Register icons per component via `providers: [provideIcons({ ... })]` so only referenced SVGs enter the bundle and work 100% offline in the PWA. Never import full icon sets globally unless shared across every route.
- **Weight Mapping**:
  - `@ng-icons/phosphor-icons/regular` (`phosphor*`): Default for form inputs (`phosphorEnvelope`, `phosphorLock`, `phosphorEye`), inline actions, and inactive navigation items.
  - `@ng-icons/phosphor-icons/duotone` (`phosphor*Duotone`): Illustrated circular badges (brand wallet, accounts, transaction categories, OTP envelope/shield) and active highlighted navigation icons.
  - `@ng-icons/phosphor-icons/bold` (`phosphor*Bold`): Compact indicators such as password validation checkmarks, back arrows, and small pill icons.
- **Styling & Accessibility**: Inherit color from Tailwind `text-*` utilities (`currentColor`) rather than hardcoding hex values on `[color]`. Mark decorative icons paired with visible text using `aria-hidden="true"`; icon-only buttons must provide an `aria-label`.

## 6. Brand Mascots & Illustrations (`Compas Finanzas`)

- **Style & Reference**: Character illustrations and micro-animations use the 9 Mexican & Yucatán mascots in a **Peanuts-inspired hand-inked comic doodle + dry chalk (*gis*)** style using the Finanzas muted palette. Full character profiles, personalities, and domain mappings live in [docs/design/mascots.md](../../docs/design/mascots.md) and [docs/mockups/mascots-cast-mockup.jpeg](../../docs/mockups/mascots-cast-mockup.jpeg).
- **Placement Rule**: Show **at most one contextual mascot** per empty state, auth/security step, budget alert, or milestone celebration (anchored by the **River Otter** as main brand host), never obstructing high-frequency transaction inputs or numeric tables, and always respecting `prefers-reduced-motion: reduce`.
