# WeMo Design System

> **Claude Design Package** — The shared visual language for the **WeMo NexGen Platform**: WeMo's scooter-sharing super-app, dashboards, and web properties. Components are based on **Ant Design**, retuned to WeMo's brand palette and content patterns.

---

## Product Overview

### What is WeMo?

WeMo is a **shared electric scooter** mobility service operating in Taiwan. Riders find a scooter on the map, reserve it from the app, unlock it, ride, and park — paying per minute or via a subscription called **WeMo PASS**.

### The WeMo NexGen Platform

The next generation of WeMo's rider app, operator dashboards, and marketing surfaces.

**Primary surfaces:**
- **Rider app** (iOS + Android) — map, vehicle detail, ride flow, account, WeMo PASS subscription management
- **Web** — marketing site, blog, account portal, operational dashboards
- **Operator / admin** — table-heavy data screens for fleet management

**Core capabilities:**
- Real-time scooter discovery and reservation
- Battery-coded availability visualization (green > 60%, amber 30–60%, red < 30%)
- Pay-per-minute rides or WeMo PASS unlimited subscriptions
- In-ride tracking with live timer, distance, and cost tally
- Ride history, payment management, and account settings

---

## Source Context & References

Everything in this Claude Design package was derived from the following source evidence:

**Primary source materials:**
- **Figma file:** `WeMo prepare-design-system.fig` (mounted virtually during build) — 80+ pages covering Colours, Typography, Elevation, Spacing, Grids, Icons, Illustration, Motion graphics, every individual component (Accordion → Tooltip), plus a **Made-with-WeMo** showcase page of real product screens (login, sign-up, dashboard, landing, music player, blog, shop, workout, application/table views for Desktop and Mobile)
- **Brand assets package:** `assets_WeMo-Design-System.zip` — official logo files (PNG/SVG), wordmark, brand guidelines
- **Component foundation:** Ant Design (`github.com/ant-design/ant-design`) — component vocabulary, sizing, behavior. We use the standard Ant component set with WeMo color tokens swapped in.

If you have access to the original Figma, prefer reading those frames over guessing.

---

## Package Contents

This Claude Design package contains everything needed to design and build WeMo-branded products:

### Core Documentation
- **`DESIGN.md`** (347 lines, 1945 words) — comprehensive design system specification covering:
  - Visual theme & atmosphere (sage-tinted calm outdoor feel)
  - Color system (brand greens, WeMo PASS gold, semantic tokens, backgrounds)
  - Typography (PingFang TC / Noto Sans TC + Inter, desktop/mobile scales)
  - Spacing (4-base scale, layout density, radii, shadows)
  - Layout & composition (8/12-col grids, responsive behavior)
  - Components (buttons, cards, forms, navigation, iconography)
  - Motion & interaction (easing, durations, states)
  - Voice & brand (calm capable city friend, sentence case, British English)
  - Anti-patterns (visual, interaction, typography, content)

- **`SKILL.md`** — Claude Code / Agent Skills entry point with:
  - What is inside (package contents overview)
  - Source context (Figma, Ant Design, brand assets)
  - When to use this skill (WeMo-branded interfaces, prototypes, production code)
  - How to use (prototypes, production code, invocation without guidance)
  - Design system highlights (visual mood, brand colors, typography, spacing, voice)

- **`README.md`** (this file) — package guide for reviewers and developers

### Design Tokens
- **`colors_and_type.css`** (11 KB) — all design tokens ready to drop into `<head>`:
  - Primitive colors (brand greens, WeMo PASS gold, greys, system colors)
  - Semantic tokens (text, stroke, fill, backgrounds for light/dark modes)
  - Typography (font stacks, desktop/mobile scales, weights, letter-spacing)
  - Spacing (4-base scale from 4px to 96px)
  - Radii (4px chips → 999px pills)
  - Shadows (subtle layered elevations)
  - Motion (easing curves, durations)

### Brand Assets
- **`assets/`** — preserved logo files and brand assets:
  - `wemo-logo-symbol.png` (17 KB) — official color pinwheel mark (606×539, transparent)
  - `wemo-logotype-black.png` (72 KB) — official text-only logotype in black (4053×912, transparent)
  - `wemo-logo.svg` (642 B) — reconstructed SVG symbol fallback
  - `wemo-wordmark.svg` (857 B) — synthesized SVG wordmark fallback

