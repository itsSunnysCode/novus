# IconButton Component

## Overview

Name of the icon to be displayed inside the button

## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `iconName` | `string /** Defines the button type, e.g., "primary", "secondary", or "tertiary" */` | `-` | The iconName property |
| `type` | `"primary" \| "secondary" \| "tertiary" /** Predefined sizes for the button: extra small ("xs"), small ("s"), medium ("m"), large ("l"), or extra large ("xl") */` | `-` | The type property |
| `size` | `"xl" \| "s" \| "m" \| "l" \| "xs" /** Whether the button should have an inverse style */` | `-` | The size property |
| `inverse` | `boolean /** Appearance style of the button, e.g., "positive", "negative", "default", or "warning" */` | `-` | The inverse property |
| `appearance` | `"default" \| "positive" \| "negative" \| "warning" /** Whether the button is in a selected state */` | `-` | The appearance property |
| `selected` | `boolean /** Additional CSS class for custom styling */` | `-` | The selected property |
| `className` | `string /** as button is disabled or not */` | `-` | The className property |
| `disabled` | `boolean /** Callback function triggered when the button is clicked */` | `-` | The disabled property |
| `onClick` | `React.MouseEventHandler<any> /** Index signature to allow other dynamic properties */ [key: string]: any` | `-` | The onClick property |

## Variants

### Default

Default usage of the component.

```tsx
import { IconButton } from "novus";

export default function Demo() {
  return (
    <IconButton />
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

Use `IconButton` in a simple context with essential props.

```tsx
import { IconButton } from "novus";

export default function Example() {
  return (
    <IconButton iconName="example" />
  );
}
```

### Interactive Usage

Using `IconButton` with state management for user interactions.

```tsx
import { useState } from "react";
import { IconButton } from "novus";

export default function InteractiveExample() {
  const [value, setValue] = useState(null);
  
  return (
    <IconButton 
      value={value}
      onChange={(newValue) => setValue(newValue)}
    />
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `iconName`, `type`, `size`, `inverse`, `appearance`, `selected`, `className`, `disabled`, `onClick`.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
