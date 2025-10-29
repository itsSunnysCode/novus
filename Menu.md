# Menu Component

## Overview

Props for the Menu component.

## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `children` | `JSX.Element \| React.ReactElement \| React.ReactNode /** Additional class names for styling. */` | `-` | The children property |
| `className` | `string /** Controls whether the menu is open or closed. */` | `-` | The className property |
| `isOpen` | `boolean /** Size of the menu - small, medium, or large. */` | `-` | The isOpen property |
| `size` | `"s" \| "m" \| "l" /** Callback triggered when the menu is scrolled. */` | `-` | The size property |
| `onScroll` | `(_event: React.UIEvent<HTMLDivElement>)` | `> void /** Whether to show a search input inside the menu. */` | The onScroll property |
| `showSearch` | `boolean /** Whether to display a footer section in the menu. */` | `-` | The showSearch property |
| `showFooter` | `boolean /** The current value of the search input field. */` | `-` | The showFooter property |
| `searchInput` | `string /** Callback function triggered when the search input changes. */` | `-` | The searchInput property |
| `onSearchInputChange` | `(_e: ChangeEvent<HTMLInputElement>)` | `> void /** Callback function for clearing the menu's selection or input. */` | The onSearchInputChange property |
| `onClear` | `(_e: MouseEvent<HTMLButtonElement>)` | `> void /** Callback function for applying selected options. */` | The onClear property |
| `onApply` | `(_e: MouseEvent<HTMLButtonElement>)` | `> void /*input props for the search field ie. input field */` | The onApply property |
| `searchInputProps` | `InputProps /** Additional properties for flexibility. */ [key: string]: any /*** Title to be displayed at the top of the menu header.*/` | `-` | The searchInputProps property |
| `title` | `string /** * Navigation links to be shown in the menu header. * Typically used to display breadcrumb or menu structure. */` | `-` | The title property |
| `navLinks` | `NavLink[] /** Callback triggered when the back button is clicked. */` | `-` | The navLinks property |
| `onBack` | `(_e: MouseEvent)` | `> void /** * Callback triggered when a breadcrumb item is clicked. * Used to handle navigation through a hierarchical structure. */` | The onBack property |
| `onBreadcrumbItem` | `(_e: MouseEvent)` | `> void` | The onBreadcrumbItem property |

## Variants

### Default

Default variant of the component

```tsx
import { Menu } from "novus";

export default function Demo() {
  return (
    <Menu isOpen={true} size={'m'} showSearch={false} />
  );
}
```

### WithBreadcrumb

WithBreadcrumb variant of the component

```tsx
import { Menu } from "novus";

export default function Demo() {
  return (
    <Menu isOpen={true} size={'m'} showSearch={false} />
  );
}
```

### WithSearchAndFooter

WithSearchAndFooter variant of the component

```tsx
import { Menu } from "novus";

export default function Demo() {
  return (
    <Menu isOpen={true} size={'m'} showSearch={true} />
  );
}
```

### FullFeatured

FullFeatured variant of the component

```tsx
import { Menu } from "novus";

export default function Demo() {
  return (
    <Menu isOpen={true} size={'l'} showSearch={true} />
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

Use `Menu` in a simple context with essential props.

```tsx
import { Menu } from "novus";

export default function Example() {
  return (
    <Menu className="example" />
  );
}
```

### Interactive Usage

Using `Menu` with state management for user interactions.

```tsx
import { useState } from "react";
import { Menu } from "novus";

export default function InteractiveExample() {
  const [value, setValue] = useState(null);
  
  return (
    <Menu 
      value={value}
      onChange={(newValue) => setValue(newValue)}
    />
  );
}
```

## Technical Notes

- **Required props**: The following props are required: `children`, `className`, `isOpen`, `size`, `showSearch`, `showFooter`, `searchInput`, `searchInputProps`, `title`, `navLinks`.
- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
