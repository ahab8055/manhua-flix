---
type: decision
area: admin
status: accepted
created: 2026-12-13
updated: 2026-12-13
tags: [adr, admin, design-system, brand]
related: ["[[ADR-002-red-brand-primary]]", "[[Admin-Shared-UI]]", "[[Admin-MOC]]"]
---
# ADR-008 Admin redesign: red brand, OLED dark tokens, Recharts

## Context
- The admin used gray-950 with indigo/purple gradients, hand-styled per page, with no tokens and no charts.
- The user asked for a redesign with the ui-ux-pro-max skill and 21st.dev MCP (2026-12-13).
- User choices: all pages in scope, red brand to match mobile, Recharts for charts, implement straight after plan approval (no blueprint gate, unlike [[ADR-003-redesign-artifact-first]]).

## Decision
- Style: "Dark Mode (OLED)" from ui-ux-pro-max. Its blue/amber palette was dropped for the [[ADR-002-red-brand-primary]] red.
- Tokens are in `apps/admin/tailwind.config.ts`:
  - `gray` is overridden with near-black zinc neutrals. `gray-500` is lifted to #8A8A94 so muted text reaches ≥4.5:1.
  - The `brand` scale: `brand-500` #FF3142 for text/icons, `brand-600` #E11D2E for filled buttons.
- Fonts: Fira Sans (UI) and Fira Code (numbers/IDs), via `next/font` CSS vars `--font-sans` / `--font-mono`.
- Charts use Recharts (`src/components/charts.tsx`). Brand red is the first series. Status colors are semantic (sent=emerald, failed=red).
- Visual-only: no query, API, auth, or routing changes.
- 21st references:
  - Dashboard Shell (@isaiahbjork): grouped nav, breadcrumb topbar, drawer.
  - Tweenly Chart KPI (@mirukullacode): KPI + trend card.
  - Structure only; their code was not copied (Tweenly needs `motion`).

## Consequences
- No indigo/purple/fuchsia classes in admin (`grep -rnE "indigo|purple|fuchsia" apps/admin/src` returns nothing).
- New UI uses `components/ui` + `components/charts`; don't add gradients or glow shadows.
- A chart series must share a scale with the others. Putting XP (thousands) next to users (hundreds) flattens the smaller line, so use one series or separate charts.
- Recharts adds ~145 kB to the first load of `/` and `/ad-analytics` only.

## Alternatives rejected
- Keep indigo/purple: it would split the brand between the apps.
- shadcn/ui install: it would bring a large new dep and structure for an app with ~18 pages. Small local primitives are enough.
