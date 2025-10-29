# Modal Component

## Overview

Props for the BaseModal component.

## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `open` | `boolean /** Defines the type of modal: dialog, acknowledgement, or promotional. */` | `-` | The open property |
| `type` | `"dialog" \| "acknowledgement" \| "promotional" /** Determines the button group type inside the modal. */` | `-` | The type property |
| `buttonGroupType` | `"default" \| "destructive" /** Specifies the modal size. */` | `-` | The buttonGroupType property |
| `size` | `"xs" \| "s" \| "m" \| "l" /** The title displayed in the modal header. */` | `-` | The size property |
| `title` | `string /** Optional icon displayed alongside the title. */` | `-` | The title property |
| `titleIcon` | `ReactNode /** Subtitle content, which can be a string or a React element. */` | `-` | The titleIcon property |
| `subTitle` | `ReactElement \| string /** Additional descriptive text for the modal. */` | `-` | The subTitle property |
| `subText` | `string /** If true, displays the modal header. */` | `-` | The subText property |
| `showHeader` | `boolean /** If true, displays the modal footer. */` | `-` | The showHeader property |
| `showFooter` | `boolean /** If true, shows the close button in the modal. */` | `-` | The showFooter property |
| `showClose` | `boolean /** Custom header content, replaces the default header. */` | `-` | The showClose property |
| `headerSlot` | `ReactElement /** Custom footer content, replaces the default footer. */` | `-` | The headerSlot property |
| `footerSlot` | `ReactElement /** Fully custom footer section, used when `footerSlot` is insufficient. */` | `-` | The footerSlot property |
| `customFooter` | `ReactElement /** Modal body content. */` | `-` | The customFooter property |
| `children` | `ReactElement /** Callback when the modal is closed. */` | `-` | The children property |
| `onClose` | `(_e: MouseEvent)` | `> void /** Callback when the back button is clicked. */` | The onClose property |
| `onBack` | `(_e: MouseEvent)` | `> void /** Configuration for the secondary action button inside the modal. */` | The onBack property |
| `secondaryCTA` | `{ /** The button label. */` | `-` | The secondaryCTA property |
| `text` | `string /** Click event handler for the secondary button. */` | `-` | The text property |
| `onClick` | `(_e: MouseEvent)` | `> void /** Disables the button when set to true. */` | The onClick property |
| `disabled` | `boolean /** Custom content inside the button. */` | `-` | The disabled property |
| `children` | `ReactElement /** Additional class names for styling. */` | `-` | The children property |
| `className` | `string` | `-` | The className property |

### BaseModalProps

| Field | Type | Description |
| ----- | ---- | ----------- |
| `open` | `boolean` | Controls the visibility of the modal. |
| `type` | `"dialog" | "acknowledgement" | "promotional"` | Defines the type of modal: dialog, acknowledgement, or promotional. |
| `buttonGroupType` | `"default" | "destructive"` | Determines the button group type inside the modal. |
| `size` | `"xs" | "s" | "m" | "l"` | Specifies the modal size. |
| `title` | `string` | The title displayed in the modal header. |
| `titleIcon` | `ReactNode` | Optional icon displayed alongside the title. |
| `subTitle` | `ReactElement | string` | Subtitle content, which can be a string or a React element. |
| `subText` | `string` | Additional descriptive text for the modal. |
| `showHeader` | `boolean` | If true, displays the modal header. |
| `showFooter` | `boolean` | If true, displays the modal footer. |
| `showClose` | `boolean` | If true, shows the close button in the modal. |
| `headerSlot` | `ReactElement` | Custom header content, replaces the default header. |
| `footerSlot` | `ReactElement` | Custom footer content, replaces the default footer. |
| `customFooter` | `ReactElement` | Fully custom footer section, used when `footerSlot` is insufficient. |
| `children` | `ReactElement` | Modal body content. |
| `onClose` | `(_e: MouseEvent) => void` | Callback when the modal is closed. |
| `onBack` | `(_e: MouseEvent) => void` | Callback when the back button is clicked. |
| `text` | `string` | Configuration for the secondary action button inside the modal. |
| `onClick` | `(_e: MouseEvent) => void` | Click event handler for the secondary button. |
| `disabled` | `boolean` | Disables the button when set to true. |
| `children` | `ReactElement` | Custom content inside the button. |
| `className` | `string` | Additional class names for styling. |

## Variants

### Default

Default usage of the component.

```tsx
import { Modal } from "novus";

export default function Demo() {
  return (
    <Modal />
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

Use `Modal` in a simple context with essential props.

```tsx
import { Modal } from "novus";

export default function Example() {
  return (
    <Modal open={true} />
  );
}
```

### Interactive Usage

Using `Modal` with state management for user interactions.

```tsx
import { useState } from "react";
import { Modal } from "novus";

export default function InteractiveExample() {
  const [value, setValue] = useState(null);
  
  return (
    <Modal 
      value={value}
      onChange={(newValue) => setValue(newValue)}
    />
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `open`, `type`, `buttonGroupType`, `size`, `title`, `titleIcon`, `subTitle`, `subText`, `showHeader`, `showFooter`, `showClose`, `headerSlot`, `footerSlot`, `customFooter`, `children`, `secondaryCTA`, `text`, `disabled`, `children`, `className`.
- **Composition**: This component uses nested interfaces (`BaseModalProps`) for complex data structures.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
