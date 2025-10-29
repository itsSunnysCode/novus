# Typography Component

## Overview

Defines the variant of the typography, determining its size and style

## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `variant` | `"display-2xl" \| "display-xl" \| "display-l" \| "display-m" \| "display-s" \| "display-xs" \| "display-2xs" \| "heading-2xl" \| "heading-xl" \| "heading-l" \| "heading-m" \| "body-2xl-prominent" \| "body-xl-prominent" \| "body-xl" \| "body-l-prominent" \| "body-l" \| "body-m-prominent" \| "body-m" \| "body-s-prominent" \| "body-s" \| "body-xs-prominent" \| "body-xs" /** Defines the HTML tag type to render the text */` | `-` | The variant property |
| `type` | `"h1" \| "h2" \| "h3" \| "h4" \| "h5" \| "h6" \| "p" \| "span" /** Additional CSS classes for custom styling of the typography component */` | `-` | The type property |
| `className` | `string /** The content to display within the typography component, can be text or other elements */` | `-` | The className property |
| `children` | `ReactNode` | `-` | The children property |

## Variants

### Display

Display variant of the component

```tsx
import { Typography } from "novus";

export default function Demo() {
  return (
    <Typography variant={'display-l'} type={'h1'} children={'Display Large'} />
  );
}
```

### Heading

Heading variant of the component

```tsx
import { Typography } from "novus";

export default function Demo() {
  return (
    <Typography variant={'heading-m'} type={'h2'} children={'Heading Medium'} />
  );
}
```

### Body

Body variant of the component

```tsx
import { Typography } from "novus";

export default function Demo() {
  return (
    <Typography variant={'body-m'} type={'p'} children={'This is a paragraph of body text.'} />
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

Use `Typography` in a simple context with essential props.

```tsx
import { Typography } from "novus";

export default function Example() {
  return (
    <Typography  />
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `variant`, `type`, `className`, `children`.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
