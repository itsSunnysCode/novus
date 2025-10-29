# FilterPill Component

## Overview



## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `type` | `"default" \| "more" /** Label to display on the filter pill. */` | `-` | The type property |
| `label` | `string /** Optional value displayed inside the pill. */` | `-` | The label property |
| `value` | `ReactNode /** Controls whether the pill is open or closed. */` | `-` | The value property |
| `open` | `boolean /** Callback fired when the pill is clicked. */` | `-` | The open property |
| `onClick` | `(event: MouseEvent<HTMLDivElement>)` | `> void /** Optional callback fired when the clear action is triggered. */` | The onClick property |
| `onClear` | `()` | `> void /** Optional callback fired when the "more" option is clicked. */` | The onClear property |
| `onMore` | `(), disables interaction with the filter pill. */` | `> void /** If true` | The onMore property |
| `disabled` | `boolean` | `-` | The disabled property |

## Variants

### Default

Default variant of the component

```tsx
import { FilterPill } from "novus";

export default function Demo() {
  return (
    <FilterPill type={'default'} label={'Status'} value={'Active'} />
  );
}
```

### More

More variant of the component

```tsx
import { FilterPill } from "novus";

export default function Demo() {
  return (
    <FilterPill type={'more'} label={'More'} open={false} />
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

Use `FilterPill` in a simple context with essential props.

```tsx
import { FilterPill } from "novus";

export default function Example() {
  return (
    <FilterPill label="example" />
  );
}
```

### Interactive Usage

Using `FilterPill` with state management for user interactions.

```tsx
import { useState } from "react";
import { FilterPill } from "novus";

export default function InteractiveExample() {
  const [value, setValue] = useState(null);
  
  return (
    <FilterPill 
      value={value}
      onChange={(newValue) => setValue(newValue)}
    />
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `type`, `label`, `value`, `open`, `disabled`.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
