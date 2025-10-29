# MultiSelect Component

## Overview

Represents an option in the select dropdown.

## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `label` | `string /** The underlying value of the option. */` | `-` | The label property |
| `value` | `string /** If true, the option will be disabled and cannot be selected. */` | `-` | The value property |
| `disabled` | `boolean /** An optional suffix icon or element displayed after the label. */` | `-` | The disabled property |
| `suffix` | `JSX.Element \| React.ReactElement /** Additional supporting text displayed alongside the label. */` | `-` | The suffix property |
| `supportingText` | `string /** If true, the option will be grouped and displayed with a label. */` | `-` | The supportingText property |
| `groupLabelText` | `string /** Custom content inside the option, such as nested elements. */` | `-` | The groupLabelText property |
| `children` | `JSX.Element \| React.ReactElement \| string` | `-` | The children property |

## Variants

### Default

Default usage of the component.

```tsx
import { MultiSelect } from "novus";

export default function Demo() {
  return (
    <MultiSelect />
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

Use `MultiSelect` in a simple context with essential props.

```tsx
import { MultiSelect } from "novus";

export default function Example() {
  return (
    <MultiSelect label="example" value="example" />
  );
}
```

### Form Integration

Integrate `MultiSelect` within a form with proper validation and submission.

```tsx
import { MultiSelect } from "novus";

export default function FormExample() {
  const handleSubmit = (e) => {
    e.preventDefault();
    // Handle form submission
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <MultiSelect name="field" required />
      <button type="submit">Submit</button>
    </form>
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `label`, `value`, `disabled`, `suffix`, `supportingText`, `groupLabelText`, `children`.
- **SSR considerations**: This component may have limitations in server-side rendering environments.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
