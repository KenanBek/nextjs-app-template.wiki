# FloatingNav - Floating Navigation Menu

A reusable floating navigation component that appears when scrolling past the table of contents, providing quick access to page sections.

## Preview

![Export-1732227612766](https://github.com/user-attachments/assets/801c0ab7-0679-4d0b-b7f8-d02a53ea945c)

[Demo](https://nextjs-app-templates.vercel.app/components#floatingnav)

## Usage

### Import

`FloatingNav` is located in `@/components/generic/FloatingNav` package.

```tsx
import FloatingNav from "@/components/generic/FloatingNav";
```

### Use

```tsx
// Basic usage
const navItems = {
  "Main Sections": [
    { id: "introduction", label: "Introduction" },
    { id: "getting-started", label: "Getting Started" },
  ],
  "Sub Sections": [
    { id: "installation", label: "Installation" },
    { id: "configuration", label: "Configuration" },
  ],
};

<FloatingNav items={navItems} />;
```

### Props

```typescript
interface NavItem {
  /** HTML id of the section to link to */
  id: string;
  /** Display text for the navigation item */
  label: string;
}

interface NavSection {
  /** Key is section title, value is array of NavItems */
  [key: string]: NavItem[];
}

interface FloatingNavProps {
  /** Navigation structure with sections and items */
  items: NavSection;
}
```

### Features

- Appears automatically when scrolling past table of contents
- Expandable/collapsible navigation menu
- Organized by sections
- Smooth scroll to sections on click
- Responsive design
- Dark mode support
- Accessible button controls
