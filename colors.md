# Color Palette

All colors use OKLCH. This gives perceptually uniform lightness and lets us shift hue/chroma independently.

## Accent hue

**Hue 18** (warm crimson) — sits between WireGuard red (~25) and pure red (0). Reads as technical/infrastructure, not playful.

## Dark theme tokens

### Backgrounds (tonal surface scale)

Follows Material Design 3 tonal surface containers. Each step is ~0.05-0.07 lightness apart.

| Role        | Value                    | L     | Notes                          |
| ----------- | ------------------------ | ----- | ------------------------------ |
| Background  | `oklch(0.13 0 0)`       | 0.13  | Base canvas, OLED-safe         |
| Sidebar     | `oklch(0.15 0.005 18)`  | 0.15  | Between bg and card            |
| Card        | `oklch(0.18 0.005 18)`  | 0.18  | Primary surface                |
| Elevated    | `oklch(0.22 0.01 18)`   | 0.22  | Secondary, muted, accent fills |
| Border      | `oklch(0.25 0.01 18)`   | 0.25  | Separators, input borders      |

Background is achromatic (no chroma). Surfaces pick up trace chroma (0.005-0.01) at the accent hue for warmth.

### Text

| Role            | Value              | L    | Notes                                |
| --------------- | ------------------ | ---- | ------------------------------------ |
| Primary text    | `oklch(0.93 0 0)`  | 0.93 | Body, headings — not pure white      |
| Muted text      | `oklch(0.65 0 0)`  | 0.65 | Captions, descriptions, placeholders |

Text is always achromatic. Never use `oklch(1 0 0)` (pure white) for body text — it causes halation on dark backgrounds. The 0.93 value matches Material Design's 87% white recommendation.

### Accent colors

| Role                | Value                   | L    | C    | Notes                    |
| ------------------- | ----------------------- | ---- | ---- | ------------------------ |
| Primary             | `oklch(0.72 0.17 18)`  | 0.72 | 0.17 | Buttons, links, active   |
| Primary foreground  | `oklch(0.13 0.01 18)`  | 0.13 | 0.01 | Text on primary bg       |
| Ring / focus        | `oklch(0.65 0.17 18)`  | 0.65 | 0.17 | Focus rings, outlines    |
| Destructive         | `oklch(0.65 0.15 25)`  | 0.65 | 0.15 | Error, delete actions    |

Chroma is kept at 0.15-0.17 to avoid vibration against dark surfaces. Small elements (icons, badges) can go up to 0.20.

## Light theme tokens

Light theme uses the same hue 18 for accents but inverts the scale. Primary goes darker (`oklch(0.45 0.2 18)`) for contrast on white backgrounds. Surface tokens stay achromatic.

## OLED guidelines

Why not pure black (`oklch(0 0 0)`)?

- OLED pixels take several ms to transition from fully off to on
- This causes visible "black smearing" during scroll
- `oklch(0.13 0 0)` keeps pixels barely energized — avoids smearing while retaining ~90% of OLED battery savings
- Reference: Material Design 2 uses `#121212` (approx L=0.14), Apple iOS uses true black for base but `#1c1c1e` (L=0.17) for elevated

Source guidelines:
- Material Design 2: dark theme surface `#121212`, text at 87%/60%/38% white
- Material Design 3: tonal surface scale at tones 6/10/12/17/22
- Apple HIG: two-tier base/elevated system
