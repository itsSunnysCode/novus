# FormStep Component

## Overview



## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `index` | `number /** Label displayed for the step */` | `-` | The index property |
| `label` | `string /** Marks the step as completed (optional) */` | `-` | The label property |
| `completed` | `boolean /** Unique value associated with the step */` | `-` | The completed property |
| `value` | `string /** Indicates if the step is active (optional) */` | `-` | The value property |
| `active` | `boolean /** Step size: small ('s') or large ('l') (optional) */` | `-` | The active property |
| `size` | `"s" \| "l" /** Callback when the step is clicked (optional) */` | `-` | The size property |
| `onClick` | `(_val: string)` | `> void /** Additional class names for custom styling (optional) */` | The onClick property |
| `className` | `string /** Disables the step and prevents interaction (optional) */` | `-` | The className property |
| `disabled` | `boolean` | `-` | The disabled property |

## Variants

### Default

Default usage of the component.

```tsx
import { FormStep } from "novus";

export default function Demo() {
  return (
    <FormStep />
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
- Validate inputs before submission.

### Performance

- Avoid unnecessary re-renders by memoizing callback functions when used in lists.
- Use appropriate loading states for async operations.

### UX Guidelines

- Provide visual feedback for all user interactions.
- Use appropriate visual states (hover, active, disabled, error).
- Maintain consistent styling across all variants.
- Show validation errors clearly and immediately.

### Default States

- Components should have sensible defaults that work out of the box.
- Only override defaults when necessary for specific use cases.

## Integration Examples

### Basic Usage

Use `FormStep` in a simple context with essential props.

```tsx
import { FormStep } from "novus";

export default function Example() {
  return (
    <FormStep index={0} label="example" />
  );
}
```

### Interactive Usage

Using `FormStep` with state management for user interactions.

```tsx
import { useState } from "react";
import { FormStep } from "novus";

export default function InteractiveExample() {
  const [value, setValue] = useState(null);
  
  return (
    <FormStep 
      value={value}
      onChange={(newValue) => setValue(newValue)}
    />
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `index`, `label`, `completed`, `value`, `active`, `size`, `className`, `disabled`.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
