# Component Patterns

## UI library

Projects use **shadcn/ui v4** with Tailwind CSS v4. Components are copied into the project (not imported from a package) and styled via CSS variables.

## Theming approach

All color decisions flow through CSS custom properties defined in a single `index.css`. Components reference Tailwind color tokens (`bg-card`, `text-muted-foreground`, etc.) which resolve to these variables.

To change the theme, edit the CSS variables — not the components.

### Variable naming convention

```
--background / --foreground          Base page
--card / --card-foreground           Cards, content panels
--sidebar / --sidebar-foreground     Navigation sidebar
--muted / --muted-foreground         De-emphasized surfaces/text
--accent / --accent-foreground       Hover states, subtle highlights
--secondary / --secondary-foreground Secondary actions
--primary / --primary-foreground     Primary actions, CTAs
--destructive / --destructive-foreground  Errors, delete actions
--border                             All borders
--input                              Input field borders
--ring                               Focus rings
```

### Dark mode activation

Dark mode is class-based via `class="dark"` on `<html>`. The Tailwind custom variant is:

```css
@custom-variant dark (&:is(.dark *));
```

## Component conventions

- Arrow function components, not function declarations
- Types imported from API schema files, not re-exported from stores
- Use shared typography components (`Large`, `Muted`, etc.) for consistent text styling
- Prefer the typed API client over raw `fetch`
- Use `react-hook-form` with `zod` resolvers for forms
