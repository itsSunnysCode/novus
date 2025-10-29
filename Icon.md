# Icon Component

## Overview



## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `name` | `string /** * Different predefined colors of the icon for different scenario usages. */` | `-` | The name property |
| `color` | ` \| "brand" \| "brand-secondary" \| "neutral" \| "neutral-secondary" \| "white" \| "disabled" \| "caution" \| "success" \| "critical" /** * The size of the different icons. */` | `-` | The color property |
| `size` | `"xxs" \| "xs" \| "s" \| "m" \| "l" \| "xl" \| "xxl" /** * If `true`, the icon's colors will be replaced by their inverse counterpart. */` | `-` | The size property |
| `inverse` | `boolean /** * If `true`, the icon will have background. */` | `-` | The inverse property |
| `background` | `boolean /** * Additional CSS classes for custom styling of the icon. */` | `-` | The background property |
| `className` | `string` | `-` | The className property |
| `tabIndex` | `number` | `-` | The tabIndex property |

## Variants

### Default

Default variant of the component

```tsx
import { Icon } from "novus";

export default function Demo() {
  return (
    <Icon name={'ic_favourite'} color={'brand'} size={'m'} />
  );
}
```

### WithBackground

WithBackground variant of the component

```tsx
import { Icon } from "novus";

export default function Demo() {
  return (
    <Icon name={'ic_favourite'} color={'brand'} size={'m'} />
  );
}
```

### Inverse

Inverse variant of the component

```tsx
import { Icon } from "novus";

export default function Demo() {
  return (
    <Icon name={'ic_favourite'} color={'brand'} size={'m'} />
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

Use `Icon` in a simple context with essential props.

```tsx
import { Icon } from "novus";

export default function Example() {
  return (
    <Icon name="example" />
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `name`, `color`, `size`, `inverse`, `background`, `className`, `tabIndex`.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
