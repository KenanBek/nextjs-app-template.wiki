# ThemeToggle - Theme Switching Component

A reusable theme toggle component that provides light/dark mode switching functionality with cross-window/tab synchronization.

## Preview

![Export-1732226480452](https://github.com/user-attachments/assets/5ece3a26-e0fa-4166-bac8-86aa3fc1f771)

[Demo](https://nextjs-app-templates.vercel.app/components#themetoggle)

## Usage

### Import

`ThemeToggle` is located in `@/components/generic/ThemeToggle` package.

```tsx
import ThemeToggle from "@/components/generic/ThemeToggle";
```

### Use

```tsx
// Basic usage
<ThemeToggle />
```

### Configuration

This component requires the `darkMode: "class"` setting in your Tailwind configuration:

```ts
// tailwind.config.ts
export default {
  // ...
  darkMode: "class",
  // ...
};
```

### Features

- Automatically detects and applies system theme preference
- Persists theme choice in localStorage
- Synchronizes theme across multiple instances in the same window
- Synchronizes theme across different windows/tabs
- Provides smooth transition between themes
- Accessible button with aria-label

### Implementation Details

The component:

- Uses a button that toggles between light/dark mode
- Applies theme by setting a class on the document root element
- Stores the current theme in localStorage
- Uses custom events to sync theme across component instances
- Listens to storage events to sync across windows/tabs
- Shows a moon icon in light mode and sun icon in dark mode
