# UploadDropZone Component

## Overview



## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `allowedFileTypes` | `string /** Maximum file size in MB; files exceeding this will trigger an error */` | `-` | The allowedFileTypes property |
| `maxSizeInMB` | `number /** Callback for file selection; receives File or File[] and returns a success flag */` | `-` | The maxSizeInMB property |
| `onFileSelect` | `(_files: File \| File[])` | `> Promise<boolean> /** Allow selection of multiple files if true */` | The onFileSelect property |
| `allowMultipleFiles` | `boolean /** Custom content rendered inside the upload area */` | `-` | The allowMultipleFiles property |
| `children` | `React.ReactNode /** Title displayed in the drag-and-drop area */` | `-` | The children property |
| `title` | `string /** Description of supported formats and requirements */` | `-` | The title property |
| `description` | `string /** Whether the upload area is disabled (prevents interaction) */` | `-` | The description property |
| `disabled` | `boolean /** Callback triggered on drag-over event */` | `-` | The disabled property |
| `onDragOver` | `(_e: DragEvent<HTMLDivElement>)` | `> void /** Callback triggered on drag-leave event */` | The onDragOver property |
| `onDragLeave` | `(_e: DragEvent<HTMLDivElement>)` | `> void /** Callback triggered on mouse-enter event */` | The onDragLeave property |
| `onMouseEnter` | `(_e: MouseEvent<HTMLDivElement>)` | `> void /** Callback triggered on mouse-leave event */` | The onMouseEnter property |
| `onMouseLeave` | `(_e: MouseEvent<HTMLDivElement>)` | `> void /** Callback triggered when an error occurs */` | The onMouseLeave property |
| `onError` | `(_error: Error)` | `> void /** Callback to upload a file via URL */` | The onError property |
| `onUploadFileViaURL` | `(_url: string); otherwise block layout */` | `> void /** Display inline if true` | The onUploadFileViaURL property |
| `inline` | `boolean` | `-` | The inline property |

## Variants

### Default

Default usage of the component.

```tsx
import { UploadDropZone } from "novus";

export default function Demo() {
  return (
    <UploadDropZone />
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

Use `UploadDropZone` in a simple context with essential props.

```tsx
import { UploadDropZone } from "novus";

export default function Example() {
  return (
    <UploadDropZone allowedFileTypes="example" maxSizeInMB={0} />
  );
}
```

### Interactive Usage

Using `UploadDropZone` with state management for user interactions.

```tsx
import { useState } from "react";
import { UploadDropZone } from "novus";

export default function InteractiveExample() {
  const [value, setValue] = useState(null);
  
  return (
    <UploadDropZone 
      value={value}
      onChange={(newValue) => setValue(newValue)}
    />
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `allowedFileTypes`, `maxSizeInMB`, `allowMultipleFiles`, `children`, `title`, `description`, `disabled`, `inline`.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
