# MenuItem Component

## Overview

Props for an individual MenuItem component.

## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `disabled` | `boolean /** The value associated with this menu item. */` | `-` | The disabled property |
| `value` | `string /** Optional element displayed before the menu item text. */` | `-` | The value property |
| `prefix` | `JSX.Element \| React.ReactElement /** Optional element displayed after the menu item text. */` | `-` | The prefix property |
| `suffix` | `JSX.Element \| React.ReactElement /** Additional supporting text displayed below the main label. */` | `-` | The suffix property |
| `supportingText` | `string /** The main content inside the menu item. */` | `-` | The supportingText property |
| `children` | `JSX.Element \| React.ReactElement \| string /** If this menu item is part of a group, this defines the group label. */` | `-` | The children property |
| `groupLabelText` | `string /** Size of the menu item - small, medium, or large. */` | `-` | The groupLabelText property |
| `size` | `"s" \| "m" \| "l" /** Callback triggered when the menu item is clicked. */` | `-` | The size property |
| `onClick` | `(_event: React.MouseEvent<HTMLDivElement>, _value?: string)` | `> void /** Additional class names for styling. */` | The onClick property |
| `className` | `string /** If true, marks the menu item as selected. */` | `-` | The className property |
| `selected` | `boolean /** Unique identifier for the menu item. */` | `-` | The selected property |
| `id` | `string /** Name attribute for accessibility or form usage. */` | `-` | The id property |
| `name` | `string /** Inline styles for custom styling. */` | `-` | The name property |
| `style` | `React.CSSProperties /** Additional properties for flexibility. */ [key: string]: any` | `-` | The style property |

### MenuItemProps

| Field | Type | Description |
| ----- | ---- | ----------- |
| `disabled` | `boolean` | If true, the menu item will be disabled and non-interactive. |
| `value` | `string` | The value associated with this menu item. |
| `prefix` | `JSX.Element | React.ReactElement` | Optional element displayed before the menu item text. |
| `suffix` | `JSX.Element | React.ReactElement` | Optional element displayed after the menu item text. |
| `supportingText` | `string` | Additional supporting text displayed below the main label. |
| `children` | `JSX.Element | React.ReactElement | string` | The main content inside the menu item. |
| `groupLabelText` | `string` | If this menu item is part of a group, this defines the group label. |
| `size` | `"s" | "m" | "l"` | Size of the menu item - small, medium, or large. |
| `onClick` | `(_event: React.MouseEvent<HTMLDivElement>` | Callback triggered when the menu item is clicked. |
| `_value` | `string) => void` | The _value property |
| `className` | `string` | Additional class names for styling. |
| `selected` | `boolean` | If true, marks the menu item as selected. |
| `id` | `string` | Unique identifier for the menu item. |
| `name` | `string` | Name attribute for accessibility or form usage. |
| `style` | `React.CSSProperties` | Inline styles for custom styling. |
| `key` | `string]: any` | The key property |

## Variants

### Default

Default variant of the component

```tsx
import { MenuItem } from "novus";

export default function Demo() {
  return (
    <MenuItem children={'Menu Item'} value={'item1'} onClick={(event} />
  );
}
```

### WithPrefix

WithPrefix variant of the component

```tsx
import { MenuItem } from "novus";

export default function Demo() {
  return (
    <MenuItem children={'Menu Item with Icon'} value={'item2'} prefix={<Icon name="ic_favourite" size="s" color="neutral" />} />
  );
}
```

### WithSuffix

WithSuffix variant of the component

```tsx
import { MenuItem } from "novus";

export default function Demo() {
  return (
    <MenuItem children={'Menu Item with Suffix'} value={'item3'} suffix={<Icon name="ic_chevron_right" size="s" color="neutral" />} />
  );
}
```

### Selected

Selected variant of the component

```tsx
import { MenuItem } from "novus";

export default function Demo() {
  return (
    <MenuItem children={'Selected Menu Item'} value={'item4'} selected={true} />
  );
}
```

### Disabled

Disabled variant of the component

```tsx
import { MenuItem } from "novus";

export default function Demo() {
  return (
    <MenuItem children={'Disabled Menu Item'} value={'item5'} disabled={true} />
  );
}
```

### WithSupportingText

WithSupportingText variant of the component

```tsx
import { MenuItem } from "novus";

export default function Demo() {
  return (
    <MenuItem children={'Menu Item'} value={'item6'} supportingText={'This is additional supporting text'} />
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

Use `MenuItem` in a simple context with essential props.

```tsx
import { MenuItem } from "novus";

export default function Example() {
  return (
    <MenuItem disabled={true} value="example" />
  );
}
```

### Interactive Usage

Using `MenuItem` with state management for user interactions.

```tsx
import { useState } from "react";
import { MenuItem } from "novus";

export default function InteractiveExample() {
  const [value, setValue] = useState(null);
  
  return (
    <MenuItem 
      value={value}
      onChange={(newValue) => setValue(newValue)}
    />
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `disabled`, `value`, `prefix`, `suffix`, `supportingText`, `children`, `groupLabelText`, `size`, `className`, `selected`, `id`, `name`, `style`.
- **Composition**: This component uses nested interfaces (`MenuItemProps`) for complex data structures.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
