# Tabs Component

## Overview

The currently active tab value

## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `value` | `string /** Callback function triggered when the tab changes */` | `-` | The value property |
| `onChange` | `(_value: string), e.g., "primary" for main navigation or "secondary" for additional tabs */` | `> void /** Type of tabs` | The onChange property |
| `type` | `"primary" \| "secondary" /** Variant of the tab layout, e.g., "fixed" or "overflow" */` | `-` | The type property |
| `variant` | `"fixed" \| "overflow" /** Size of the tabs, e.g., small ("s") or large ("l") */` | `-` | The variant property |
| `size` | `"s" \| "m" /** Child components (typically `Tab` components) inside the Tabs */` | `-` | The size property |
| `children` | `React.ReactNode /** Additional CSS class for custom styling */` | `-` | The children property |
| `className` | `string /** Optional ID for the Tabs component */` | `-` | The className property |
| `id` | `string /** Optional inline styles to apply to the Tabs component */` | `-` | The id property |
| `style` | `React.CSSProperties /** Optional name for the Tabs component */` | `-` | The style property |
| `name` | `string` | `-` | The name property |

## Variants

### Default

Default variant of the component

```tsx
import { Tabs } from "novus";

export default function Demo() {
  return (
    <Tabs value={'tab1'} onChange={(value) => console.log(value)} />
  );
}
```

### Secondary

Secondary variant of the component

```tsx
import { Tabs } from "novus";

export default function Demo() {
  return (
    <Tabs type={'secondary'} />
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

Use `Tabs` in a simple context with essential props.

```tsx
import { Tabs } from "novus";

export default function Example() {
  return (
    <Tabs value="example" onChange="example" />
  );
}
```

### Interactive Usage

Using `Tabs` with state management for user interactions.

```tsx
import { useState } from "react";
import { Tabs } from "novus";

export default function InteractiveExample() {
  const [value, setValue] = useState(null);
  
  return (
    <Tabs 
      value={value}
      onChange={(newValue) => setValue(newValue)}
    />
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `value`, `type`, `variant`, `size`, `children`, `className`, `id`, `style`, `name`.
- **SSR considerations**: This component may have limitations in server-side rendering environments.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
