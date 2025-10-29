# Tab Component

## Overview

Props for the Tab component.

## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `value` | `string /** The label text displayed on the tab. */` | `-` | The value property |
| `label` | `string /** The name of the prefix icon to be displayed before the label. */` | `-` | The label property |
| `prefixIconName` | `string /* name of the prefix icon color */` | `-` | The prefixIconName property |
| `prefixIconColor` | `"brand" \| "brand-secondary" \| "neutral" \| "neutral-secondary" \| "white" \| "disabled" \| "caution" \| "success" \| "critical" /** Determines if the tab is currently active. */` | `-` | The prefixIconColor property |
| `isActive` | `boolean /** Callback function triggered when the tab is clicked. */` | `-` | The isActive property |
| `onClick` | `(_value: string)` | `> void /** Specifies the tab type: "primary" (default) or "secondary". */` | The onClick property |
| `type` | `"primary" \| "secondary" /** An array of menu items associated with the tab. */` | `-` | The type property |
| `menuItems` | `MenuItemProps[] /** Defines the size of the tab: "s" (small) or "l" (large). */` | `-` | The menuItems property |
| `size` | `"s" \| "l" /** Badge configuration for the tab. */` | `-` | The size property |
| `badge` | `{ /** Content to be displayed inside the badge. */` | `-` | The badge property |
| `content` | `any /** Determines whether the badge is visible. */` | `-` | The content property |
| `show` | `boolean` | `-` | The show property |

## Variants

### Default

Default usage of the component.

```tsx
import { Tab } from "novus";

export default function Demo() {
  return (
    <Tab />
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

Use `Tab` in a simple context with essential props.

```tsx
import { Tab } from "novus";

export default function Example() {
  return (
    <Tab value="example" label="example" />
  );
}
```

### Interactive Usage

Using `Tab` with state management for user interactions.

```tsx
import { useState } from "react";
import { Tab } from "novus";

export default function InteractiveExample() {
  const [value, setValue] = useState(null);
  
  return (
    <Tab 
      value={value}
      onChange={(newValue) => setValue(newValue)}
    />
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `value`, `label`, `prefixIconName`, `prefixIconColor`, `isActive`, `type`, `menuItems`, `size`, `badge`, `content`, `show`.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
