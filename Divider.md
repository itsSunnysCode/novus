# Divider Component

## Overview

Optional content to display inside the divider, can be a string, number, or React element

## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `children` | `string \| number \| ReactNode /** Additional CSS class for custom styling */` | `-` | The children property |
| `className` | `string /** Optional label to be displayed on the divider */` | `-` | The className property |
| `label` | `string /** to make label bold or not*/` | `-` | The label property |
| `bold` | `boolean /** Orientation of the divider, either "horizontal" or "vertical" */` | `-` | The bold property |
| `orientation` | `"horizontal" \| "vertical" /** Whether the divider should have a dashed style or normal style*/` | `-` | The orientation property |
| `lineType` | `"dashed" \| "normal" /** Whether the divider should have an intense appearance */` | `-` | The lineType property |
| `emphasis` | `"intense" \| "subtle" /** to make label visible or not*/` | `-` | The emphasis property |
| `withLabel` | `boolean [key: string]: any` | `-` | The withLabel property |

### BaseDividerProps

| Field | Type | Description |
| ----- | ---- | ----------- |
| `children` | `string | number | ReactNode` | Optional content to display inside the divider, can be a string, number, or React element |
| `className` | `string` | Additional CSS class for custom styling |
| `label` | `string` | Optional label to be displayed on the divider |
| `bold` | `boolean` | to make label bold or not |
| `orientation` | `"horizontal" | "vertical"` | Orientation of the divider, either "horizontal" or "vertical" |
| `lineType` | `"dashed" | "normal"` | Whether the divider should have a dashed style or normal style |
| `emphasis` | `"intense" | "subtle"` | Whether the divider should have an intense appearance |
| `withLabel` | `boolean` | to make label visible or not |
| `key` | `string]: any` | The key property |

## Variants

### Default

Default variant of the component

```tsx
import { Divider } from "novus";

export default function Demo() {
  return (
    <Divider orientation={'horizontal'} label={'Divider'} lineType={'normal'} />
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

Use `Divider` in a simple context with essential props.

```tsx
import { Divider } from "novus";

export default function Example() {
  return (
    <Divider children="example" className="example" />
  );
}
```

### Interactive Usage

Using `Divider` with state management for user interactions.

```tsx
import { useState } from "react";
import { Divider } from "novus";

export default function InteractiveExample() {
  const [value, setValue] = useState(null);
  
  return (
    <Divider 
      value={value}
      onChange={(newValue) => setValue(newValue)}
    />
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `children`, `className`, `label`, `bold`, `orientation`, `lineType`, `emphasis`, `withLabel`.
- **Composition**: This component uses nested interfaces (`BaseDividerProps`) for complex data structures.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
