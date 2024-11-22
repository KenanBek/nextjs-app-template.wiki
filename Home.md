Welcome to the Next.js App Template wiki!

This wiki page serves as a guide to help you understand and use the components and features of Next.js App Template.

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
