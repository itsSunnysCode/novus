# Badge Component

## Overview

Content inside the badge, can be a string or number

## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `children` | `string \| number /** Size of the badge, e.g., small, medium, large, or extra small */` | `-` | The children property |
| `size` | `"xs" \| "s" \| "m" \| "l" /** Optional icon to be displayed inside the badge */` | `-` | The size property |
| `iconName` | `string /** Visual state of the badge, e.g., error, success, warning, neutral, or default */` | `-` | The iconName property |
| `state` | `"default" \| "success" \| "error" \| "warning" \| "neutral" /** Whether the badge emphasis is subtle or intense */` | `-` | The state property |
| `emphasis` | `"subtle" \| "intense" /** Additional CSS class for custom styling */` | `-` | The emphasis property |
| `className` | `string /** Optional click handler for the badge */` | `-` | The className property |
| `onClick` | `()` | `> void` | The onClick property |

## Variants

### Default

Default variant of the component

```tsx
import { Badge } from "novus";

export default function Demo() {
  return (
    <Badge children={'Default Badge'} />
  );
}
```

### WithIcon

WithIcon variant of the component

```tsx
import { Badge } from "novus";

export default function Demo() {
  return (
    <Badge children={'Badge with Icon'} iconName={'ic_add'} />
  );
}
```

### Intense

Intense variant of the component

```tsx
import { Badge } from "novus";

export default function Demo() {
  return (
    <Badge children={'Intense Badge'} emphasis={'intense'} />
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

Use `Badge` in a simple context with essential props.

```tsx
import { Badge } from "novus";

export default function Example() {
  return (
    <Badge children="example" />
  );
}
```

### Interactive Usage

Using `Badge` with state management for user interactions.

```tsx
import { useState } from "react";
import { Badge } from "novus";

export default function InteractiveExample() {
  const [value, setValue] = useState(null);
  
  return (
    <Badge 
      value={value}
      onChange={(newValue) => setValue(newValue)}
    />
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `children`, `size`, `iconName`, `state`, `emphasis`, `className`.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
