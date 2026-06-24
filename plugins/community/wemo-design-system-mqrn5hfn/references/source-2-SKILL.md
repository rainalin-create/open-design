---
name: wemo-design
description: Use this skill to generate well-branded interfaces and assets for WeMo (the Taiwanese shared-scooter mobility brand) and the WeMo NexGen Platform, either for production or throwaway prototypes/mocks/demos. Contains essential design guidelines, colors, type, fonts, assets, and UI kit components for prototyping the rider app and web surfaces.
user-invocable: true
---

# WeMo design skill

## What is inside

This Claude Design package contains the complete visual language for the **WeMo NexGen Platform** — a Taiwanese shared electric scooter mobility service. The system is based on **Ant Design** components retuned to WeMo's brand palette and content patterns.

**Package contents:**
- `DESIGN.md` — comprehensive design system specification (color, typography, spacing, components, voice, anti-patterns)
- `colors_and_type.css` — all design tokens (color, type, radius, shadow, spacing, motion)
- `assets/` — WeMo logo mark + wordmark SVGs, brand assets
- `preview/` — 18 focused design-system preview cards (logo, colors, type, spacing, components)
- `ui_kits/app/` — applied rider app UI kit with React components (`MapScreen`, `VehicleSheet`, `RideScreen`, `RideSummary`, `AccountScreen`, `Primitives`)

## Source context

Derived from:
- **Figma file:** `WeMo prepare-design-system.fig` (80+ pages: Colors, Typography, Elevation, Spacing, Grids, Icons, Illustration, Motion graphics, all individual components, Made-with-WeMo showcase)
- **Component foundation:** Ant Design (`github.com/ant-design/ant-design`)
- **Brand assets:** Provided via `WeMo Design System.zip`

Surfaces represented:
- Rider app (iOS + Android) — map, vehicle detail, ride flow, account, WeMo PASS
- Web — marketing site, blog, account portal, dashboards
- Operator/admin — table-heavy data screens

## When to use this skill

Use this skill when generating **well-branded interfaces and assets for WeMo** or the WeMo NexGen Platform — for production code or throwaway prototypes/mocks/demos.

Invoke when:
- The user mentions WeMo, WeMo PASS, or Taiwanese scooter sharing
- The user wants to prototype rider app screens, marketing pages, operator dashboards
- The user needs WeMo-branded slide decks or visual assets
- The user is implementing production code that must match WeMo's design system

## How to use

### For prototypes & throwaway HTML

1. **Read `DESIGN.md` first** — it covers brand identity, color system, typography, spacing, components, voice, and anti-patterns
2. **Link `colors_and_type.css`** into your `<head>` — all design tokens are ready to use
3. **Copy assets** from `assets/` (logo mark, wordmark SVGs)
4. **Use Feather icons** (CDN) or copy from `preview/18-icons.html`
5. **Explore `preview/*.html`** — 18 focused cards you can lift wholesale for reference
6. **Grab components** from `ui_kits/app/components/` — paste into your prototype

**Always:**
- Match the sage-tinted neutral palette (`#F7FAF5` sunken bg, not pure white)
- Reserve WeMo PASS gold (`#8F6C1A`) for WeMo PASS contexts only
- Use brand green (`#00804A`) for primary actions, never blue
- Apply Feather icons (24×24, 1.5px stroke) for UI actions

### For production code

1. **Read `README.md` and `DESIGN.md`** to become an expert in WeMo brand
2. **Copy tokens** from `colors_and_type.css`
3. **Pair with Ant Design (`antd@5.x`)** — feed WeMo palette into Ant theme algorithm:

```js
theme: {
  token: {
    colorPrimary: '#00804A',     // --wemo-green-deep
    colorInfo:    '#0C73AD',
    colorSuccess: '#067A57',
    colorWarning: '#B58220',
    colorError:   '#C73A3A',
    borderRadius: 8,
    fontFamily:   'PingFang TC, "Noto Sans TC", Inter, sans-serif',
  }
}
```

4. **Study `ui_kits/app/`** — React components show real WeMo patterns (map screens, vehicle sheets, ride flows)

### If invoked without guidance

Ask the user:
- What they want to build or design (rider app screen? marketing page? operator dashboard? slide deck?)
- Scope and audience
- Platform (iOS, Android, web, responsive)

Then act as an expert designer who outputs HTML artifacts or production code, depending on the need.

## Design system highlights

### Visual mood
**Light, airy, sage-tinted** — calm outdoor feel with barely green-tinted off-white (`#F7FAF5`). No pure white pages, no gradients on backgrounds (gradients are WeMo PASS exclusive), no hand-drawn illustrations.

### Brand colors (from pinwheel logo)
```css
--wemo-green-bright:  #70BB53   /* logo wing — highlight */
--wemo-green:         #009A6B   /* logo wing — primary brand green */
--wemo-green-deep:    #00804A   /* primary action fill, focus rings */
--wemo-blue:          #004A89   /* logo accent — sparingly, never primary action */
--pass-1000:          #8F6C1A   /* WeMo PASS exclusive gold */
```

### Typography
- **Primary:** PingFang TC (Apple system font for Traditional Chinese) → web fallback: Noto Sans TC + Inter
- **Desktop scale:** 56/40/32/24/20/16/14/12 (1.2 minor third)
- **Mobile scale:** 40/36/28/24/20/16/14/12 (compressed)
- **Headings:** PingFang TC Bold (700), tightened letter-spacing
- **Body:** PingFang TC Regular (400), 150% line height

### Spacing & layout
- **4-base scale:** 4/8/12/16/20/24/32/40/48/64/96
- **Page padding:** 96px desktop, 20–24px mobile
- **Grid:** 8-col mobile, 12-col desktop
- **Radii:** 4px chips, 8px inputs, 12px cards, 16px sheets, 999px pills

### Voice
**Calm, capable city friend** — clear, second-person, low on hype, never coy. Sentence case for all UI. Brand is **WeMo** (capital W, capital M). Product is **WeMo PASS**.

## Things to never do

- Don't introduce emoji — WeMo doesn't use them.
- Don't use the WeMo PASS gold (`#8F6C1A`) anywhere except WeMo PASS surfaces.
- Don't promote the brand blue (`#004A89`) to primary-CTA — that's always green.
- Don't use pure white (`#FFFFFF`) as the page background — use the sage-tinted `#F7FAF5`.
- Don't reach for bouncy easing — WeMo motion is calm, out-quint.
- Don't hand-draw the logo — copy `assets/wemo-logo.svg`.
