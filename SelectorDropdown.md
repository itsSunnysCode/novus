# SelectorDropdown Component

## Overview

Label displayed on the dropdown

## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `label` | `string /** If true, the dropdown is disabled */` | `-` | The label property |
| `disabled` | `boolean /** Optional prefix icon name */` | `-` | The disabled property |
| `prefixIconName` | `string /** If true, the dropdown opens by default */` | `-` | The prefixIconName property |
| `defaultOpen` | `boolean /** Array of options available in the dropdown */` | `-` | The defaultOpen property |
| `options` | `OptionProps[] /** Dropdown size: small, medium, or large */` | `-` | The options property |
| `size` | `"s" \| "m" \| "l" /** Custom width for the dropdown menu */` | `-` | The size property |
| `menuWidth` | `number /** Callback when an option is selected */` | `-` | The menuWidth property |
| `onChange` | `(_option: OptionProps)` | `> void /** Selected value in the dropdown */` | The onChange property |
| `value` | `OptionProps \| undefined /** props for the  menu*/` | `-` | The value property |
| `menuProps` | `MenuProps` | `-` | The menuProps property |

## Variants

### Default

Default usage of the component.

```tsx
import { SelectorDropdown } from "novus";

export default function Demo() {
  return (
    <SelectorDropdown />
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

Use `SelectorDropdown` in a simple context with essential props.

```tsx
import { SelectorDropdown } from "novus";

export default function Example() {
  return (
    <SelectorDropdown label="example" disabled={true} />
  );
}
```

### Interactive Usage

Using `SelectorDropdown` with state management for user interactions.

```tsx
import { useState } from "react";
import { SelectorDropdown } from "novus";

export default function InteractiveExample() {
  const [value, setValue] = useState(null);
  
  return (
    <SelectorDropdown 
      value={value}
      onChange={(newValue) => setValue(newValue)}
    />
  );
}
```

### Form Integration

Integrate `SelectorDropdown` within a form with proper validation and submission.

```tsx
import { SelectorDropdown } from "novus";

export default function FormExample() {
  const handleSubmit = (e) => {
    e.preventDefault();
    // Handle form submission
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <SelectorDropdown name="field" required />
      <button type="submit">Submit</button>
    </form>
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `label`, `disabled`, `prefixIconName`, `defaultOpen`, `options`, `size`, `menuWidth`, `value`, `menuProps`.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
