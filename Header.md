# Header Component

A responsive navigation header component with support for mobile menu, theme toggle, and customizable navigation links.

## Preview

![image](https://github.com/user-attachments/assets/155af20f-21fe-46e7-8c82-4e7d8fecbb6d)

## Usage

### Import

`Header` is located in `@/components/project/Header` package.

```tsx
import Header from "@/components/project/Header";
```

### Use

```tsx
// Default usage with default links from app config
<Header />

// Custom navigation links
<Header
  links={[
    { href: "/about", label: "About" },
    { href: "/contact", label: "Contact" }
  ]}
/>
```

### Props

```typescript
interface HeaderProps {
  /** Optional array of navigation links to override default links from app.config */
  links?: {
    href: string;
    label: string;
  }[];
}
```

## Features

- Responsive design with mobile menu
- Dark mode support with theme toggle
- Customizable navigation links
- Logo with configurable text and link
- Call-to-action button
- Smooth transitions and hover effects

## Preview

![image](https://github.com/user-attachments/assets/155af20f-21fe-46e7-8c82-4e7d8fecbb6d)

The Header component includes:

1. Logo section (left)
2. Navigation links (center)
3. Theme toggle and CTA button (right)
4. Hamburger menu for mobile view
5. Expandable mobile menu with all navigation items

## Mobile Menu

The mobile menu appears on smaller screens and includes:

- Hamburger menu toggle
- Expandable navigation links
- Theme toggle
- CTA button

## Demo

https://nextjs-app-templates.vercel.app/components#header

## Configuration

The header can be configured through the `app.config.ts` file:

```typescript
header: {
  links: [
    { href: "/", label: "Home" },
    { href: "/components", label: "Components" },
    // Add more links as needed
  ];
}
```
