# Surfaces and Elevation

## Hierarchy

Dark themes can't use shadows for elevation (shadows are invisible on dark). Instead, use **lightness stepping** — higher surfaces are lighter.

```
L 0.13  ██████████  Background (base canvas)
L 0.15  ██████████  Sidebar, navigation panels
L 0.18  ██████████  Cards, primary content surfaces
L 0.22  ██████████  Elevated: dropdowns, popovers, modals
L 0.25  ──────────  Borders, dividers
```

Each step is 0.03-0.05 lightness apart. This matches Material Design 3's tonal surface container system.

## Surface tinting

Non-background surfaces carry trace chroma (0.005-0.01) at the accent hue. This:

- Creates visual warmth without being obviously colored
- Ties surfaces to the accent system
- Prevents the "flat gray spreadsheet" look

Background itself stays achromatic — tinting the base canvas would shift the entire perceived color balance.

## Borders

Borders at `oklch(0.25 0.01 18)` — slightly lighter than elevated surfaces, with trace accent tint. They should be subtle separators, not prominent frames.

Avoid thick borders. 1px with the token color is sufficient. If more separation is needed, increase the lightness gap between adjacent surfaces rather than thickening borders.

## Glass effects (future)

When a page has scrollable content behind a fixed surface (header, sidebar), glass treatment is appropriate:

- Semi-transparent background (60-70% opacity)
- `backdrop-filter: blur(20px) saturate(1.4)`
- Specular inset shadow: `inset 0 1px 0 0 oklch(1 0 0 / 0.08)`

Only apply when there is actual content to see through. Glass over a static same-color background is pointless.
