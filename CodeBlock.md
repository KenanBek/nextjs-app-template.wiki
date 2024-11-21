# CodeBlock - Syntax Highlighted Code Block

A reusable code block component with syntax highlighting, copy functionality, and dark theme styling.

## Preview

<!-- TODO: Add screenshot of CodeBlock component -->

[Demo](https://nextjs-app-templates.vercel.app/components#codeblock)

## Usage

### Import

`CodeBlock` is located in `@/components/generic/CodeBlock` package.

```tsx
import CodeBlock from "@/components/generic/CodeBlock";
```

### Use

```tsx
// Basic usage
<CodeBlock code="const greeting = 'Hello, World!';" />

// With specific language
<CodeBlock
  code="console.log('Hello, World!');"
  language="javascript"
/>

// With custom className
<CodeBlock
  code="print('Hello, World!')"
  language="python"
  className="my-8"
/>
```

### Props

```typescript
interface CodeBlockProps {
  /** The code to be displayed and highlighted */
  code: string;
  /** Programming language for syntax highlighting (default: 'tsx') */
  language?: string;
  /** Optional CSS classes to add to the container */
  className?: string;
}
```

### Features

- Syntax highlighting using Prism themes
- Copy to clipboard functionality
- Success feedback when code is copied
- Dark theme optimized
- Responsive design
- Custom styling support
