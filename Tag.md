# Tag Component

## Overview

Defines the type of tag, determining its visual style and behavior

## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `type` | `"dismissible" \| "feature" \| "editable" \| "selectable" /** Content inside the button, can be text, elements, or anything renderable */` | `-` | The type property |
| `children` | `ReactElement \| string \| Text \| any /** If true, the tag is disabled and cannot be interacted with */` | `-` | The children property |
| `disabled` | `boolean /** Callback function triggered when the close button is clicked */` | `-` | The disabled property |
| `onDismiss` | `(_event: React.MouseEvent<HTMLButtonElement \| HTMLSpanElement>)` | `> void /** Callback function triggered when the main edit icon is clicked */` | The onDismiss property |
| `onEdit` | `(_event: React.MouseEvent<HTMLButtonElement \| HTMLSpanElement>)` | `> void /** Callback function for selectable tag */` | The onEdit property |
| `onSelect` | `(_event: React.MouseEvent<HTMLButtonElement \| HTMLSpanElement>)` | `> void /** Additional CSS classes for custom styling of the tag */` | The onSelect property |
| `className` | `string /** Defines the size of the tag, e.g., small, medium, or large */` | `-` | The className property |
| `size` | `"xs" \| "s" \| "m" \| "l" /** Optional icon to display at the start of the tag */` | `-` | The size property |
| `prefixIconName` | `string /** Optional icon to display at the end of the tag */` | `-` | The prefixIconName property |
| `suffixIconName` | `string /** Text content to display inside the tag */` | `-` | The suffixIconName property |
| `text` | `string /** Any additional props */ [key: string]: any` | `-` | The text property |
| `selected` | `boolean` | `-` | The selected property |

## Variants

### Feature

Feature variant of the component

```tsx
import { Tag } from "novus";

export default function Demo() {
  return (
    <Tag type={'feature'} text={'Feature Tag'} />
  );
}
```

### Dismissible

Dismissible variant of the component

```tsx
import { Tag } from "novus";

export default function Demo() {
  return (
    <Tag type={'dismissible'} text={'Dismissible Tag'} />
  );
}
```

### Editable

Editable variant of the component

```tsx
import { Tag } from "novus";

export default function Demo() {
  return (
    <Tag type={'editable'} text={'Editable Tag'} />
  );
}
```

### Selectable

Selectable variant of the component

```tsx
import { Tag } from "novus";

export default function Demo() {
  return (
    <Tag type={'selectable'} text={'Selectable Tag'} />
  );
}
```

## Accessibility Features

- **ARIA attributes**: The component implements appropriate ARIA roles and attributes for screen reader support.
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

Use `Tag` in a simple context with essential props.

```tsx
import { Tag } from "novus";

export default function Example() {
  return (
    <Tag children="example" />
  );
}
```

### Interactive Usage

Using `Tag` with state management for user interactions.

```tsx
import { useState } from "react";
import { Tag } from "novus";

export default function InteractiveExample() {
  const [value, setValue] = useState(null);
  
  return (
    <Tag 
      value={value}
      onChange={(newValue) => setValue(newValue)}
    />
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `type`, `children`, `disabled`, `className`, `size`, `prefixIconName`, `suffixIconName`, `text`, `selected`.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