### Preview Cards
- **`preview/`** — 22 focused design-system preview cards (see Preview Manifest below)

### Applied UI Kit
- **`ui_kits/app/`** — click-thru rider app UI kit with React components:
  - `index.html` (9 KB) — runnable browser entry with phone frame, state machine
  - `README.md` (5 KB) — kit structure, component files, usage workflow, design notes, source basis
  - `components/Primitives.jsx` (7 KB) — shared UI primitives (Btn, Tag, StatusDot, IconBtn, ListItem, ProgressBar, Field, Toggle)
  - `components/MapScreen.jsx` (7 KB) — map view with scooter pins, search, filters
  - `components/VehicleSheet.jsx` (4 KB) — bottom-sheet vehicle detail with pricing, CTAs
  - `components/RideScreen.jsx` (4 KB) — in-ride timer, distance/cost tally, battery progress
  - `components/RideSummary.jsx` (3 KB) — ride recap modal with WeMo PASS upsell
  - `components/AccountScreen.jsx` (5 KB) — profile, PASS banner, payment/activity lists

### Source Context
- **`context/`** — source context markdown and local evidence snapshots

---

## Preview Manifest

This package includes **22 focused preview cards** in `preview/` for rapid design-system review. Each card demonstrates source-backed tokens, components, or brand assets extracted from the Figma source and brand package.

### Brand & Logo
- **`01-logo-lockup.html`** — WeMo logo lockup with wordmark specimen
  - *Demonstrates:* brand mark + wordmark usage, lockup rules
  - *Source:* `assets/wemo-logo-symbol.png`, `assets/wemo-logotype-black.png`

- **`02-logo-mark.html`** — Square pinwheel mark alone
  - *Demonstrates:* 2×2 pinwheel green+blue mark, standalone usage
  - *Source:* `assets/wemo-logo.svg`

### Color System
- **`03-brand-greens.html`** / **`colors-primary.html`** — Brand green palette
  - *Demonstrates:* `#70BB53` bright, `#009A6B` primary, `#00804A` deep, `#006C3F` darker, brand-50 transparent
  - *Source:* Figma Colors page, primary brand palette

- **`04-brand-blue.html`** — Logo blue accent
  - *Demonstrates:* `#004A89` blue — logo accent only, never primary action
  - *Source:* Figma Colors page, secondary brand color

- **`05-neutrals.html`** — Sage-tinted grey scale
  - *Demonstrates:* sage-tinted greys (HSB hue 101°), transparent overlays
  - *Source:* Figma Colors page, primitive grey tokens

- **`06-system-colors.html`** — Red, amber, green, teal system colors
  - *Demonstrates:* `#C73A3A` error, `#B58220` warning, `#067A57` success, `#0C73AD` info
  - *Source:* Figma Colors page, semantic system palette

- **`07-wemo-pass.html`** — WeMo PASS exclusive gold
  - *Demonstrates:* `#8F6C1A` premium gold — ONLY for WeMo PASS contexts
  - *Source:* Figma WeMo PASS section, exclusive color rule

- **`08-surfaces.html`** — Background surface tokens
  - *Demonstrates:* `#F7FAF5` sunken (sage-tinted off-white), `#FFFFFF` base/raised/overlay, dark mode surfaces
  - *Source:* Figma Colors page, background surface system

### Typography
- **`09-type-scale.html`** / **`typography-specimens.html`** — Desktop & mobile type scale
  - *Demonstrates:* desktop 56/40/32/24/20/16/14/12 (1.2 minor third), mobile 40/36/28 compressed
  - *Source:* Figma Typography page, desktop/mobile scale specimens

- **`10-type-families.html`** — Font stack specimens
  - *Demonstrates:* PingFang TC, Noto Sans TC, Inter, Lato, Menlo fallback stacks
  - *Source:* Figma Typography page, font family specimens

### Foundations
- **`11-radii.html`** — Border radius tokens
  - *Demonstrates:* 4px chips → 24px large surfaces → 999px pills
  - *Source:* Figma Spacing page, radius scale

- **`12-elevation.html`** — Shadow tokens
  - *Demonstrates:* subtle layered shadows (xs/sm/md/lg/xl), near-black low-alpha
  - *Source:* Figma Elevation page, shadow system

- **`13-spacing.html`** / **`spacing-tokens.html`** — 4-base spacing scale
  - *Demonstrates:* 4/8/12/16/20/24/32/40/48/64/96px scale
  - *Source:* Figma Spacing page, 4-base system

