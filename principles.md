# Design Principles

## Dark-first, OLED-friendly

Dark mode is the default and primary design target. Light mode exists as a fallback but is not the focus. All design decisions should be evaluated in dark mode first.

OLED considerations drive background choices — dark enough for meaningful battery savings, but not pure black (causes pixel smearing on scroll).

## Warm, not clinical

The palette carries a subtle warm crimson tint (OKLCH hue 18) through borders, surfaces, and accents. This prevents the "cold terminal" feel of pure gray dark themes while nodding to WireGuard's brand red.

Neutral surfaces are not pure gray — they carry trace chroma at the accent hue for cohesion.

## Liquid glass as north star

The long-term visual direction is Apple's Liquid Glass design language — refraction distortion, specular edge highlights, translucent depth. This should be implemented incrementally as pages gain real content (tables, charts, scrolling lists) that benefit from glass layering.

Do not add glass effects to placeholder or empty pages — it needs content behind it to work.

## Substance over decoration

No gratuitous gradients, glows, or effects. Every visual treatment should serve hierarchy or readability. If removing an effect doesn't reduce clarity, remove it.
