# Component Patterns

## UI library

Projects use **Mantine UI v9** (`@mantine/core`, `@mantine/hooks`, `@mantine/notifications`). Components are imported directly from the library — no wrapper components needed.

## Theming approach

All color decisions flow through a Mantine theme object (`createTheme`) and a `cssVariablesResolver` for custom CSS variables (glass effects). The theme is applied via `MantineProvider`.

### Key theme properties

- `primaryColor`: uses `virtualColor` to switch between `dark` (light mode) and `accent` (dark mode)
- `colors.dark`: 10-shade achromatic scale controlling all dark mode surfaces
- `colors.accent`: 10-shade coral/crimson scale for the accent color
- `defaultRadius`: `'md'`
- `components`: style overrides for glass effects on Card, AppShell

### Color scheme

Dark mode is managed by Mantine's built-in color scheme system:

```tsx
<MantineProvider theme={theme} defaultColorScheme="auto">
```

Use `useMantineColorScheme()` to toggle programmatically.

## Component conventions

- Arrow function components, not function declarations
- Types imported from API schema files, not re-exported from stores
- Use Mantine's `Text`, `Title` components for typography — no raw HTML text elements
- Use Mantine layout components (`Group`, `Stack`, `Center`, `SimpleGrid`, `Flex`) — no inline styles or raw CSS for layout
- Icon-only buttons use `ActionIcon`, not `Button`
- Prefer the typed API client over raw `fetch`
- Use `react-hook-form` with `zod` resolvers for forms
- Forms use Mantine inputs directly with `error` prop — no wrapper components

### Form pattern

```tsx
<TextInput
  label="Username"
  error={form.formState.errors.username?.message}
  {...form.register('username')}
/>
```

For controlled inputs (Switch, Select), use react-hook-form's `Controller`.

## Icons

`@tabler/icons-react` — the recommended icon library for Mantine.

## Notifications

`@mantine/notifications` with `notifications.show({ message, color })`. No third-party toast libraries.
