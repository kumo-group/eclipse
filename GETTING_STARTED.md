# Getting Started

This guide explains how to install and use **Eclipse**, Kumo's independently distributed design system package.

Eclipse provides reusable UI components, design tokens, and shared styles for React applications. It is published as an independent package and can be consumed by applications without depending on the Kumo monorepo.

## 1. Installation

Install Eclipse from the npm registry:

```bash
pnpm add @kumo-group/eclipse
```

Or use npm:

```bash
npm install @kumo-group/eclipse
```

Or Yarn:

```bash
yarn add @kumo-group/eclipse
```

Eclipse is designed to be installed and upgraded independently of the application consuming it.

## 2. Requirements

Before using Eclipse, make sure your application has:

- React
- React DOM
- Tailwind CSS v4
- A build environment that supports ESM and CSS imports

Eclipse provides component styles and design-system resources, but does not initialize Tailwind CSS for the consuming application.

The application remains responsible for its own Tailwind CSS setup.

## 3. Configure Tailwind CSS

Eclipse uses Tailwind CSS v4.

Install the Tailwind CSS dependencies in your application if they are not already installed:

```bash
pnpm add -D tailwindcss @tailwindcss/postcss
```

Configure PostCSS:

```js
// postcss.config.mjs

export default {
  plugins: {
    "@tailwindcss/postcss": {},
  },
};
```

Import Tailwind CSS and Eclipse styles in your application's global stylesheet:

```css
/* src/styles/globals.css */

@import "tailwindcss";
@import "@kumo-group/eclipse/styles/globals.css";
```

Import the application's global stylesheet from its entry point.

**Important:** Import Tailwind CSS only once in the application. Eclipse's stylesheet extends the application's styling environment; it does not create a separate Tailwind instance.

## 4. Use Components

Import components from the package's public entry point:

```tsx
import { Button } from "@kumo-group/eclipse";

export function Example() {
  return (
    <Button>
      Get started
    </Button>
  );
}
```

Components can also be imported from the dedicated components entry point:

```tsx
import { Button } from "@kumo-group/eclipse/components";
```

Both entry points are part of the published package API.

Prefer public package imports over relative paths into Eclipse's source or build directories.

### Component variants

Components may provide variants and sizes for common interface requirements.

For example:

```tsx
import { Button } from "@kumo-group/eclipse";

export function ButtonExamples() {
  return (
    <div className="flex flex-wrap items-center gap-3">
      <Button variant="default">Default</Button>
      <Button variant="secondary">Secondary</Button>
      <Button variant="outline">Outline</Button>
      <Button variant="ghost">Ghost</Button>
      <Button variant="destructive">Destructive</Button>
    </div>
  );
}
```

Refer to the component's exported TypeScript definitions for its supported properties and variants. The public component API is the source of truth.

## 5. Design Tokens

Eclipse provides shared design tokens for consistent styling across applications.

Tokens are exported from the package root:

```tsx
import { /* token exports */ } from "@kumo-group/eclipse";
```

Use these exports when application logic needs access to design-system values.

For ordinary component styling, prefer the semantic CSS utilities and variables provided by Eclipse's global stylesheet instead of duplicating design values in application code.

Avoid importing token implementation files through internal source paths. Only package exports are supported public interfaces.

## 6. Dark Mode

Eclipse supports the application's dark-mode styling environment.

The consuming application controls when dark mode is enabled. Apply the `dark` class at the appropriate root element in the application:

```tsx
document.documentElement.classList.add("dark");
```

To return to light mode:

```tsx
document.documentElement.classList.remove("dark");
```

Keep theme selection and persistence in the application. Eclipse provides shared styling; it does not impose an application-level theme management solution.

## 7. Build Your Own Components

Applications can build additional components on top of Eclipse.

Reuse Eclipse components and semantic design tokens where possible, so custom UI remains visually consistent with the design system.

For example:

```tsx
import { Button } from "@kumo-group/eclipse";

interface ActionButtonProps {
  label: string;
  onClick?: () => void;
}

export function ActionButton({
  label,
  onClick,
}: ActionButtonProps) {
  return (
    <Button onClick={onClick}>
      {label}
    </Button>
  );
}
```

Keep application-specific components in the application repository. If a component is broadly reusable and belongs to the design system, it can be considered for contribution to Eclipse.

## 8. Public Package API

Eclipse exposes a defined set of package entry points:

| Import path | Purpose |
| --- | --- |
| `@kumo-group/eclipse` | Main public API, including components and tokens |
| `@kumo-group/eclipse/components` | Component exports |
| `@kumo-group/eclipse/components/*` | Individual component modules |
| `@kumo-group/eclipse/styles/*` | Published stylesheets |
| `@kumo-group/eclipse/fonts/*` | Published font assets |
| `@kumo-group/eclipse/postcss.config` | Published PostCSS configuration |

Use these public entry points rather than importing files from `src/`, `dist/`, or other internal directories.

The package's `exports` field defines the supported import paths. Internal files may change between releases without being considered breaking changes to the public API.

## 9. Versioning and Updates

Eclipse is released independently from consuming applications.

Update it through your package manager:

```bash
pnpm update @kumo-group/eclipse
```

For a reproducible application build, commit the package manager lockfile and use the version resolved by that lockfile in CI and production.

When upgrading Eclipse, review release notes for changes to components, tokens, styles, and public exports.

## 10. Troubleshooting

### Styles are missing

Check the following:

1. Tailwind CSS v4 is configured in the consuming application.
2. The application imports `tailwindcss` in its global stylesheet.
3. The application imports `@kumo-group/eclipse/styles/globals.css`.
4. The global stylesheet is loaded by the application entry point.

### Components are not resolved

Verify that Eclipse is installed:

```bash
pnpm why @kumo-group/eclipse
```

Check that the import uses a supported public entry point.

### Fonts are not loaded

Make sure the Eclipse global stylesheet is imported and that the application does not block the package's font assets through its asset or content-security configuration.

---

## Next Steps

- [README](./README.md) — Package overview and installation.
- [Architecture](./ARCHITECTURE.md) — Design-system architecture and package organization.
- [Tokens](./TOKENS.md) — Design tokens and their usage.
- [Troubleshooting](./TROUBLESHOOTING.md) — Common integration issues.

For component APIs, use the TypeScript definitions and exports shipped with the installed package.