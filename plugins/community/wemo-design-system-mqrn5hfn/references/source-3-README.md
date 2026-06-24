# WeMo Rider App — UI Kit

**Claude Design Package** applied interface kit with React components.

Click-thru recreation of the WeMo rider app, built from Ant Design primitives retuned to the WeMo palette. This kit demonstrates real WeMo patterns extracted from the Figma `Made-with-WeMo` showcase and adapted for browser-ready prototyping.

---

## Applied Kit Structure

```
ui_kits/app/
├── index.html               ← runnable browser entry (9 KB)
├── README.md                ← this file
└── components/
    ├── Primitives.jsx       ← shared UI primitives (7 KB)
    ├── MapScreen.jsx        ← map view (7 KB)
    ├── VehicleSheet.jsx     ← vehicle detail bottom sheet (4 KB)
    ├── RideScreen.jsx       ← in-ride tracking (4 KB)
    ├── RideSummary.jsx      ← ride recap modal (3 KB)
    └── AccountScreen.jsx    ← profile & settings (5 KB)
```

**Total:** 6 component files + 1 runnable entry = 39 KB browser-ready React code

---

## Component Files

### `Primitives.jsx` (7 KB)
Shared UI primitives used across all screens. Exports to `window.Primitives` for browser composition.

**Components:**
- `Btn` — button with variants (primary, secondary, ghost, danger, pass), sizes (sm/md/lg), block prop
- `Tag` — pill tag with tones (brand, info, success, warn, error, pass, neutral)
- `StatusDot` — 8px filled circle in system color
- `IconBtn` — 40px circular icon button with shadow
- `ListItem` — list row with icon, title, meta, right content, hover state
- `ProgressBar` — horizontal progress with color prop
- `Field` — labeled text input with suffix support
- `Toggle` — iOS-style toggle switch

**Usage:**
```jsx
const { Btn, Tag, StatusDot, IconBtn, ListItem, ProgressBar, Field, Toggle } = window.Primitives;

<Btn variant="primary" size="md" onClick={handleClick}>Start ride</Btn>
<Tag tone="brand">Active</Tag>
<StatusDot color="var(--wemo-green)" />
<IconBtn icon="settings" onClick={openSettings} label="Settings" />
<ListItem icon="credit-card" title="Payment method" meta="Visa •••• 1234" onClick={editPayment} />
<ProgressBar value={65} color="var(--wemo-green-deep)" />
<Field label="Email" value={email} onChange={setEmail} type="email" />
<Toggle on={notificationsEnabled} onChange={setNotificationsEnabled} />
```

### `MapScreen.jsx` (7 KB)
Map view with scooter pins, search bar, filter chips, nearby strip, FAB, you-are-here dot.

**Key patterns:**
- Sage-tinted map background gradient (`#EDF1E6 → #DCE5D2`) — never generic Google-Maps yellow
- Battery-coded scooter pins: brand-green > 60%, amber 30–60%, red < 30% (same scale as real app)
- Search bar with `backdrop-filter: blur(12px)` over 70% white
- Filter chips (All / Available / Low battery) with active state
- Nearby strip showing closest 3 scooters with distance, battery, walk time
- FAB (floating action button) for current location

### `VehicleSheet.jsx` (4 KB)
Bottom-sheet vehicle detail with specs, pricing comparison (PAYG vs PASS), reserve/unlock CTAs.

**Key patterns:**
- Bottom sheet with `backdrop-filter: blur(16px)` over 70% white (light mode), 60% over `#141A12` (dark mode)
- Vehicle card: photo, model, battery %, distance, availability status
- Pricing table comparing pay-as-you-go (NT$/min) vs WeMo PASS (unlimited 30-min rides)
- Reserve (secondary) / Unlock (primary) buttons
- Sage-tinted modal backdrop `rgba(19,26,17,0.55)` — not pure black

### `RideScreen.jsx` (4 KB)
In-ride tracking with live timer, distance/cost tally, battery progress, end-ride CTA.

