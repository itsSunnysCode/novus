# CounterBadge Component

## Overview

Content inside the badge, can be a number or string

## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `content` | `number \| string /** Size of the badge, e.g., extra small, small, medium, or large */` | `-` | The content property |
| `size` | `"xxs" \| "xs" \| "s" \| "m" \| "l" /** Appearance style of the badge, e.g., default, success, warning, or error */` | `-` | The size property |
| `appearance` | `"default" \| "success" \| "warning" \| "error" /** Whether the badge emphasis is subtle or intense */` | `-` | The appearance property |
| `emphasis` | `"subtle" \| "intense" /** Whether the badge is clickable */` | `-` | The emphasis property |
| `isClickable` | `boolean /** Whether the badge is disabled and non-interactive */` | `-` | The isClickable property |
| `disabled` | `boolean /** Additional CSS class for custom styling */` | `-` | The disabled property |
| `className` | `string` | `-` | The className property |

## Variants

### Default

Default variant of the component

```tsx
import { CounterBadge } from "novus";

export default function Demo() {
  return (
    <CounterBadge content={'99+'} />
  );
}
```

### Intense

Intense variant of the component

```tsx
import { CounterBadge } from "novus";

export default function Demo() {
  return (
    <CounterBadge content={'10'} emphasis={'intense'} />
  );
}
```

### Clickable

Clickable variant of the component

```tsx
import { CounterBadge } from "novus";

export default function Demo() {
  return (
    <CounterBadge content={'5'} isClickable={true} />
  );
}
```

## Accessibility Features

- **Keyboard navigation**: Full keyboard support for interactive elements.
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

Use `CounterBadge` in a simple context with essential props.

```tsx
import { CounterBadge } from "novus";

export default function Example() {
  return (
    <CounterBadge content="example" />
  );
}
```

### Interactive Usage

Using `CounterBadge` with state management for user interactions.

```tsx
import { useState } from "react";
import { CounterBadge } from "novus";

export default function InteractiveExample() {
  const [value, setValue] = useState(null);
  
  return (
    <CounterBadge 
      value={value}
      onChange={(newValue) => setValue(newValue)}
    />
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `content`, `size`, `appearance`, `emphasis`, `isClickable`, `disabled`, `className`.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
