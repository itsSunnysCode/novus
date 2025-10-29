# Shimmer Component

## Overview

Specifies the shape of the shimmer effect

## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `variant` | `"text" \| "circle" \| "rectangular" \| "rounded" /** Type of animation for the shimmer effect */` | `-` | The variant property |
| `animation` | `"pulse" \| "wave" /** height for the shimmer effect */` | `-` | The animation property |
| `height` | `string /** width for the shimmer effect */` | `-` | The height property |
| `width` | `string /** The color at the start of the shimmer animation */` | `-` | The width property |
| `startColor` | `string /** The color at the end of the shimmer animation */` | `-` | The startColor property |
| `endColor` | `string /** Duration of the shimmer animation in milliseconds */` | `-` | The endColor property |
| `animationDuration` | `number /** Number of times the animation should run, or 'infinite' for continuous looping as default*/` | `-` | The animationDuration property |
| `animationIterationCount` | `number` | `-` | The animationIterationCount property |

## Variants

### Rectangular

Rectangular variant of the component

```tsx
import { Shimmer } from "novus";

export default function Demo() {
  return (
    <Shimmer variant={'rectangular'} width={'200px'} height={'100px'} />
  );
}
```

### Circle

Circle variant of the component

```tsx
import { Shimmer } from "novus";

export default function Demo() {
  return (
    <Shimmer variant={'circle'} width={'100px'} height={'100px'} />
  );
}
```

### Text

Text variant of the component

```tsx
import { Shimmer } from "novus";

export default function Demo() {
  return (
    <Shimmer variant={'text'} width={'300px'} height={'20px'} />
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

Use `Shimmer` in a simple context with essential props.

```tsx
import { Shimmer } from "novus";

export default function Example() {
  return (
    <Shimmer  />
  );
}
```

### Interactive Usage

Using `Shimmer` with state management for user interactions.

```tsx
import { useState } from "react";
import { Shimmer } from "novus";

export default function InteractiveExample() {
  const [value, setValue] = useState(null);
  
  return (
    <Shimmer 
      value={value}
      onChange={(newValue) => setValue(newValue)}
    />
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `variant`, `animation`, `height`, `width`, `startColor`, `endColor`, `animationDuration`, `animationIterationCount`.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
