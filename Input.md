# Input Component

## Overview

Any additional props

## Component API

### Props

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |

## Variants

### WithValidation

WithValidation variant of the component

```tsx
import { Input } from "novus";

export default function Demo() {
  return (
    <Input type={'text'} label={'Input with Validation'} placeholder={'Enter text'} />
  );
}
```

### WithTooltip

WithTooltip variant of the component

```tsx
import { Input } from "novus";

export default function Demo() {
  return (
    <Input type={'text'} label={'Input with Tooltip'} placeholder={'Enter text'} />
  );
}
```

### NumberInput

NumberInput variant of the component

```tsx
import { Input } from "novus";

export default function Demo() {
  return (
    <Input type={'number'} label={'Number Input'} value={0} />
  );
}
```

### PasswordInput

PasswordInput variant of the component

```tsx
import { Input } from "novus";

export default function Demo() {
  return (
    <Input type={'password'} label={'Password Input'} placeholder={'Enter password'} />
  );
}
```

### OTPInput

OTPInput variant of the component

```tsx
import { Input } from "novus";

export default function Demo() {
  return (
    <Input type={'otp'} label={'OTP Input'} value={''} />
  );
}
```

### Disabled

Disabled variant of the component

```tsx
import { Input } from "novus";

export default function Demo() {
  return (
    <Input type={'text'} label={'Disabled Input'} placeholder={'This input is disabled'} />
  );
}
```

### ReadOnly

ReadOnly variant of the component

```tsx
import { Input } from "novus";

export default function Demo() {
  return (
    <Input type={'text'} label={'Read Only Input'} placeholder={'This input is read-only'} />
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

Use `Input` in a simple context with essential props.

```tsx
import { Input } from "novus";

export default function Example() {
  return (
    <Input  />
  );
}
```

### Form Integration

Integrate `Input` within a form with proper validation and submission.

```tsx
import { Input } from "novus";

export default function FormExample() {
  const handleSubmit = (e) => {
    e.preventDefault();
    // Handle form submission
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <Input name="field" required />
      <button type="submit">Submit</button>
    </form>
  );
}
```

## Technical Notes

- **Theming**: The component respects Novus theme tokens and can be customized via CSS custom properties.
- **TypeScript**: Full TypeScript support with exported prop types for type safety.
