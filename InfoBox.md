# InfoBox Component

A simple container component that provides a clean, card-like presentation for content with consistent styling and dark mode support.

## Preview

<img width="800" alt="image" src="https://github.com/user-attachments/assets/e46568a5-0a78-402b-86a8-0a8b0e5c8101">

The InfoBox component creates a white (or dark in dark mode) container with padding, rounded corners, and a subtle shadow to highlight important content.

## Usage

### Import

`InfoBox` is located in `@/components/generic/InfoBox` package.

```tsx
import InfoBox from "@/components/generic/InfoBox";
```

### Use

```tsx
// Basic usage
<InfoBox>
  <p>Your content goes here</p>
</InfoBox>

// With multiple elements
<InfoBox>
  <h2>Important Information</h2>
  <p>This is some important content that needs to stand out.</p>
  <ul>
    <li>Point 1</li>
    <li>Point 2</li>
  </ul>
</InfoBox>
```

### Props

```typescript
interface InfoBoxProps {
  /** Content to be displayed inside the box */
  children: React.ReactNode;
  /** Optional CSS classes to add to the container */
  className?: string;
}
```

## Features

- Clean, modern design with consistent padding
- Responsive width with maximum constraint
- Automatic dark mode support
- Subtle shadow effect
- Rounded corners
- Centered layout with margin control
- Flexible content support

## Styling

The InfoBox comes with these default styles:

- Maximum width: 5xl (64rem)
- Horizontal auto margins for centering
- Padding: 2rem (sides), 3rem (top/bottom)
- Rounded corners
- Shadow effect
- White background (dark gray in dark mode)
- Responsive text color

## Demo

https://nextjs-app-templates.vercel.app/components#infobox