### Components
- **`14-buttons.html`** / **`components-buttons.html`** — Button variants
  - *Demonstrates:* primary (brand green), secondary (outlined), ghost (transparent), danger (red), pass (gold)
  - *Source:* Figma Components page, button specimens + Ant Design foundation

- **`15-form-inputs.html`** — Text fields, toggles, form controls
  - *Demonstrates:* 8px radius inputs, 2px brand-green focus ring, toggle switches
  - *Source:* Figma Components page, form input specimens

- **`16-tags-status.html`** — Tags, status dots, badges
  - *Demonstrates:* 999px pill tags (brand/info/success/warn/error/pass/neutral), 8px status dots
  - *Source:* Figma Components page, tag/status specimens

- **`17-card.html`** — Card component
  - *Demonstrates:* 12px radius, shadow-md OR stroke-weak border, 20–24px padding
  - *Source:* Figma Components page, card specimen

- **`18-icons.html`** — Feather icon set + custom vehicle glyphs
  - *Demonstrates:* Feather 24×24 1.5px stroke icons, custom scooter/bike/car glyphs
  - *Source:* Figma Icons page, Feather reference + custom vehicle icons

---

## Package Reuse Guide

### For Reviewers

1. **Start with `DESIGN.md`** — read the comprehensive 9-section design system spec (347 lines)
2. **Browse `preview/*.html`** — open all 22 preview cards in browser to see live tokens, components, brand assets
3. **Check `colors_and_type.css`** — inspect all extracted design tokens
4. **Explore `assets/`** — verify logo mark, wordmark, brand assets
5. **Run `ui_kits/app/index.html`** — interact with the applied rider app UI kit

### For New Projects (Prototypes & Throwaway HTML)

1. **Read `DESIGN.md`** to understand visual principles, color system, typography, spacing, voice
2. **Link `colors_and_type.css`** into your `<head>`:
   ```html
   <link rel="stylesheet" href="path/to/colors_and_type.css">
   ```
3. **Copy assets** from `assets/` (logo SVGs, wordmark)
4. **Use Feather icons** via CDN or inline SVG:
   ```html
   <script src="https://unpkg.com/feather-icons"></script>
   <i data-feather="map-pin"></i>
   <script>feather.replace()</script>
   ```
5. **Reference `preview/` cards** as live design-system documentation
6. **Grab components** from `ui_kits/app/components/` — copy Primitives.jsx, MapScreen.jsx, etc. for prototyping

**Key patterns:**
- Background: `#F7FAF5` sunken (sage-tinted off-white), never pure white
- Primary action: `#00804A` brand green, never blue
- WeMo PASS: `#8F6C1A` gold ONLY in WeMo PASS contexts
- Typography: PingFang TC / Noto Sans TC + Inter, sentence case
- Spacing: 4-base scale, 96px desktop padding, 20–24px mobile padding
- Radii: 8px inputs/buttons, 12px cards, 999px pills

### For Production Code

1. **Study `DESIGN.md` and `README.md`** — become a WeMo brand expert
2. **Copy tokens** from `colors_and_type.css` into your design system
3. **Pair with Ant Design (`antd@5.x`)** — feed WeMo palette into Ant theme config:
   ```js
   import { ConfigProvider } from 'antd';

   <ConfigProvider
     theme={{
       token: {
         colorPrimary: '#00804A',     // --wemo-green-deep
         colorInfo:    '#0C73AD',
         colorSuccess: '#067A57',
         colorWarning: '#B58220',
         colorError:   '#C73A3A',
         borderRadius: 8,
         fontFamily:   'PingFang TC, "Noto Sans TC", Inter, -apple-system, system-ui, sans-serif',
       }
     }}
   >
     {/* Your app */}
   </ConfigProvider>
   ```
4. **Study `ui_kits/app/`** — real WeMo patterns:
   - Sage-tinted map backgrounds (`#EDF1E6 → #DCE5D2`)
   - Battery-coded scooter pins (green > 60%, amber 30–60%, red < 30%)
   - WeMo PASS dark gradient (`#131A11 → #2A2110`) with gold accent
   - Bottom sheets with `backdrop-filter: blur(16px)` over 70% white
   - Modals with sage-tinted backdrop `rgba(19,26,17,0.55)`