**Key patterns:**
- Dark "ride in progress" banner flips from light UI so user knows meter is running
- Live timer (MM:SS), distance (km), cost (NT$) in large numerics
- Battery progress bar (brand-green when > 60%, amber 30–60%, red < 30%)
- Map view with current location, route traveled
- End ride (danger) button prominent at bottom

### `RideSummary.jsx` (3 KB)
Ride recap modal with stats, cost breakdown, WeMo PASS upsell.

**Key patterns:**
- Modal overlay with sage-tinted backdrop `rgba(19,26,17,0.55)`
- Ride stats: duration, distance, avg speed, cost
- Cost breakdown: base fare + per-minute + total
- WeMo PASS upsell card with dark gradient (`#131A11 → #2A2110`) + gold accent (`#8F6C1A → #DDB861`) — gold never bleeds outside PASS contexts
- Done (primary) button

### `AccountScreen.jsx` (5 KB)
Profile, WeMo PASS banner, payment/activity/preferences/support lists.

**Key patterns:**
- Profile header: avatar, name, email, edit button
- WeMo PASS banner (if subscribed): dark gradient + gold accent, expiry date, manage button
- List sections with `ListItem` primitives:
  - Payment: saved cards, add payment method
  - Activity: ride history, receipts, referrals
  - Preferences: notifications, language, units
  - Support: help center, contact, about

---

## Run

Open [`index.html`](./index.html) in a browser. It's **self-contained** — pulls React, Babel, and Feather from CDNs, and `../../colors_and_type.css` from the package root.

**No build step required.** The entry mounts all 6 component scripts via `<script type="text/babel">`, each exposing browser globals (`window.Primitives`, `window.MapScreen`, etc.), then renders a state machine with phone frame.

**Flows demonstrated:**
- **Map** — search bar, filter chips, scooter pins (battery-colored), nearby strip, FAB, you-are-here dot
- **Vehicle sheet** — bottom-sheet detail with specs, pricing comparison (PAYG vs PASS), reserve/unlock CTAs
- **In-ride** — live timer, distance/cost tally, battery progress, end-ride
- **Ride summary** — modal recap + WeMo PASS upsell
- **Account** — profile, PASS banner, payment / activity / preferences / support lists

Use the chips on the right to jump directly to any screen, or tap a pin on the map to walk through the natural flow.

---

## Usage Workflow

### For Prototyping

1. **Copy `index.html`** into your project — it's self-contained and links `../../colors_and_type.css`
2. **Copy component files** from `components/` as needed:
   - Start with `Primitives.jsx` (required by all other components)
   - Add `MapScreen.jsx`, `VehicleSheet.jsx`, `RideScreen.jsx`, `RideSummary.jsx`, `AccountScreen.jsx` as needed
3. **Adapt the state machine** in `index.html` to your flow needs
4. **Link React, Babel, Feather** from CDNs (already included in `index.html`):
   ```html
   <script src="https://unpkg.com/react@18.3.1/umd/react.development.js"></script>
   <script src="https://unpkg.com/react-dom@18.3.1/umd/react-dom.development.js"></script>
   <script src="https://unpkg.com/@babel/standalone@7.29.0/babel.min.js"></script>
   <script src="https://unpkg.com/feather-icons"></script>
   ```

**Component loading pattern:**
```html
<link rel="stylesheet" href="../../colors_and_type.css">
<div id="root"></div>
<script type="text/babel" src="components/Primitives.jsx"></script>
<script type="text/babel" src="components/MapScreen.jsx"></script>
<!-- ... other component scripts -->
<script type="text/babel">
const { Primitives, MapScreen, VehicleSheet, RideScreen, RideSummary, AccountScreen } = window;
const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<MapScreen />);
</script>
```

### For Production Code

1. **Study the component structure** — each `.jsx` exports React components as browser globals via `window.ComponentName`
2. **Extract patterns** from `Primitives.jsx`:
   - Button variants (primary, secondary, ghost, danger, pass) with hover/press/focus/disabled states
   - Tag tones (brand, info, success, warn, error, pass, neutral) with pill shape
   - Form fields with suffix support
   - Toggle switches with iOS-style animation
   - Progress bars with color prop
