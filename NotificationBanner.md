# NotificationBanner Component

## Overview

Props for the NotificationBanner component

## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `appearance` | ` \| "warning" \| "default" \| "positive" \| "negative" \| "neutral" \| "upgrade" /** Type of notification (inline, suggestion, or global) */` | `-` | The appearance property |
| `type` | `"inline" \| "suggestion" \| "global" /** Whether to display a close icon on the banner */` | `-` | The type property |
| `showCloseIcon` | `boolean /** Whether to display an icon on the banner */` | `-` | The showCloseIcon property |
| `showIcon` | `boolean /** Label text for the primary action button */` | `-` | The showIcon property |
| `primaryButtonText` | `string /** Label text for the secondary action button */` | `-` | The primaryButtonText property |
| `secondaryButtonText` | `string /** Callback fired when the primary button is clicked */` | `-` | The secondaryButtonText property |
| `onPrimaryClick` | `()` | `> void /** Callback fired when the secondary button is clicked */` | The onPrimaryClick property |
| `onSecondaryClick` | `()` | `> void /** Optional icon name to display on the left side */` | The onSecondaryClick property |
| `iconName` | `string /** Optional title of the notification banner */` | `-` | The iconName property |
| `title` | `string /** Optional descriptive content for the banner */` | `-` | The title property |
| `description` | `string /** Callback function triggered when the banner is closed */` | `-` | The description property |
| `onClose` | `()` | `> void /** Additional CSS class for custom styling */` | The onClose property |
| `className` | `string /** Optional loading state to indicate a spinner or async process */` | `-` | The className property |
| `loading` | `boolean /** Optional prefix icon for the primary button */` | `-` | The loading property |
| `primaryPrefixIconName` | `string /** Optional suffix icon for the primary button */` | `-` | The primaryPrefixIconName property |
| `primarySuffixIconName` | `string /** Optional prefix icon for the secondary button */` | `-` | The primarySuffixIconName property |
| `secondaryPrefixIconName` | `string /** Optional suffix icon for the secondary button */` | `-` | The secondaryPrefixIconName property |
| `secondarySuffixIconName` | `string` | `-` | The secondarySuffixIconName property |

## Variants

### Default

Default variant of the component

```tsx
import { NotificationBanner } from "novus";

export default function Demo() {
  return (
    <NotificationBanner appearance={'default'} type={'suggestion'} title={'Suggestion Title'} />
  );
}
```

### Warning

Warning variant of the component

```tsx
import { NotificationBanner } from "novus";

export default function Demo() {
  return (
    <NotificationBanner appearance={'warning'} title={'Warning Title'} />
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
- Use loading states to indicate async operations.

### UX Guidelines

- Provide visual feedback for all user interactions.
- Use appropriate visual states (hover, active, disabled, error).
- Maintain consistent styling across all variants.
- Provide loading feedback for operations that take more than 200ms.

### Default States

- Components should have sensible defaults that work out of the box.
- Only override defaults when necessary for specific use cases.

## Integration Examples

### Basic Usage

Use `NotificationBanner` in a simple context with essential props.

```tsx
import { NotificationBanner } from "novus";

export default function Example() {
  return (
    <NotificationBanner  />
  );
}
```

### Interactive Usage

Using `NotificationBanner` with state management for user interactions.

```tsx
import { useState } from "react";
import { NotificationBanner } from "novus";

export default function InteractiveExample() {
  const [value, setValue] = useState(null);
  
  return (
    <NotificationBanner 
      value={value}
      onChange={(newValue) => setValue(newValue)}
    />
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `appearance`, `type`, `showCloseIcon`, `showIcon`, `primaryButtonText`, `secondaryButtonText`, `iconName`, `title`, `description`, `className`, `loading`, `primaryPrefixIconName`, `primarySuffixIconName`, `secondaryPrefixIconName`, `secondarySuffixIconName`.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