### Workflow Summary

| Task | Steps |
|---|---|
| **Quick reference** | Open `preview/*.html` cards in browser |
| **New prototype** | Link `colors_and_type.css` → copy `assets/` → grab `ui_kits/app/components/` |
| **Production integration** | Study `DESIGN.md` → copy tokens → pair with Ant Design → reference `ui_kits/app/` patterns |
| **Brand check** | Verify sage-tinted backgrounds, brand green actions, WeMo PASS gold isolation, sentence case |

---

## Brand Identity

### Logo Usage

A 2×2 square mark in green + blue, OR the lowercase wordmark `weMo`. Per brand guidance, **use the color symbol OR the text-only logotype — not both at the same time** in a single lockup.

**Official files:**

| File | Purpose |
|---|---|
| `assets/wemo-logo-symbol.png` | Official **color symbol** — the 2×2 pinwheel mark (606×539, transparent) |
| `assets/wemo-logotype-black.png` | Official **text-only logotype** in black (4053×912, transparent) — invert via `filter: invert(1)` for dark mode |
| `assets/wemo-logo.svg` | Reconstructed SVG symbol — fallback when PNG doesn't fit |
| `assets/wemo-wordmark.svg` | Synthesized SVG wordmark — fallback only |

### Brand Colors

| Token | Hex | Use |
|---|---|---|
| `--wemo-green-bright` | `#70BB53` | Logo wing — highlight, illustration accents |
| `--wemo-green` | `#009A6B` | Logo wing — primary brand green |
| `--wemo-green-deep` | `#00804A` | Primary action fill, focus rings |
| `--wemo-blue` | `#004A89` | Logo accent — used sparingly, never as primary action |
| `--pass-1000` | `#8F6C1A` | **WeMo PASS only** — never in default product UI |

### Typography

- **Primary CJK + Latin:** **PingFang TC** (Apple system font for Traditional Chinese). For web/non-Apple, fall back to **Noto Sans TC** + **Inter**.
- **Android display:** **Roboto** + PingFang TC
- **Code/data:** **Menlo** (fallback Roboto Mono)
- **Marketing English alternate:** **Lato**

> ⚠️ **Font substitution flag.** PingFang TC is an Apple system font and not redistributable. The web/HTML deliverables in this kit substitute **Noto Sans TC** + **Inter** for layout purity. If you have license to ship PingFang TC, drop the `.ttf` into `fonts/` and update `colors_and_type.css` (`--font-sans`). Same for Menlo — supplied via system fallback only.

---

## Content Fundamentals

WeMo writes like a **calm, capable city friend**: clear, second-person, low on hype, never coy. The Figma copy is bilingual-ready (Traditional Chinese + English), so English strings stay short and translation-stable.

**Voice:**
- **Direct, second-person.** "Use this color for foreground components." — not "One might use…"
- **Plain & functional.** Headings name the thing; descriptions explain *why* and *when*
- **Honest with limits.** Components have explicit usage rules. WeMo PASS gold is rule-bound: "This colour must not appear outside of WeMo Pass contexts."
- **Slight British English.** Note: `colour`, not `color`, in design-system copy

**Casing:**
- Sentence case for all headings, buttons, menu items. `Sign up`, not `Sign Up`
- ALL CAPS only for tiny eyebrow labels (`FOUNDATIONS`, `PRIMITIVE COLOURS`) and never for body copy
- Brand is **WeMo** (capital W, capital M). The product is **WeMo PASS** (caps for the program name only)

**Microcopy examples (real & adapted from the Figma file):**
- Button: `Start ride` · `Reserve` · `End ride` · `Top up` · `Save`
- Empty state: `No rides yet. Find a scooter on the map to get started.`
- Error: `We couldn't unlock this scooter. Try again, or pick another one nearby.`
- Success toast: `Ride ended · NT$42 · 14 min`
- WeMo PASS upsell: `Unlimited 30-min rides with WeMo PASS.`

---

## Visual Foundations

### Color System

Colors are organized into **primitive** (raw hue scale) and **semantic** tokens (e.g. `--text-default`, `--fill-brand`). Always design with semantic tokens; primitives are for theme authors only.

