# TableOfContents Component

A responsive table of contents component that organizes navigation links into sections with a clean, modern design.

## Preview

<img width="800" alt="image" src="https://github.com/user-attachments/assets/9481670e-62b7-45e6-8331-06aed6e0c435">

## Usage

### Import

`TableOfContents` is located in `@/components/generic/TableOfContents` package.

```tsx
import TableOfContents from "@/components/generic/TableOfContents";
```

### Use

```tsx
const tocItems = {
  "Getting Started": [
    { id: "installation", label: "Installation" },
    { id: "quick-start", label: "Quick Start" },
  ],
  Components: [
    { id: "buttons", label: "Buttons" },
    { id: "forms", label: "Forms" },
  ],
};

<TableOfContents items={tocItems} />;
```

### Props

```typescript
interface TOCItem {
  /** Unique identifier that matches the section's HTML id */
  id: string;
  /** Display text for the table of contents link */
  label: string;
}

interface TOCItems {
  /** Key is the section name, value is an array of TOC items */
  [section: string]: TOCItem[];
}

interface TableOfContentsProps {
  /** Object containing all table of contents items organized by section */
  items: TOCItems;
}
```

## Features

- Responsive two-column grid layout on larger screens
- Single column on mobile devices
- Section-based organization
- Smooth scroll navigation
- Dark mode support
- Interactive link highlighting
- Clean, modern design with subtle shadow
- Semantic HTML structure

## Styling

The TableOfContents comes with these default styles:

- White background (dark background in dark mode)
- Rounded corners
- Subtle shadow effect
- Responsive grid layout
- Indigo-colored links with hover states
- Consistent spacing and typography
- Section headings with proper hierarchy

## Structure

The component organizes content into:

1. Main heading ("Table of Contents")
2. Grid container for sections
3. Individual sections with:
   - Section heading
   - List of navigation links
   - Interactive link styling

## Demo

https://nextjs-app-templates.vercel.app/components#tableofcontents
