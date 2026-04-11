# Typography

## Text colors on dark backgrounds

| Role        | Hex       | Usage                              |
| ----------- | --------- | ---------------------------------- |
| Primary     | `#d5d5d5` | Body text, headings, labels        |
| Muted       | `#7a7a7a` | Descriptions, captions, timestamps |
| Disabled    | `#585858` | Disabled controls, inactive items  |

### Anti-halation rule

Never use pure white (`#ffffff`) for body text on dark backgrounds. Pure white text causes **halation** — the text appears to glow and bleed into the surrounding dark, reducing readability and causing eye strain.

`#d5d5d5` corresponds to Material Design's recommendation of 87% white for high-emphasis text.

## Accent-colored text

Accent-colored text is reserved for interactive elements: links, active states, selected items. Do not use it for static informational text — that makes everything look clickable.

## Mantine typography components

Use Mantine components for all text — no raw HTML elements:

| Content type    | Component                        |
| --------------- | -------------------------------- |
| Headings        | `<Title order={1..6}>`           |
| Body text       | `<Text>`                         |
| Dimmed text     | `<Text size="sm" c="dimmed">`    |
| Small text      | `<Text size="sm" fw={500}>`      |
| Monospace       | `<Code>`                         |

## Font considerations

No specific typeface is mandated. System font stacks are preferred for performance. If a custom font is used, ensure it has:

- Good legibility at small sizes on dark backgrounds
- A medium/regular weight that isn't too thin (thin strokes disappear on dark bg)
- Tabular number support for data-heavy UIs
