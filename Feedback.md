# Feedback Component

## Overview

The `Feedback` component is a core building block of the Novus design system.

## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `state` | `"default" \| "error" \| "warning" \| "success"` | `-` | The state property |
| `size` | `"s" \| "m" \| "l"` | `-` | The size property |
| `className` | `string` | `-` | The className property |
| `id` | `string` | `-` | The id property |
| `children` | `React.ReactNode` | `-` | The children property |
| `style` | `React.CSSProperties` | `-` | The style property |

### BaseFeedBackProps

| Field | Type | Description |
| ----- | ---- | ----------- |
| `state` | `"default" | "error" | "warning" | "success"` | The state property |
| `size` | `"s" | "m" | "l"` | The size property |
| `className` | `string` | The className property |
| `id` | `string` | The id property |
| `children` | `React.ReactNode` | The children property |
| `style` | `React.CSSProperties` | The style property |

## Variants

### Default

Default variant of the component

```tsx
import { Feedback } from "novus";

export default function Demo() {
  return (
    <Feedback state={'default'} children={'This is a default feedback message.'} />
  );
}
```

### Error

Error variant of the component

```tsx
import { Feedback } from "novus";

export default function Demo() {
  return (
    <Feedback state={'error'} children={'This is an error feedback message.'} />
  );
}
```

### Warning

Warning variant of the component

```tsx
import { Feedback } from "novus";

export default function Demo() {
  return (
    <Feedback state={'warning'} children={'This is a warning feedback message.'} />
  );
}
```

### Success

Success variant of the component

```tsx
import { Feedback } from "novus";

export default function Demo() {
  return (
    <Feedback state={'success'} children={'This is a success feedback message.'} />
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

Use `Feedback` in a simple context with essential props.

```tsx
import { Feedback } from "novus";

export default function Example() {
  return (
    <Feedback  />
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `state`, `size`, `className`, `id`, `children`, `style`.
- **Composition**: This component uses nested interfaces (`BaseFeedBackProps`) for complex data structures.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
