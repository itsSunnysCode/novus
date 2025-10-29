# Button Component

## Overview

Whether the button is disabled and non-interactive

## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `disabled` | `boolean /** Size of the button (extra small to extra large) */` | `-` | The disabled property |
| `size` | `"xs" \| "s" \| "m" \| "l" \| "xl" /** Visual style of the button, e.g., positive for success, warning for caution */` | `-` | The size property |
| `appearance` | ` \| "default" \| "positive" \| "negative" \| "warning" \| "contrast" \| "ai" \| "upgrade"; // NOTE: AI Appearance works only for Primary type /** Displays a loading spinner if true */` | `-` | The appearance property |
| `loading` | `boolean /** Additional CSS classes for custom styling */` | `-` | The loading property |
| `className` | `string /** Defines the button's type, e.g., primary for main actions */` | `-` | The className property |
| `type` | `"primary" \| "secondary" \| "tertiary" /** If set, the button will render as an anchor tag linking to this URL */` | `-` | The type property |
| `href` | `string /** If set, the button will render as an anchor tag linking to this URL */` | `-` | The href property |
| `onClick` | `(), can be text, elements, or anything renderable */` | `> void /** Content inside the button` | The onClick property |
| `children` | `ReactElement \| string \| Text \| any /** If true, the button will take the full width of its container */` | `-` | The children property |
| `fullWidth` | `boolean /** icon name for the prefix icon */` | `-` | The fullWidth property |
| `prefixIconName` | `string /** icon name for the suffix icon */` | `-` | The prefixIconName property |
| `suffixIconName` | `string` | `-` | The suffixIconName property |

### BaseButtonProps

| Field | Type | Description |
| ----- | ---- | ----------- |
| `disabled` | `boolean` | Whether the button is disabled and non-interactive |
| `size` | `"xs" | "s" | "m" | "l" | "xl"` | Size of the button (extra small to extra large) |
| `loading` | `boolean` | Visual style of the button, e.g., positive for success, warning for caution |
| `className` | `string` | Additional CSS classes for custom styling |
| `type` | `"primary" | "secondary" | "tertiary"` | Defines the button's type, e.g., primary for main actions |
| `href` | `string` | If set, the button will render as an anchor tag linking to this URL |
| `onClick` | `() => void` | If set, the button will render as an anchor tag linking to this URL |
| `children` | `ReactElement | string | Text | any` | Content inside the button, can be text, elements, or anything renderable |
| `fullWidth` | `boolean` | If true, the button will take the full width of its container |
| `prefixIconName` | `string` | icon name for the prefix icon |
| `suffixIconName` | `string` | icon name for the suffix icon |

## Variants

### Primary

Primary variant of the component

```tsx
import { Button } from "novus";

export default function Demo() {
  return (
    <Button type={'primary'} children={'Primary Button'} />
  );
}
```

### Secondary

Secondary variant of the component

```tsx
import { Button } from "novus";

export default function Demo() {
  return (
    <Button type={'secondary'} children={'Secondary Button'} />
  );
}
```

### Tertiary

Tertiary variant of the component

```tsx
import { Button } from "novus";

export default function Demo() {
  return (
    <Button type={'tertiary'} children={'Tertiary Button'} />
  );
}
```

### WithPrefixIcon

WithPrefixIcon variant of the component

```tsx
import { Button } from "novus";

export default function Demo() {
  return (
    <Button type={'primary'} children={'Button with Icon'} prefixIconName={'ic_add'} />
  );
}
```

### WithSuffixIcon

WithSuffixIcon variant of the component

```tsx
import { Button } from "novus";

export default function Demo() {
  return (
    <Button type={'primary'} children={'Button with Icon'} suffixIconName={'ic_favourite'} />
  );
}
```

### Loading

Loading variant of the component

```tsx
import { Button } from "novus";

export default function Demo() {
  return (
    <Button type={'primary'} children={'Loading Button'} loading={true} />
  );
}
```

### Disabled

Disabled variant of the component

```tsx
import { Button } from "novus";

export default function Demo() {
  return (
    <Button type={'primary'} children={'Disabled Button'} disabled={true} />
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
- Use loading states to indicate async operations.

### UX Guidelines

- Provide visual feedback for all user interactions.
- Use appropriate visual states (hover, active, disabled, error).
- Maintain consistent styling across all variants.
- Provide loading feedback for operations that take more than 200ms.

### Default States

- Components should have sensible defaults that work out of the box.
- Only override defaults when necessary for specific use cases.

## Integration Examples

### Basic Usage

Use `Button` in a simple context with essential props.

```tsx
import { Button } from "novus";

export default function Example() {
  return (
    <Button disabled={true} />
  );
}
```

### Interactive Usage

Using `Button` with state management for user interactions.

```tsx
import { useState } from "react";
import { Button } from "novus";

export default function InteractiveExample() {
  const [value, setValue] = useState(null);
  
  return (
    <Button 
      value={value}
      onChange={(newValue) => setValue(newValue)}
    />
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `disabled`, `size`, `appearance`, `loading`, `className`, `type`, `href`, `children`, `fullWidth`, `prefixIconName`, `suffixIconName`.
- **Composition**: This component uses nested interfaces (`BaseButtonProps`) for complex data structures.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
