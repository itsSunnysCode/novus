# Toggle Component

## Overview

Whether the toggle is checked

## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `checked` | `boolean /** Optional callback triggered when the toggle state changes */` | `-` | The checked property |
| `onChange` | `(_event: React.ChangeEvent<HTMLInputElement>, _isChecked: boolean)` | `> void /** Optional label text to be displayed next to the toggle */` | The onChange property |
| `label` | `string /** Size of the toggle, e.g., small, medium, or large */` | `-` | The label property |
| `size` | `"s" \| "m" \| "l" /** Whether the toggle is disabled and non-interactive */` | `-` | The size property |
| `disabled` | `boolean /** Placement of the label relative to the toggle: "start", "end", "top", or "bottom" */` | `-` | The disabled property |
| `labelPlacement` | `"start" \| "end" \| "top" \| "bottom" /** Additional CSS class for custom styling */` | `-` | The labelPlacement property |
| `className` | `string /** Visual state of the toggle, e.g., error, success, or warning */` | `-` | The className property |
| `state` | `"error" \| "success" \| "warning" /** Validation message displayed when the toggle has an error state */` | `-` | The state property |
| `validationText` | `string /** Optional helper text to provide additional context or instructions */` | `-` | The validationText property |
| `helperText` | `string /** To make background color white */` | `-` | The helperText property |
| `whiteBG` | `boolean [key:string]:any` | `-` | The whiteBG property |

## Variants

### Default

Default variant of the component

```tsx
import { Toggle } from "novus";

export default function Demo() {
  return (
    <Toggle checked={false} label={'Toggle'} />
  );
}
```

### Checked

Checked variant of the component

```tsx
import { Toggle } from "novus";

export default function Demo() {
  return (
    <Toggle checked={true} label={'Toggle'} />
  );
}
```

### Disabled

Disabled variant of the component

```tsx
import { Toggle } from "novus";

export default function Demo() {
  return (
    <Toggle checked={false} label={'Toggle'} disabled={true} />
  );
}
```

### WithFeedback

WithFeedback variant of the component

```tsx
import { Toggle } from "novus";

export default function Demo() {
  return (
    <Toggle checked={false} label={'Toggle'} state={'error'} />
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

Use `Toggle` in a simple context with essential props.

```tsx
import { Toggle } from "novus";

export default function Example() {
  return (
    <Toggle checked={true} onChange={true} />
  );
}
```

### Interactive Usage

Using `Toggle` with state management for user interactions.

```tsx
import { useState } from "react";
import { Toggle } from "novus";

export default function InteractiveExample() {
  const [value, setValue] = useState(null);
  
  return (
    <Toggle 
      value={value}
      onChange={(newValue) => setValue(newValue)}
    />
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `checked`, `label`, `size`, `disabled`, `labelPlacement`, `className`, `state`, `validationText`, `helperText`, `whiteBG`.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
