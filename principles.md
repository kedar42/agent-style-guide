# Design Principles

## Dark-first, OLED-friendly

Dark mode is the default and primary design target. Light mode exists as a fallback but is not the focus. All design decisions should be evaluated in dark mode first.

OLED considerations drive background choices — dark enough for meaningful battery savings (`#121212`), but not pure black (causes pixel smearing on scroll).

## Clean and neutral

Surfaces are achromatic — no warm or cool tinting on backgrounds, cards, or borders. Color is reserved for the accent system on interactive elements (buttons, links, active states). This keeps the UI clean and ensures the accent color has maximum impact.

## Frosted glass

Fixed surfaces (header, navbar, sidebar) use frosted glass treatment — semi-transparent backgrounds with backdrop blur. This creates visual depth and lets content peek through.

Glass should only be applied where there is actual content scrolling behind the surface. Do not add glass to placeholder or empty pages — it needs content behind it to work.

## Substance over decoration

No gratuitous gradients, glows, or effects. Every visual treatment should serve hierarchy or readability. If removing an effect doesn't reduce clarity, remove it.
