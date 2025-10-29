# Checkbox Component

## Overview

Whether the checkbox is checked

## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `checked` | `boolean /** Optional callback triggered when the checkbox state changes */` | `-` | The checked property |
| `onChange` | `(_arg: React.ChangeEvent<HTMLInputElement> \| React.MouseEvent<HTMLSpanElement \| HTMLLabelElement>)` | `> void /** Optional label text to be displayed next to the checkbox */` | The onChange property |
| `label` | `string /** Size of the checkbox, e.g., small, medium, or large */` | `-` | The label property |
| `size` | `"s" \| "m" \| "l" /** Whether the checkbox is disabled and non-interactive */` | `-` | The size property |
| `disabled` | `boolean /** Whether the checkbox is in an indeterminate state (neither checked nor unchecked) */` | `-` | The disabled property |
| `indeterminate` | `boolean /** Placement of the label relative to the checkbox: "start", "end", "top", or "bottom" */` | `-` | The indeterminate property |
| `labelPlacement` | `"start" \| "end" \| "top" \| "bottom" /** Visual state of the checkbox, e.g., error, success, or warning */` | `-` | The labelPlacement property |
| `state` | `"error" \| "success" \| "warning" /** Validation message displayed when the checkbox has an error state */` | `-` | The state property |
| `validationText` | `string /** Optional helper text to provide additional context or instructions */` | `-` | The validationText property |
| `helperText` | `string /** Additional CSS classes for custom styling */` | `-` | The helperText property |
| `className` | `string /** Optional inline styles to apply to the checkbox */` | `-` | The className property |
| `style` | `CSSProperties \| undefined /** To make background color white */` | `-` | The style property |
| `whiteBG` | `boolean [key:string]:any` | `-` | The whiteBG property |

## Variants

### Default

Default variant of the component

```tsx
import { Checkbox } from "novus";

export default function Demo() {
  return (
    <Checkbox checked={false} label={'Checkbox'} />
  );
}
```

### Checked

Checked variant of the component

```tsx
import { Checkbox } from "novus";

export default function Demo() {
  return (
    <Checkbox checked={true} label={'Checkbox'} />
  );
}
```

### Indeterminate

Indeterminate variant of the component

```tsx
import { Checkbox } from "novus";

export default function Demo() {
  return (
    <Checkbox indeterminate={true} label={'Checkbox'} />
  );
}
```

### Disabled

Disabled variant of the component

```tsx
import { Checkbox } from "novus";

export default function Demo() {
  return (
    <Checkbox checked={false} label={'Checkbox'} disabled={true} />
  );
}
```

### WithFeedback

WithFeedback variant of the component

```tsx
import { Checkbox } from "novus";

export default function Demo() {
  return (
    <Checkbox checked={false} label={'Checkbox'} state={'error'} />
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

Use `Checkbox` in a simple context with essential props.

```tsx
import { Checkbox } from "novus";

export default function Example() {
  return (
    <Checkbox checked={true} />
  );
}
```

### Interactive Usage

Using `Checkbox` with state management for user interactions.

```tsx
import { useState } from "react";
import { Checkbox } from "novus";

export default function InteractiveExample() {
  const [value, setValue] = useState(null);
  
  return (
    <Checkbox 
      value={value}
      onChange={(newValue) => setValue(newValue)}
    />
  );
}
```

### Form Integration

Integrate `Checkbox` within a form with proper validation and submission.

```tsx
import { Checkbox } from "novus";

export default function FormExample() {
  const handleSubmit = (e) => {
    e.preventDefault();
    // Handle form submission
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <Checkbox name="field" required />
      <button type="submit">Submit</button>
    </form>
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `checked`, `label`, `size`, `disabled`, `indeterminate`, `labelPlacement`, `state`, `validationText`, `helperText`, `className`, `style`, `whiteBG`.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
