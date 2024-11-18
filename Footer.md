# Footer Component

A responsive footer component with configurable sections, links, theme toggle, and company information.

## Usage

### Import

`Footer` is located in `@/components/project/Footer` package.

```tsx
import Footer from "@/components/project/Footer";
```

### Use

```tsx
// Default usage with company name from app config
<Footer />

// Custom company name
<Footer companyName="My Company" />
```

### Props

```typescript
interface FooterProps {
  /** Optional company name to override default from app.config */
  companyName?: string;
}
```

## Features

- Responsive layout with flexible grid system
- Dark mode support with theme toggle
- Configurable company information
- Multiple link sections
- Automatic copyright year update
- Customizable description
- Semantic HTML structure

## Preview

The Footer component includes:

1. Company section (left)
   - Company name/logo
   - Description
   - Theme toggle

2. Navigation sections (right)
   - Multiple columns of links
   - Customizable section titles
   - Hover effects on links

3. Copyright section (bottom)
   - Automatic year update
   - Company name

## Mobile Layout

On mobile devices, the footer adjusts to:
- Stack sections vertically
- Maintain readability with appropriate spacing
- Preserve all functionality
- Responsive grid for link sections

## Demo

https://nextjs-app-templates.vercel.app/components#footer

## Configuration

The footer can be configured through the `app.config.ts` file:

```typescript
footer: {
  title: "Company Name",
  description: "Your company description here",
  links: {
    product: [
      { href: "/features", label: "Features" },
      { href: "/pricing", label: "Pricing" }
    ],
    company: [
      { href: "/about", label: "About" },
      { href: "/contact", label: "Contact" }
    ]
  }
}
```

The links object can contain multiple sections, each with its own array of links. Section names will be automatically capitalized in the UI.
