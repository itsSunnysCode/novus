# Breadcrumb Component

## Overview

An array of breadcrumb items, each containing text, an optional link, and an active status

## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `items` | `{ /** Text to display for the breadcrumb item */` | `-` | The items property |
| `text` | `string /** Optional link to navigate to when the item is clicked */` | `-` | The text property |
| `link` | `string /** Indicates whether this item is the active breadcrumb (i.e., the current page) */` | `-` | The link property |
| `active` | `boolean` | `-` | The active property |

## Variants

### Default

Default usage of the component.

```tsx
import { Breadcrumb } from "novus";

export default function Demo() {
  return (
    <Breadcrumb />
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

Use `Breadcrumb` in a simple context with essential props.

```tsx
import { Breadcrumb } from "novus";

export default function Example() {
  return (
    <Breadcrumb text="example" />
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `items`, `text`, `link`, `active`.
- **SSR considerations**: This component may have limitations in server-side rendering environments.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
