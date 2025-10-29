# Pagination Component

## Overview

The `Pagination` component is a core building block of the Novus design system.

## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `id` | `string` | `-` | The id property |
| `name` | `string` | `-` | The name property |
| `total` | `number` | `-` | The total property |
| `defaultPageSize` | `string[] \| number[]` | `-` | The defaultPageSize property |
| `value` | `{ currentActivePage: number; currentPageSize: number` | `-` | The value property |

## Variants

### Default

Default variant of the component

```tsx
import { Pagination } from "novus";

export default function Demo() {
  return (
    <Pagination total={100} value={{ currentActivePage} currentPageSize={10} />
  );
}
```

### LargeDataset

LargeDataset variant of the component

```tsx
import { Pagination } from "novus";

export default function Demo() {
  return (
    <Pagination total={1000} value={{ currentActivePage} currentPageSize={20} />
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

Use `Pagination` in a simple context with essential props.

```tsx
import { Pagination } from "novus";

export default function Example() {
  return (
    <Pagination id="example" name="example" />
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `id`, `name`, `total`, `defaultPageSize`, `value`.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
