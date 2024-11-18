# CTAButton - Call to Action Button

Generic call-to-action button with URL and other props.

## Preview

<img width="800" alt="image" src="https://github.com/user-attachments/assets/1b3bf81a-9f0e-4b3f-96f4-72542d5df37c">

## Usage

### Import

`CTAButton` is located in `@/components/generic/CTAButton` package.

```tsx
import CTAButton from "@/components/generic/CTAButton";
```

### Use

```tsx
// Default
<CTAButton href="#">Default Button</CTAButton>

// Alternative button
<CTAButton href="#" variant="secondary">Secondary Button</CTAButton>

// Custom style
<CTAButton href="#" className="bg-pink-600 hover:bg-pink-700 dark:bg-pink-500 dark:hover:bg-pink-600 dark:text-white">
  Custom Style
</CTAButton>
```

### Props

```typescript
interface CTAButtonProps {
  /** URL that the button links to */
  href: string;
  /** Content to display inside the button */
  children: ReactNode;
  /** Optional CSS classes to add to the button */
  className?: string;
  /** Button style variant - 'primary' (default) or 'secondary' */
  variant?: "primary" | "secondary";
}
```

## Demo

https://nextjs-app-templates.vercel.app/components#ctabutton