- **Greys are sage-tinted** (HSB hue 101°) — not blue-grey. This gives WeMo its calm outdoor feel.
- **Brand green** is reserved for primary actions, brand moments, and on/active states.
- **Blue** is a logo support color — never used as a primary CTA.
- **System colors**: red errors, amber warnings, green success, teal info. Never repurpose them.
- **WeMo PASS gold** has its own rule: only inside PASS surfaces.
- Dark mode is supported via `[data-theme="dark"]` attribute on `<html>`.

### Type System

- **Desktop scale** is a 1.2 minor-third: 56 / 40 / 32 / 24 / 20 / 16 / 14 / 12
- **Mobile scale** is compressed: 40 / 36 / 28 / 24 / 20 / 16 / 14 / 12
- Headings: **PingFang TC Bold (700)**, tightened letter-spacing (-0.5 to -1px) at display sizes
- Body: **PingFang TC Regular (400)**, 150% line height
- Numerals use the default proportional figures — no special tabular setting except in tables/data cards

### Layout & Spacing

- **4-base spacing scale:** 4 / 8 / 12 / 16 / 20 / 24 / 32 / 40 / 48 / 64 / 96
- **Page side padding:** **96px desktop**, **20–24px mobile**
- **8-col mobile grid, 12-col desktop grid**
- Card padding: 20–24px

### Radii

- Small chips/badges: `4px`
- Inputs, buttons, list cells: `8px` (Ant Design default tweaked)
- Cards: `12px`
- Sheets / modals / large surfaces: `16–24px`
- Pills, status dots: `999px`

### Shadows / Elevation

- Subtle layered shadows — never single huge drop. Two-stop pattern:
  - `--shadow-md`: `0 4px 8px rgba(21,24,40,0.04), 0 2px 4px rgba(21,24,40,0.08)`
  - `--shadow-xl` (modals/cards on dark hero): `0 20px 24px -4px rgba(0,0,0,0.08), 0 8px 8px -4px rgba(0,0,0,0.04)`
- Shadow color is **near-black with low alpha**, not tinted brand
- Dark mode: replace shadow with a 1px top border highlight `inset 0 1px 0 rgba(255,255,255,0.06)`

### Backgrounds

- The vibe is **light, airy, slightly warm-cool**, with the sunken bg (`#F7FAF5`) being a *barely* green-tinted off-white. Avoid pure-white pages — they read sterile.
- Marketing surfaces use **full-bleed product photography** of scooters in Taiwanese streetscapes (warm late-afternoon palette in the Figma reference images).
- No noise/grain textures. No gradients on backgrounds. **Gradients are reserved** for WeMo PASS surfaces and motion-graphics moments only.
- No hand-drawn illustrations; the Illustration page uses geometric, flat vector illos with brand palette only.

### Iconography

**UI icons — Feather (24×24, 1.5px stroke):**

The Figma `Icons` page explicitly references `feathericons.com` for stroke icons. These are used everywhere in the product UI for actions, navigation, and inline cues. Stroke-style, rounded line caps and joins, monochromatic, sized in 4-step grid (16 / 20 / 24 / 32).

Because Feather is freely available and ships ~280 well-shaped icons, this kit references them **from a CDN**:

```html
<script src="https://unpkg.com/feather-icons"></script>
<i data-feather="map-pin"></i>
<script>feather.replace()</script>
```

Or via inline SVG (preferred for prototypes): pull from <https://feathericons.com>.

**Custom vehicle + product glyphs:**

The Figma also defines custom glyphs that aren't in Feather:
- **Scooter** (the WeMo vehicle) — primary product icon
- **Bike**, **Car** — alternate vehicle types
- WeMo Logo mark (square pinwheel) — see `assets/wemo-logo.svg`
- Battery / signal / lock-state status glyphs (in-app)

---

## Open Questions for the Maintainer

1. **Font licensing.** Can we ship PingFang TC + Menlo? Otherwise we're locked to Noto Sans TC + Inter on web.
2. **Iconography pack.** Confirm Feather is the chosen system. If yes, are the custom WeMo vehicle icons exported as SVGs anywhere?
3. **WeMo PASS visual signature.** Beyond the gold color — is there a gradient, a glyph, a treatment? The Figma references it but the brand expression is light.
4. **Photography library.** The Figma uses several hero photos. Is there a CDN / DAM where these live?
5. **Tone — Traditional Chinese.** This README documents English voice. We need a TC counterpart written by a native copywriter.

## Provenance

Formalized by Open Design from candidate f0a37611-def3-4065-a6df-7bf25f5c310f.
