# UploadButton Component

## Overview

ID to bind input with label

## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `htmlFor` | `string /** Whether the file input is required */` | `-` | The htmlFor property |
| `required` | `boolean /** Label displayed for the upload button */` | `-` | The required property |
| `label` | `string /** Whether to show a help icon with tooltip */` | `-` | The label property |
| `showHelpIcon` | `boolean /** Text to display in the tooltip */` | `-` | The showHelpIcon property |
| `tooltipText` | `string /** Tooltip position relative to button (bottom \| top \| left \| right) */` | `-` | The tooltipText property |
| `tooltipPosition` | `"bottom" \| "top" \| "left" \| "right" /** Tooltip chevron alignment (start \| center \| end) */` | `-` | The tooltipPosition property |
| `tooltipChevronPosition` | `"start" \| "center" \| "end" /** Visual state of the component (error \| success \| warning \| default) */` | `-` | The tooltipChevronPosition property |
| `state` | `"error" \| "success" \| "warning" \| "default" /** Helper text shown below the button */` | `-` | The state property |
| `helperText` | `string /** Validation text shown below the button in case of error */` | `-` | The helperText property |
| `validationText` | `string /** Primary text shown inside the button */` | `-` | The validationText property |
| `primaryText` | `string /** Optional prefix text shown before primary text */` | `-` | The primaryText property |
| `prefixText` | `string /** Optional suffix text shown after primary text */` | `-` | The prefixText property |
| `suffixText` | `string /** Callback when file(s) are selected; returns Promise<boolean> */` | `-` | The suffixText property |
| `onFileSelect` | `(_files: File \| File[])` | `> Promise<boolean> /** Disable the upload button */` | The onFileSelect property |
| `disabled` | `boolean /** Additional CSS className */` | `-` | The disabled property |
| `className` | `string /** Size of the upload button (s \| m \| l) */` | `-` | The className property |
| `size` | `"s" \| "m" \| "l" /** Maximum allowed file size in MB */` | `-` | The size property |
| `maxSizeInMB` | `number /** Whether multiple files can be selected */` | `-` | The maxSizeInMB property |
| `allowMultipleFiles` | `boolean /** Comma-separated list of allowed file types (e.g. "image/png,image/jpeg") */` | `-` | The allowMultipleFiles property |
| `allowedFileTypes` | `string /** Callback when an error occurs */` | `-` | The allowedFileTypes property |
| `onError` | `(_error: Error)` | `> void` | The onError property |

## Variants

### Default

Default usage of the component.

```tsx
import { UploadButton } from "novus";

export default function Demo() {
  return (
    <UploadButton />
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

Use `UploadButton` in a simple context with essential props.

```tsx
import { UploadButton } from "novus";

export default function Example() {
  return (
    <UploadButton htmlFor="example" required={true} />
  );
}
```

### Interactive Usage

Using `UploadButton` with state management for user interactions.

```tsx
import { useState } from "react";
import { UploadButton } from "novus";

export default function InteractiveExample() {
  const [value, setValue] = useState(null);
  
  return (
    <UploadButton 
      value={value}
      onChange={(newValue) => setValue(newValue)}
    />
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `htmlFor`, `required`, `label`, `showHelpIcon`, `tooltipText`, `tooltipPosition`, `tooltipChevronPosition`, `state`, `helperText`, `validationText`, `primaryText`, `prefixText`, `suffixText`, `disabled`, `className`, `size`, `maxSizeInMB`, `allowMultipleFiles`, `allowedFileTypes`.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
