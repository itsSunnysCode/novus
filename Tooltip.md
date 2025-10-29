# Tooltip Component

## Overview

Content to display inside the tooltip, can be a string or React element

## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `tooltipContent` | `string \| ReactElement /** Element that the tooltip wraps around (optional) */` | `-` | The tooltipContent property |
| `children` | `ReactElement /** Position of the tooltip relative to the target element: "left", "right", "top", or "bottom" */` | `-` | The children property |
| `position` | `"left" \| "right" \| "top" \| "bottom" /** Position of the tooltip's tip relative to the target: "start", "center", or "end" */` | `-` | The position property |
| `tipPosition` | `"start" \| "center" \| "end" /** Additional CSS class for custom styling */` | `-` | The tipPosition property |
| `className` | `string` | `-` | The className property |

## Variants

### Default

Default usage of the component.

```tsx
import { Tooltip } from "novus";

export default function Demo() {
  return (
    <Tooltip />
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

Use `Tooltip` in a simple context with essential props.

```tsx
import { Tooltip } from "novus";

export default function Example() {
  return (
    <Tooltip tooltipContent="example" />
  );
}
```

### Interactive Usage

Using `Tooltip` with state management for user interactions.

```tsx
import { useState } from "react";
import { Tooltip } from "novus";

export default function InteractiveExample() {
  const [value, setValue] = useState(null);
  
  return (
    <Tooltip 
      value={value}
      onChange={(newValue) => setValue(newValue)}
    />
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `tooltipContent`, `children`, `position`, `tipPosition`, `className`.
- **SSR considerations**: This component may have limitations in server-side rendering environments.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
