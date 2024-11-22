Welcome to the Next.js App Template wiki!

This wiki page serves as a guide to help you understand and use the components and features of Next.js App Template.

[Home] · [Repository] · [Preview Website] · [Preview Components]

## Getting Started

First, clone the repository:

```bash
git clone https://github.com/KenanBek/nextjs-app-template.git
```

You can also clone with another name:

```bash
git clone https://github.com/KenanBek/nextjs-app-template.git my-project
```

Switch to the project directory and install the dependencies:

```bash
npm install
```

Finally, start the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

## Components

Components are the building blocks of Next.js App Template. They are designed to be used in a variety of projects. All components are split into **generic** and **project** components.

### Generic Components

Reusable components that can be used in any project and in other project components.

Primary difference between generic and project specific components is that **generic components do not use data from project's configuration (title, description, etc).**

Generic components must be standalone and not use any project or other generic components.

#### List of generic components

- [PageHeader](PageHeader)
- [TableOfContents](TableOfContents)
- [InfoBox](InfoBox)
- [CTAButton](CTAButton)
- [ThemeToggle](ThemeToggle)
- [CodeBlock](CodeBlock)
- [FloatingNav](FloatingNav)
- [ScrollIndicator](ScrollIndicator)

### Project Components

Components that use data from project's configuration.

Primary difference between generic and project specific components is that **project specific components use data from project's configuration (title, description, links, etc).**

Additionally, project components can use **generic components** as well. Whereas generic components must not use project or other generic components.

#### List of project components

- [Header](Header)
- [Footer](Footer)

## Configuration

The **Next.js App Template** uses a centralized configuration system defined in the `config` directory. The configuration structure is typed using TypeScript, making it type-safe and easy to maintain.

### Configuration Files

- `config/app.config.types.ts` - Contains TypeScript interfaces defining the configuration structure
- `config/app.config.ts` - Contains the actual configuration implementation

### Configuration Structure

The main configuration object includes the following properties:

```typescript
{
  name: string;        // Application name
  title: string;       // Page title
  description: string; // Application description
  logo: {
    text: string;      // Logo text
    href: string;      // Logo link URL
  };
  header: {
    links: Array<{     // Navigation links in header
      href: string;    // Link URL
      label: string;   // Link text
    }>;
  };
  footer: {
    title: string;     // Footer title
    description: string; // Footer description
    links: {           // Footer link sections
      [section: string]: Array<{
        href: string;  // Link URL
        label: string; // Link text
      }>;
    };
  };
}
```

### Using Configuration

You can import and use the configuration in any component:

```tsx
import appConfig from "@/config/app.config";

export default function MyComponent() {
  return (
    <div>
      <h1>{appConfig.title}</h1>
      <p>{appConfig.description}</p>
    </div>
  );
}
```

### Best Practices

1. **Project Components**: Use configuration in project-specific components to maintain consistency across the application.

2. **Generic Components**: Avoid using configuration directly in generic components to keep them reusable across different projects.

3. **Type Safety**: Always use the TypeScript interfaces when extending the configuration to maintain type safety.

4. **Configuration Updates**: When updating the configuration structure, make sure to:
   - Update the types in `app.config.types.ts`
   - Update the implementation in `app.config.ts`
   - Update any components that rely on the changed configuration

[Home]: https://github.com/KenanBek/nextjs-app-template/wiki
[Repository]: https://github.com/KenanBek/nextjs-app-template
[Preview Website]: https://nextjs-app-templates.vercel.app/
[Preview Components]: https://nextjs-app-templates.vercel.app/components
