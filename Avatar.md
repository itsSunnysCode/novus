# Avatar Component

## Overview

Size of the avatar, e.g., extra small ("xs"), small ("s"), medium ("m"), large ("l"), extra large ("xl")

## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `size` | `"xs" \| "s" \| "m" \| "l" \| "xl" /** Type of avatar content: "text", "icon", or "image" */` | `-` | The size property |
| `type` | `"text" \| "icon" \| "image" /**icon name to display inside the avatar */` | `-` | The type property |
| `iconName` | `string /** Whether the avatar is clickable */` | `-` | The iconName property |
| `isClickable` | `boolean /** Callback function triggered when the avatar is clicked */` | `-` | The isClickable property |
| `onClick` | `(_ev: MouseEvent<HTMLSpanElement>)` | `> void /** Link to the image for the avatar when the kind is "image" */` | The onClick property |
| `imageURL` | `string /** Name associated with the avatar */` | `-` | The imageURL property |
| `avatarName` | `string /** Whether the avatar is disabled and non-interactive */` | `-` | The avatarName property |
| `disabled` | `boolean /** Additional CSS class for custom styling */` | `-` | The disabled property |
| `className` | `string /** Index signature to allow other dynamic properties */ [key: string]: any /** Status indicator for the avatar. */` | `-` | The className property |
| `status` | `"online" \| "dnd" \| "offline"` | `-` | The status property |

### BaseAvatarProps

| Field | Type | Description |
| ----- | ---- | ----------- |
| `size` | `"xs" | "s" | "m" | "l" | "xl"` | Size of the avatar, e.g., extra small ("xs"), small ("s"), medium ("m"), large ("l"), extra large ("xl") |
| `type` | `"text" | "icon" | "image"` | Type of avatar content: "text", "icon", or "image" |
| `iconName` | `string` | icon name to display inside the avatar |
| `isClickable` | `boolean` | Whether the avatar is clickable |
| `onClick` | `(_ev: MouseEvent<HTMLSpanElement>) => void` | Callback function triggered when the avatar is clicked |
| `imageURL` | `string` | Link to the image for the avatar when the kind is "image" |
| `avatarName` | `string` | Name associated with the avatar |
| `disabled` | `boolean` | Whether the avatar is disabled and non-interactive |
| `className` | `string` | Additional CSS class for custom styling |
| `status` | `"online" | "dnd" | "offline"` | Index signature to allow other dynamic properties |

## Variants

### Text

Text variant of the component

```tsx
import { Avatar } from "novus";

export default function Demo() {
  return (
    <Avatar type={'text'} avatarName={'John Doe'} />
  );
}
```

### Icon

Icon variant of the component

```tsx
import { Avatar } from "novus";

export default function Demo() {
  return (
    <Avatar type={'icon'} iconName={'add'} />
  );
}
```

### Image

Image variant of the component

```tsx
import { Avatar } from "novus";

export default function Demo() {
  return (
    <Avatar type={'image'} imageURL={'https} />
  );
}
```

### WithStatus

WithStatus variant of the component

```tsx
import { Avatar } from "novus";

export default function Demo() {
  return (
    <Avatar type={'text'} avatarName={'Jane Doe'} status={'online'} />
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

Use `Avatar` in a simple context with essential props.

```tsx
import { Avatar } from "novus";

export default function Example() {
  return (
    <Avatar  />
  );
}
```

### Interactive Usage

Using `Avatar` with state management for user interactions.

```tsx
import { useState } from "react";
import { Avatar } from "novus";

export default function InteractiveExample() {
  const [value, setValue] = useState(null);
  
  return (
    <Avatar 
      value={value}
      onChange={(newValue) => setValue(newValue)}
    />
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `size`, `type`, `iconName`, `isClickable`, `imageURL`, `avatarName`, `disabled`, `className`, `status`.
- **Composition**: This component uses nested interfaces (`BaseAvatarProps`) for complex data structures.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
