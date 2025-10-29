# Link Component

## Overview

The URL the link points to.

## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |

## Variants

### Default

Default variant of the component

```tsx
import { Link } from "novus";

export default function Demo() {
  return (
    <Link href={'#'} text={'This is a link'} />
  );
}
```

### Disabled

Disabled variant of the component

```tsx
import { Link } from "novus";

export default function Demo() {
  return (
    <Link disabled={true} />
  );
}
```

### Subtle

Subtle variant of the component

```tsx
import { Link } from "novus";

export default function Demo() {
  return (
    <Link subtle={true} />
  );
}
```

## Accessibility Features

- **Focus management**: Proper focus handling for interactive states.
- **Screen reader support**: Semantic HTML and ARIA labels ensure compatibility with assistive technologies.

## Best Practices

### Content Organization

- Use clear, concise labels and descriptions.
- Group related content logically.
- Maintain consistent spacing and alignment.

### Performance

- Avoid unnecessary re-renders by memoizing callback functions when used in lists.
- Use appropriate loading states for async operations.

### UX Guidelines

- Provide visual feedback for all user interactions.
- Use appropriate visual states (hover, active, disabled, error).
- Maintain consistent styling across all variants.

### Default States

- Components should have sensible defaults that work out of the box.
- Only override defaults when necessary for specific use cases.

## Integration Examples

### Basic Usage

Use `Link` in a simple context with essential props.

```tsx
import { Link } from "novus";

export default function Example() {
  return (
    <Link  />
  );
}
```

## Technical Notes

- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
