# Accordion Component

## Overview

List of accordion items to be rendered.

## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `items` | `AccordionItemProps[] /** Callback triggered when an accordion item is clicked. */` | `-` | The items property |
| `onClick` | `(_e: React.MouseEvent, _data: AccordionItemProps), s, m, l). */` | `> void /** Size of the accordion items (xs` | The onClick property |
| `size` | `"xs" \| "s" \| "m" \| "l" /** Unique identifier for the accordion component. */` | `-` | The size property |
| `id` | `string /** Name attribute for the accordion component. */` | `-` | The id property |
| `name` | `string /** Custom class name for styling the accordion. */` | `-` | The name property |
| `className` | `string /** Inline styles for the accordion component. */` | `-` | The className property |
| `style` | `React.CSSProperties` | `-` | The style property |

## Variants

### Default

Default usage of the component.

```tsx
import { Accordion } from "novus";

export default function Demo() {
  return (
    <Accordion />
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

Use `Accordion` in a simple context with essential props.

```tsx
import { Accordion } from "novus";

export default function Example() {
  return (
    <Accordion  />
  );
}
```

### Interactive Usage

Using `Accordion` with state management for user interactions.

```tsx
import { useState } from "react";
import { Accordion } from "novus";

export default function InteractiveExample() {
  const [value, setValue] = useState(null);
  
  return (
    <Accordion 
      value={value}
      onChange={(newValue) => setValue(newValue)}
    />
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `items`, `size`, `id`, `name`, `className`, `style`.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
