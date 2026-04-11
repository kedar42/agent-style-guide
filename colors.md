# Color Palette

## Accent

Coral/crimson red — reads as technical/infrastructure, not playful. Used as primary in dark mode; light mode uses near-black primary.

### Accent scale (10 shades)

| Index | Hex       | Usage                              |
| ----- | --------- | ---------------------------------- |
| 0     | `#ffe8ea` | Lightest tint                      |
| 1     | `#ffc9cd` |                                    |
| 2     | `#ffa3a9` |                                    |
| 3     | `#ff7a83` |                                    |
| 4     | `#ff5a65` | Light mode accent text             |
| 5     | `#fd4654` | Default filled (light mode)        |
| 6     | `#f03a48` | Primary shade (light mode)         |
| 7     | `#d6303f` |                                    |
| 8     | `#bc2835` | Primary shade (dark mode)          |
| 9     | `#9e1f2b` | Darkest                            |

### Primary switching

Primary color switches per color scheme:

- **Light mode**: near-black (Mantine `dark` color) — dark buttons on light bg
- **Dark mode**: accent (coral) — colored buttons on dark bg

Implemented via Mantine `virtualColor`.

## Dark theme tokens

### Surface scale (achromatic, no warm tinting)

Surfaces are pure neutral — no chroma, no hue tinting. Warmth comes from the accent color on interactive elements, not from surface tints.

| Role       | Hex       | Mantine `dark[]` | Notes                                    |
| ---------- | --------- | ----------------- | ---------------------------------------- |
| Body       | `#121212` | dark[7]           | OLED-safe, avoids smearing               |
| Cards      | `#1a1a1a` | dark[6]           | Elevated surfaces                        |
| Hover      | `#252525` | dark[5]           | Hover/active surfaces                    |
| Borders    | `#333333` | dark[4]           | Separators, input borders                |
| —          | `#585858` | dark[3]           |                                          |
| Dimmed     | `#7a7a7a` | dark[2]           | Dimmed/disabled text                     |
| Mid text   | `#ababab` | dark[1]           | Medium-emphasis text                     |
| Text       | `#d5d5d5` | dark[0]           | High-emphasis text (87% white equiv)     |

### Text

| Role            | Hex       | Notes                                         |
| --------------- | --------- | --------------------------------------------- |
| Primary text    | `#d5d5d5` | Body, headings — not pure white               |
| Muted text      | `#7a7a7a` | Captions, descriptions, placeholders          |

Text is always achromatic. Never use pure white (`#ffffff`) for body text — it causes halation on dark backgrounds. `#d5d5d5` matches Material Design's 87% white recommendation.

## Light theme

Light theme inverts: white/light gray backgrounds, near-black text. The accent color darkens for contrast on white surfaces. Surface tokens stay achromatic.

## OLED guidelines

Why not pure black (`#000000`)?

- OLED pixels take several ms to transition from fully off to on
- This causes visible "black smearing" during scroll
- `#121212` keeps pixels barely energized — avoids smearing while retaining ~99.7% of OLED battery savings
- Pure black + pure white pairs create excessive contrast causing eye strain

Reference: Material Design 2 uses `#121212` as dark surface, text at 87%/60%/38% white.
