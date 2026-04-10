# Typography

## Text colors on dark backgrounds

| Role        | Lightness | Usage                              |
| ----------- | --------- | ---------------------------------- |
| Primary     | 0.93      | Body text, headings, labels        |
| Muted       | 0.65      | Descriptions, captions, timestamps |
| Disabled    | 0.45      | Disabled controls, inactive items  |

### Anti-halation rule

Never use pure white (`oklch(1 0 0)` / `#ffffff`) for body text on dark backgrounds. Pure white text causes **halation** — the text appears to glow and bleed into the surrounding dark, reducing readability and causing eye strain.

The 0.93 lightness value corresponds to Material Design's recommendation of 87% white (`rgba(255,255,255,0.87)`) for high-emphasis text.

Exception: very small text (badges, fine print) at 0.93 may appear too dim. For text under 11px, 0.95 is acceptable.

## Accent-colored text

Primary-colored text (`oklch(0.72 0.17 18)`) is reserved for interactive elements: links, active states, selected items. Do not use it for static informational text — that makes everything look clickable.

## Font considerations

No specific typeface is mandated. System font stacks are preferred for performance. If a custom font is used, ensure it has:

- Good legibility at small sizes on dark backgrounds
- A medium/regular weight that isn't too thin (thin strokes disappear on dark bg)
- Tabular number support for data-heavy UIs
