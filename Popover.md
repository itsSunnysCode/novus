# Popover Component

## Overview



## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `open` | `boolean /** * Callback triggered when the popover requests to close. */` | `-` | The open property |
| `onClose` | `()` | `> void /** * Optional position of the popover relative to the trigger element. * Defaults to `'bottom-left'`. */` | The onClose property |
| `position` | `PopoverPosition /** * The trigger element or content that the popover is attached to. */` | `-` | The position property |
| `children` | `ReactNode /** * The content to be displayed inside the popover. */` | `-` | The children property |
| `popoverContent` | `ReactNode /** * Optional offset in pixels to adjust the popover's position. * Defaults to 8. */` | `-` | The popoverContent property |
| `offset` | `number /** * If true, disables body scroll when popover is open. */` | `-` | The offset property |
| `scrollLock` | `boolean` | `-` | The scrollLock property |

## Variants

### Default

Default usage of the component.

```tsx
import { Popover } from "novus";

export default function Demo() {
  return (
    <Popover />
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

Use `Popover` in a simple context with essential props.

```tsx
import { Popover } from "novus";

export default function Example() {
  return (
    <Popover open={true} />
  );
}
```

### Interactive Usage

Using `Popover` with state management for user interactions.

```tsx
import { useState } from "react";
import { Popover } from "novus";

export default function InteractiveExample() {
  const [value, setValue] = useState(null);
  
  return (
    <Popover 
      value={value}
      onChange={(newValue) => setValue(newValue)}
    />
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `open`, `position`, `children`, `popoverContent`, `offset`, `scrollLock`.
- **SSR considerations**: This component may have limitations in server-side rendering environments.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
