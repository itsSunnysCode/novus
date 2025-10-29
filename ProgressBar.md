# ProgressBar Component

## Overview

defines type of progress bar, if its linear or circular

## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `type` | `"linear" \| "circular" /** If true, the progress component is disabled and non-interactive */` | `-` | The type property |
| `disabled` | `boolean /** The current progress value, typically represented as a percentage (0 to 100) */` | `-` | The disabled property |
| `progress` | `number /** Visual style of the progress component */` | `-` | The progress property |
| `appearance` | `"default" \| "positive" \| "negative" \| "warning" /** Size of the progress component */` | `-` | The appearance property |
| `size` | `"xs" \| "s" \| "m" \| "l" /** Optional label to display with the progress component */` | `-` | The size property |
| `label` | `string /** If true, displays the numeric progress value */` | `-` | The label property |
| `showValue` | `boolean /** ID attribute for the progress component */` | `-` | The showValue property |
| `id` | `string /** Additional CSS classes for custom styling */` | `-` | The id property |
| `className` | `string /** Inline styles to apply to the progress component */` | `-` | The className property |
| `style` | `React.CSSProperties /** Name attribute for the progress component, useful in forms */` | `-` | The style property |
| `name` | `string` | `-` | The name property |

### BaseProgressProps

| Field | Type | Description |
| ----- | ---- | ----------- |
| `type` | `"linear" | "circular"` | defines type of progress bar, if its linear or circular |
| `disabled` | `boolean` | If true, the progress component is disabled and non-interactive |
| `progress` | `number` | The current progress value, typically represented as a percentage (0 to 100) |
| `appearance` | `"default" | "positive" | "negative" | "warning"` | Visual style of the progress component |
| `size` | `"xs" | "s" | "m" | "l"` | Size of the progress component |
| `label` | `string` | Optional label to display with the progress component |
| `showValue` | `boolean` | If true, displays the numeric progress value |
| `id` | `string` | ID attribute for the progress component |
| `className` | `string` | Additional CSS classes for custom styling |
| `style` | `React.CSSProperties` | Inline styles to apply to the progress component |
| `name` | `string` | Name attribute for the progress component, useful in forms |

## Variants

### Linear

Linear variant of the component

```tsx
import { ProgressBar } from "novus";

export default function Demo() {
  return (
    <ProgressBar type={'linear'} progress={50} />
  );
}
```

### Circular

Circular variant of the component

```tsx
import { ProgressBar } from "novus";

export default function Demo() {
  return (
    <ProgressBar type={'circular'} progress={75} />
  );
}
```

### WithLabel

WithLabel variant of the component

```tsx
import { ProgressBar } from "novus";

export default function Demo() {
  return (
    <ProgressBar type={'linear'} progress={30} label={'Loading...'} />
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

Use `ProgressBar` in a simple context with essential props.

```tsx
import { ProgressBar } from "novus";

export default function Example() {
  return (
    <ProgressBar disabled={true} />
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `type`, `disabled`, `progress`, `appearance`, `size`, `label`, `showValue`, `id`, `className`, `style`, `name`.
- **Composition**: This component uses nested interfaces (`BaseProgressProps`) for complex data structures.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
