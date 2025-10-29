# Radio Component

## Overview

Whether the radio button is checked

## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `checked` | `boolean /** Optional callback triggered when the radio button state changes */` | `-` | The checked property |
| `onChange` | `( _event: \| React.ChangeEvent<HTMLInputElement> \| React.MouseEvent<HTMLSpanElement \| HTMLLabelElement>` | `-` | The onChange property |
| `_event` | ` \| React.ChangeEvent<HTMLInputElement> \| React.MouseEvent<HTMLSpanElement \| HTMLLabelElement>` | `-` | The _event property |
| `_isChecked` | `boolean )` | `> void /** Optional label text to be displayed next to the radio button */` | The _isChecked property |
| `label` | `string /** Size of the radio button, e.g., small, medium, or large */` | `-` | The label property |
| `size` | `"s" \| "m" \| "l" /** Whether the radio button is disabled and non-interactive */` | `-` | The size property |
| `disabled` | `boolean /** Placement of the label relative to the radio button: "start", "end", "top", or "bottom" */` | `-` | The disabled property |
| `labelPlacement` | `"start" \| "end" \| "top" \| "bottom" /** Visual state of the radio button, e.g., error, warning, or success */` | `-` | The labelPlacement property |
| `state` | `"error" \| "warning" \| "success" /** Validation message displayed when the radio button has an error/success/warning state */` | `-` | The state property |
| `validationText` | `string /** Optional helper text to provide additional context or instructions */` | `-` | The validationText property |
| `helperText` | `string /** Additional CSS class for custom styling */` | `-` | The helperText property |
| `className` | `string /** To make background color white */` | `-` | The className property |
| `whiteBG` | `boolean` | `-` | The whiteBG property |

## Variants

### Default

Default variant of the component

```tsx
import { Radio } from "novus";

export default function Demo() {
  return (
    <Radio checked={false} label={'Radio Button'} />
  );
}
```

### Checked

Checked variant of the component

```tsx
import { Radio } from "novus";

export default function Demo() {
  return (
    <Radio checked={true} label={'Radio Button'} />
  );
}
```

### Disabled

Disabled variant of the component

```tsx
import { Radio } from "novus";

export default function Demo() {
  return (
    <Radio checked={false} label={'Radio Button'} disabled={true} />
  );
}
```

### WithFeedback

WithFeedback variant of the component

```tsx
import { Radio } from "novus";

export default function Demo() {
  return (
    <Radio checked={false} label={'Radio Button'} state={'error'} />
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

Use `Radio` in a simple context with essential props.

```tsx
import { Radio } from "novus";

export default function Example() {
  return (
    <Radio checked={true} />
  );
}
```

### Interactive Usage

Using `Radio` with state management for user interactions.

```tsx
import { useState } from "react";
import { Radio } from "novus";

export default function InteractiveExample() {
  const [value, setValue] = useState(null);
  
  return (
    <Radio 
      value={value}
      onChange={(newValue) => setValue(newValue)}
    />
  );
}
```

### Form Integration

Integrate `Radio` within a form with proper validation and submission.

```tsx
import { Radio } from "novus";

export default function FormExample() {
  const handleSubmit = (e) => {
    e.preventDefault();
    // Handle form submission
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <Radio name="field" required />
      <button type="submit">Submit</button>
    </form>
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `checked`, `onChange`, `_event`, `label`, `size`, `disabled`, `labelPlacement`, `state`, `validationText`, `helperText`, `className`, `whiteBG`.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
