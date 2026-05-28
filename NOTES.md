# Frost DS

Generic design system inspired by The Browser Company, Linear, and Vercel's Geist.
Cold palette, expressive typography, playful but structured.

## What's in this package
- `styles.css` — all tokens + component classes (single file, ~600 lines)
- `frost-ds.html` — full navigable documentation (open in browser)
- `templates/dashboard.html` — admin/data dashboard layout
- `templates/settings.html` — settings page with sidebar nav
- `templates/landing.html` — marketing landing with hero
- `NOTES.md` — this file

## Identity

**Vibe:** playful but structured. Inspired by Browser Company's friendly product surfaces and Linear's precision. Big typography, cold gradients, smooth micro-animations.

**Personality words:** crisp, calm, modern, opinionated, generous spacing.

## Palette (cold)

Primary palette has 5 named accents + 2 semantic states. Use semantic aliases (`--primary`, `--success`) when possible; reach for named ones (`--violet`, `--azure`) for variety.

| Token | Hex | Use |
|---|---|---|
| `--primary` | `#5B6CFF` | main brand, CTAs, links |
| `--violet` | `#7C5CFF` | secondary accent |
| `--success` | `#2EC27E` | confirmations, positive delta |
| `--info` | `#00B4D8` | tags, neutral highlights |
| `--azure` | `#5B8CFF` | tertiary accent |
| `--warning` | `#F5A524` | caution |
| `--danger` | `#E8425C` | errors, destructive |

Neutrals invert in dark mode (`[data-theme="dark"]`). Surfaces: `--bg`, `--bg-elev`, `--bg-soft`, `--bg-sunken`. Text: `--ink`, `--ink-2`, `--ink-3`, `--ink-4`.

## Typography

- **Geist** — primary sans for all readable text
- **Geist Mono** — eyebrows, dates, tags, numbers in tables, technical accents
- Weights: 400, 500, 600
- Scale (px): 12 / 14 / 17 / 22 / 36 / 48 / 64 / 132
- Tracking: tight (-0.02 to -0.045em) on titles, normal on body
- Eyebrow style: `font-mono` + `letter-spacing: .15em` + `uppercase` + `color: --ink-3`

## Spacing

4px base. Tokens: `--s-1` (4) through `--s-8` (120).
- Inside cards: 18-24px padding
- Between cards: 14-18px gap
- Section padding: 60-120px top/bottom

## Radii

`--radius-sm` (8) inputs/chips · `--radius` (14) rows/cells · `--radius-lg` (22) cards/modals · `--radius-xl` (32) feature cards · `--pill` (999) buttons/badges

## Shadows

Three levels, all cold-tinted in light mode (rgba 20,30,80).
- `--shadow-sm` — buttons, chips, inputs
- `--shadow-md` — nav, hover state on cards
- `--shadow-lg` — modals, floating cards, dropdowns

## Motion

- `--dur-fast` (.15s) — chip hover, micro
- `--dur` (.25s) — most transitions
- `--dur-slow` (.9s) — scroll reveals
- `--ease-base` — generic
- `--ease-spring` — playful, popping in
- `--ease-out` — natural exit

Ambient animations (2-9s) for blobs, gradients, marquees.

## Components included

Buttons (primary, default, ghost, brand, icon) · Nav pill · Cards (basic, summary) · Status pills (6 variants) · Badges · Chips · Tables (with toolbar, search, filters) · Bar & RateBar · Gauge with shimmer · Modal · Avatar (+ stack) · Tooltip · Dropdown · Tabs · Toast · Switch · Sidebar layout

## Voice & tone

- Lowercase eyebrows ("01 · trabajo")
- Short, declarative sentences
- Spanish-first if the project uses Spanish; otherwise English
- No decorative emoji — only when adding personality (🚗 💻 🎧)
- Numbers in mono font

## Usage

In a new project:
1. Copy `styles.css` into your project
2. Add the Geist + Geist Mono Google Fonts link to your `<head>`
3. Use semantic classes (`.btn`, `.summary-card`, `.status.success`, etc.)
4. Toggle dark mode via `<html data-theme="dark">`

For Claude / AI-assisted projects: drop this whole folder into the design system upload. Claude will read NOTES.md + styles.css + the template HTMLs to understand the identity and reproduce it consistently.

## Template

The `template/` folder has 1 ready-to-adapt pages:
- **landing.html** — hero with gradient title + features grid
