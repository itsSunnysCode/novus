# SelectorTabs Component

## Overview

Label text or custom React node to display as the option's label

## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `label` | `string\|ReactNode` | `-` | The label property |
| `prefixIcon` | `ReactNode` | `-` | The prefixIcon property |
| `suffixIcon` | `ReactNode` | `-` | The suffixIcon property |
| `value` | `string` | `-` | The value property |
| `disabled` | `boolean` | `-` | The disabled property |

## Variants

### Default

Default variant of the component

```tsx
import { SelectorTabs } from "novus";

export default function Demo() {
  return (
    <SelectorTabs options={options} value={'option1'} onOptionClick={(event} />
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

Use `SelectorTabs` in a simple context with essential props.

```tsx
import { SelectorTabs } from "novus";

export default function Example() {
  return (
    <SelectorTabs label="example" />
  );
}
```

### Interactive Usage

Using `SelectorTabs` with state management for user interactions.

```tsx
import { useState } from "react";
import { SelectorTabs } from "novus";

export default function InteractiveExample() {
  const [value, setValue] = useState(null);
  
  return (
    <SelectorTabs 
      value={value}
      onChange={(newValue) => setValue(newValue)}
    />
  );
}
```

### Form Integration

Integrate `SelectorTabs` within a form with proper validation and submission.

```tsx
import { SelectorTabs } from "novus";

export default function FormExample() {
  const handleSubmit = (e) => {
    e.preventDefault();
    // Handle form submission
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <SelectorTabs name="field" required />
      <button type="submit">Submit</button>
    </form>
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `label`, `prefixIcon`, `suffixIcon`, `value`, `disabled`.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
