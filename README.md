# Handoff: Should I Buy This? — Purchase Decision Calculator

## Overview
A single-page web app that helps people decide whether a purchase is worth it. The user enters an item's price, expected uses per week, and lifespan; the app computes **cost per use** and returns a verdict — **Buy it / Maybe / Skip** — visualized in a circular "verdict dial" in the hero. Decisions persist in a local history list with filtering and sorting.

## About the Design Files
The files in this bundle are **design references created in HTML** — a working prototype showing the intended look and behavior, not production code to copy directly. The task is to **recreate this design in your codebase's existing environment** (React, Vue, Svelte, etc.) using its established patterns and libraries. If no environment exists yet, a small React or vanilla-JS static site is appropriate (the app has no backend requirements).

- `Should I Buy This.dc.html` — the source prototype (template + logic; uses a custom component runtime, read it for structure/values, don't ship it)
- `Should I Buy This — Website.html` — self-contained bundled build; open in any browser to see and interact with the final design

## Fidelity
**High-fidelity.** Colors, typography, spacing, and interactions are final. Recreate pixel-perfectly.

## Design Tokens

Colors:
- Page background: `#131017`
- Card background: `#1a1521`
- Card border: `#2a2235`
- Input background: `#131017`, input border: `#352a45`, focus border: `#7b3ff2`
- Hairline dividers: `#241d2e`
- Text primary: `#e8e3ee`
- Text secondary / labels: `#8f85a0`
- Text faint / placeholders: `#5e5474`
- Accent (light purple): `#b98aff`
- Accent (deep purple): `#7b3ff2` (gradients pair `#7b3ff2 → #9a5cff`)
- Maybe/warning gold: `#d9c48a`
- Error red: `#d98a8a`

Typography:
- Display: **Young Serif** (Google Fonts), regular 400 — headings, big numbers
- Body/UI: **Libre Franklin** (Google Fonts), 400/600
- H1: 96px / line-height 1.04 / letter-spacing −1px
- Section headings: 19–21px Young Serif
- Labels: 12px uppercase, letter-spacing 1px, weight 600
- Body/inputs: 14.5–15px

Radii: cards 16px, inputs 9px, buttons 10px, pills/chips 999px, dial circular.
Spacing: page gutter 64px; card padding 32px 36px; form gap 18px; field gap 7px; grid gap 14px.

## Screens / Views (single page, top to bottom)

### 1. Top accent bar
3px full-width strip, `linear-gradient(90deg,#7b3ff2,#b98aff,#7b3ff2)`.

### 2. Nav bar
Padding 24px 64px, bottom border `#241d2e`. Left: wordmark "Should I Buy This" (Young Serif 17px). Right: text links (13px) — "History" (`#8f85a0`, hover `#b98aff`) and "New decision" (`#b98aff`, weight 600). Links anchor-scroll to the form (`#calc`) and history (`#history`).

### 3. Hero
Max-width 1100px centered; grid `1fr 320px`, gap 48px, vertically centered; padding 72px 64px 56px.

Left column (gap 18px):
- Eyebrow: "PURCHASE DECISION CALCULATOR" — 12px, letter-spacing 3px, uppercase, `#b98aff`, weight 600
- H1: "Should I buy **this?**" — Young Serif 96px; the word "this?" in `#b98aff`
- Slogan: "Know it's worth it." — 18px, `#8f85a0`

Right column — **Verdict dial** (300×300):
- Outer ring: full circle drawn with `conic-gradient` — filled arc from `#b98aff` → `#7b3ff2` for the "value score" portion, remainder `#241d2e`. Arc length = `1 − cpu / (maybeThreshold × 2)`, clamped to 4%–96% of 360°. Animate changes (~0.6s ease).
- Inner disc: page-background circle inset 22px, centered stack:
  - "COST PER USE" — 11px, letter-spacing 2.5px, uppercase, `#8f85a0`
  - Cost value — Young Serif 52px (e.g. `$0.36`; `$—` before first use)
  - "VERDICT: BUY IT" — 12.5px, weight 600, letter-spacing 1px, colored by verdict (buy `#b98aff`, maybe `#d9c48a`, skip `#8f85a0`; empty state `#5e5474` with text "AWAITING YOUR FIRST CRUNCH")
- Shows the most recent result (latest computed, or newest history entry on load).

### 4. Calculator card ("Item Info") — id `calc`
Width 640px centered; card bg `#1a1521`, border `#2a2235`, radius 16px, padding 32px 36px, column gap 18px.

- Heading: "Item Info" — Young Serif 21px
- **Item name** — full-width text input, placeholder "e.g. Espresso machine"
- **Category preset** — label with faint suffix "— pre-fills usage"; 4 pill buttons: Electronics (5), Clothing (2), Subscription (7), Hobby gear (3). Clicking sets uses-per-week to the number in parentheses and highlights the pill (active: bg `rgba(185,138,255,.18)`, text `#b98aff`; inactive: bg `#131017`, text `#8f85a0`; border `#352a45`; radius 999px; padding 8px 16px; 13px/600)
- 2×2 grid of number inputs (gap 14px): **Price ($)**, **Uses per week**, **Lifespan (months)**, **Budget / month (optional)**
- CTA button: "Crunch the numbers" — full-width, `linear-gradient(90deg,#7b3ff2,#9a5cff)`, white text 15px/600, radius 10px, padding 14px; hover brightens ~12%, active scales 0.99
- **Result block** (after crunch): top border `#241d2e`, rows "Cost per use" and "Total uses (est.)" (label `#8f85a0` left, value weight 600 right, 14px), then reason sentence colored by verdict, weight 600
- **Validation**: if price/uses/lifespan missing or ≤0, show "Fill in price, uses per week and lifespan to get a verdict." in `#d98a8a` (13.5px); clear on any input change

### 5. Decision history — id `history`
Width 640px centered, margin 32px auto 80px.

- Header row: "Decision history" (Young Serif 19px) left; "clear all" text button right (12px `#5e5474`, hover `#d98a8a`) — only when history exists
- **Empty state**: dashed border `#2a2235` box, radius 12px, padding 28px, centered 14px `#5e5474`: "No verdicts yet — crunch your first purchase above."
- **Controls row** (when non-empty): left — segmented pill filters All / Buy / Maybe / Skip (active: bg `rgba(185,138,255,.18)` text `#b98aff`; inactive: bg `#1a1521` text `#8f85a0`); right — sort `<select>` (bg `#1a1521`, border `#2a2235`, 12.5px `#8f85a0`): Newest first / Oldest first / Cost/use: low → high / Cost/use: high → low
- **Rows**: top border `#241d2e`, padding 14px 2px, 14.5px. Left: item name (ellipsis truncate). Right: cost per use (13.5px `#8f85a0`), verdict pill (12px/600, padding 4px 12px, radius 999px — Buy: bg `rgba(185,138,255,.15)` text `#b98aff`; Maybe: bg `rgba(217,196,138,.12)` text `#d9c48a`; Skip: bg `rgba(255,255,255,.06)` text `#8f85a0`), and an "×" delete button (`#5e5474`, hover `#d98a8a`)

## Interactions & Behavior

Calculation (on "Crunch the numbers"):
```
totalUses  = round(usesPerWeek × 4.345 × lifespanMonths)
costPerUse = price / totalUses

Thresholds (strictness setting; default "balanced"):
  lenient:  buy ≤ $2.50, maybe ≤ $8
  balanced: buy ≤ $1.20, maybe ≤ $4
  strict:   buy ≤ $0.50, maybe ≤ $2

level = 2 (buy) / 1 (maybe) / 0 (skip) by costPerUse vs thresholds
Downgrade one level if budget provided AND price > budget × 3
  (reason: "It eats over 3 months of your budget.")

Base reasons: buy "Cost per use is low for its price." ·
maybe "Decent value, but not a slam dunk." ·
skip "You will barely use it for what it costs."
```
Result is prepended to history, dial updates, result block appears. Item name defaults to "Unnamed item" if blank.

Cost formatting: `$X.XX` under $10, else rounded `$X`.

## State Management
- Form fields (itemName, price, uses, lifespan, budget), activePreset, latest result, error flag
- History array: `{ id (timestamp), name, cpu, totalUses, level }`
- Filter (`all|2|1|0`) and sort (`new|old|cpuAsc|cpuDesc`)
- **Persistence**: history saved to `localStorage` key `sibt-history` as JSON; loaded on mount

## Configuration
Two settings exposed in the prototype (implement as you see fit — config, admin toggle, or hardcode defaults):
- `accent` color: default `#b98aff` (alternates offered: `#8fd6b8`, `#e8a87c`, `#9fb8f0`)
- `strictness`: `lenient | balanced | strict` (default `balanced`)

## Assets
None — no images or icon fonts. The dial is pure CSS (`conic-gradient`). Fonts loaded from Google Fonts: Young Serif, Libre Franklin (400/500/600/700).

## SEO (site is meant to be published)
- `<title>`: "Should I Buy This? — Purchase Decision Calculator"
- Meta description: "Know it's worth it. A free calculator that turns any purchase into cost-per-use and gives you an honest buy, maybe, or skip verdict."
