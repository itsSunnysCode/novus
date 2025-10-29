# Spinner Component

## Overview

Size of the spinner component: "xs", "s", "m", or "l"

## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `size` | `"xs" \| "s" \| "m" \| "l" /** Placement of the label relative to the spinner: "start", "end", "top", or "bottom" */` | `-` | The size property |
| `labelPlacement` | `"start" \| "end" \| "top" \| "bottom" /** Optional label to display with the spinner */` | `-` | The labelPlacement property |
| `label` | `string /** Additional CSS classes for custom styling */` | `-` | The label property |
| `className` | `string /** Spinner emphasis type: "subtle" or "intense" */` | `-` | The className property |
| `emphasis` | `"subtle" \| "intense"` | `-` | The emphasis property |

### BaseSpinnerProps

| Field | Type | Description |
| ----- | ---- | ----------- |
| `size` | `"xs" | "s" | "m" | "l"` | Size of the spinner component: "xs", "s", "m", or "l" |
| `labelPlacement` | `"start" | "end" | "top" | "bottom"` | Placement of the label relative to the spinner: "start", "end", "top", or "bottom" |
| `label` | `string` | Optional label to display with the spinner |
| `className` | `string` | Additional CSS classes for custom styling |
| `emphasis` | `"subtle" | "intense"` | Spinner emphasis type: "subtle" or "intense" |

## Variants

### Default

Default variant of the component

```tsx
import { Spinner } from "novus";

export default function Demo() {
  return (
    <Spinner size={'m'} />
  );
}
```

### WithLabel

WithLabel variant of the component

```tsx
import { Spinner } from "novus";

export default function Demo() {
  return (
    <Spinner size={'m'} label={'Loading...'} />
  );
}
```

### Intense

Intense variant of the component

```tsx
import { Spinner } from "novus";

export default function Demo() {
  return (
    <Spinner size={'m'} emphasis={'intense'} />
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
- Use loading states to indicate async operations.

### UX Guidelines

- Provide visual feedback for all user interactions.
- Use appropriate visual states (hover, active, disabled, error).
- Maintain consistent styling across all variants.
- Provide loading feedback for operations that take more than 200ms.

### Default States

- Components should have sensible defaults that work out of the box.
- Only override defaults when necessary for specific use cases.

## Integration Examples

### Basic Usage

Use `Spinner` in a simple context with essential props.

```tsx
import { Spinner } from "novus";

export default function Example() {
  return (
    <Spinner  />
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `size`, `labelPlacement`, `label`, `className`, `emphasis`.
- **Composition**: This component uses nested interfaces (`BaseSpinnerProps`) for complex data structures.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
