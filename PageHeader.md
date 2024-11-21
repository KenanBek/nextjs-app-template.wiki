# PageHeader - Page Header Component

A reusable page header component that displays a title, optional subtitle with link, description, and optional children content.

## Preview

<img width="800" alt="image" src="https://github.com/user-attachments/assets/75ca8ee8-9819-43be-a7c8-6ad3bfaf0146">

[Demo](https://nextjs-app-templates.vercel.app/components#pageheader)

## Usage

### Import

`PageHeader` is located in `@/components/generic/PageHeader` package.

```tsx
import PageHeader from "@/components/generic/PageHeader";
```

### Use

```tsx
// Basic usage
<PageHeader
  title="Welcome"
  description="This is a description of the page"
/>

// With subtitle
<PageHeader
  title="Welcome"
  subTitle="Section"
  description="This is a description of the page"
/>

// With linked subtitle
<PageHeader
  title="Welcome"
  subTitle="Back to Home"
  subTitleLink="/"
  description="This is a description of the page"
/>

// With children content
<PageHeader
  title="Welcome"
  description="This is a description of the page"
>
  <button>Additional Content</button>
</PageHeader>
```

### Props

```typescript
interface PageHeaderProps {
  /** Main title of the page */
  title: string;
  /** Optional subtitle text */
  subTitle?: string;
  /** Optional URL for making the subtitle clickable */
  subTitleLink?: string;
  /** Description text below the title */
  description: string;
  /** Optional content to render below the description */
  children?: React.ReactNode;
}
```