3. **Convert to your production stack** (Next.js, Vite, CRA, etc.) — the JSX is portable, just remove browser global exports and use ES module imports instead
4. **Pair with Ant Design** (`antd@5.x`) — feed WeMo palette into theme config:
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
5. **Preserve WeMo patterns**:
   - Sage-tinted map backgrounds (`#EDF1E6 → #DCE5D2`)
   - Battery-coded scooter pins (green > 60%, amber 30–60%, red < 30%)
   - WeMo PASS dark gradient with gold accent (`#131A11 → #2A2110` + `#8F6C1A → #DDB861`)
   - Bottom sheets with `backdrop-filter: blur(16px)` over 70% white (light mode), 60% over `#141A12` (dark mode)
   - Modals with sage-tinted backdrop `rgba(19,26,17,0.55)`

---

## Design Notes

**Map background** is a sage-tinted gradient (`#EDF1E6 → #DCE5D2`) — never a generic Google-Maps yellow. This reinforces WeMo's calm outdoor feel.

**Scooter pins** are color-coded by battery: brand-green > 60%, amber 30–60%, red < 30%. Same scale as the real app. Battery visualization is a core UX pattern.

**WeMo PASS surfaces** use the dark gradient `#131A11 → #2A2110` + the gold `#8F6C1A → #DDB861` accent. **Never bleed gold outside PASS contexts.** The gold is exclusive to WeMo PASS branding.

**In-ride** flips to a dark "ride in progress" banner so the user knows the meter is running. This is a critical state signal.

**Bottom sheets** use 70% white + `backdrop-filter: blur(12px)` per the brand visual language. Dark mode uses 60% over `#141A12`.

**Modals** dim the page with `rgba(19,26,17,0.55)` — sage-tinted, not pure black. This maintains the sage-tinted brand atmosphere even in overlays.

---

## Source Basis

Derived from:
- **Figma:** `WeMo prepare-design-system.fig` Made-with-WeMo showcase (login, sign-up, dashboard, rider app screens for Desktop and Mobile)
- **Component foundation:** Ant Design primitives retuned to WeMo palette
- **Design tokens:** `../../colors_and_type.css` (color, type, radius, shadow, spacing, motion)

**Source evidence:**
- Figma Components page — button, tag, form input, card specimens
- Figma Made-with-WeMo showcase — real product screens (map, vehicle detail, ride flow, account)
- `colors_and_type.css` — all extracted design tokens
- `../../DESIGN.md` — comprehensive design system specification

---

## Component Export Pattern

Each component script is a `<script type="text/babel">` file loaded by `index.html`. Components export to browser globals for no-build-step composition:

```jsx
// In components/Primitives.jsx
const Primitives = { Btn, Tag, StatusDot, IconBtn, Sheet: null, ListItem, ProgressBar, Field, Toggle };
Object.assign(window, Primitives);
window.Primitives = Primitives;

// In components/MapScreen.jsx
const MapScreen = () => { /* component body */ };
window.MapScreen = MapScreen;

// In index.html
<script type="text/babel" src="components/Primitives.jsx"></script>
<script type="text/babel" src="components/MapScreen.jsx"></script>
<script type="text/babel">
const { Primitives, MapScreen } = window;
const { Btn, Tag } = Primitives;
// ... use components
</script>
```

This allows composition without a build step. For production, convert to ES modules (`export` / `import`) or your framework's component model (Next.js, Vite, etc.).

---

## Reuse as Claude Design Package

This UI kit is a **Claude Design Package** — designed to be reusable across projects and agents. Future agents can:

1. **Read this README** to understand the kit structure, component files, usage workflow, design notes, and source basis
2. **Copy `index.html` + `components/`** into a new project for rapid prototyping
3. **Extract patterns** from `Primitives.jsx` (button variants, tag tones, form fields, toggle switches, progress bars) for production code
4. **Reference design notes** to preserve WeMo brand patterns (sage-tinted backgrounds, battery-coded pins, WeMo PASS gold isolation)
5. **Study component exports** to understand the browser-global composition pattern for no-build-step prototyping

**Key takeaway:** This kit demonstrates real WeMo patterns extracted from Figma source and brand package, not generic placeholder components. Use it as a source of truth for WeMo-branded rider app UX.
