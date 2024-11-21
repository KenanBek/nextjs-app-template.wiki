# ScrollIndicator - Page Scroll Progress Bar

A reusable scroll progress indicator component that shows how far the user has scrolled down the page.

## Preview

<!-- TODO: Add screenshot of ScrollIndicator component -->

[Demo](https://nextjs-app-templates.vercel.app/components#scrollindicator)

## Usage

### Import

`ScrollIndicator` is located in `@/components/generic/ScrollIndicator` package.

```tsx
import ScrollIndicator from "@/components/generic/ScrollIndicator";
```

### Use

```tsx
// Basic usage - typically placed at the top of your layout
<ScrollIndicator />
```

### Features

- Shows a progress bar indicating scroll position
- Smooth animations using CSS transitions
- Performance optimized with throttled scroll handling
- Automatically calculates scroll percentage
- Responsive to window resizing
- Dark mode support
- ARIA attributes for accessibility
- Fixed positioning at top of viewport
- Minimal impact on performance with passive scroll listener
