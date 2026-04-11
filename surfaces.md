# Surfaces and Elevation

## Hierarchy

Dark themes can't use shadows for elevation (shadows are invisible on dark). Instead, use **lightness stepping** — higher surfaces are lighter.

```
#121212  ██████████  Body (base canvas)
#1a1a1a  ██████████  Cards, primary content surfaces
#252525  ██████████  Elevated: hover states, dropdowns, popovers
#333333  ──────────  Borders, dividers
```

Each step provides enough contrast to distinguish surfaces without being jarring.

## No surface tinting

Surfaces are pure neutral gray — no warm or cool hue tinting. Color comes from the accent system on interactive elements (buttons, links, active states), not from background surfaces. This keeps the UI clean and lets the accent color pop.

## Borders

Borders at `#333333` — slightly lighter than elevated surfaces. They should be subtle separators, not prominent frames.

Avoid thick borders. 1px is sufficient. If more separation is needed, increase the lightness gap between adjacent surfaces rather than thickening borders.

## Frosted glass

When a page has scrollable content behind a fixed surface (header, sidebar, navbar), glass treatment is applied:

### Dark mode
- Background: `rgba(26, 26, 26, 0.55)` — semi-transparent surface
- Border: `rgba(255, 255, 255, 0.06)` — faint white edge
- Blur: `backdrop-filter: blur(16px)`

### Light mode
- Background: `rgba(255, 255, 255, 0.65)` — semi-transparent white
- Border: `rgba(0, 0, 0, 0.08)` — faint dark edge
- Blur: `backdrop-filter: blur(12px)`

### When to apply glass

- Fixed headers, navbars, and sidebars that content scrolls behind
- Only when there is actual content to see through — glass over a static same-color background is pointless
- Do not add glass to placeholder or empty pages

### Implementation (Mantine)

Glass styles are applied via the theme `components` API:

```ts
const glass = {
  background: 'var(--glass-bg)',
  borderColor: 'var(--glass-border)',
  backdropFilter: 'var(--glass-blur)',
  WebkitBackdropFilter: 'var(--glass-blur)',
}

// In createTheme:
components: {
  Card: { styles: { root: glass } },
  AppShell: { styles: { header: glass, navbar: glass } },
}
```

CSS variables are set per color scheme via `cssVariablesResolver`.
