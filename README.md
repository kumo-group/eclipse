![Kumo](assets/full-color.png)

# Eclipse Design System

Eclipse is Kumo's comprehensive design system, built with React, Tailwind CSS v4, and design tokens from Figma.

It provides a consistent foundation for building modern Kumo applications through reusable components, design tokens, typography, and theming.

## Repository

[github.com/kumo-group/eclipse](https://github.com/kumo-group/eclipse)

## Quick Start

Install Eclipse:

```bash
pnpm add @kumo-group/eclipse
```

### 1. Configure PostCSS

Use the Tailwind CSS v4 PostCSS plugin in your consuming application:

```js
// postcss.config.mjs
export default {
  plugins: {
    "@tailwindcss/postcss": {},
  },
};
```

### 2. Import Styles

Initialize Tailwind CSS in your application's global stylesheet, then import Eclipse styles:

```css
/* app/global.css */
@import "tailwindcss";
@import "@kumo-group/eclipse/styles/globals.css";
```

### 3. Use Components

```tsx
import { Button } from "@kumo-group/eclipse";

export function App() {
  return <Button variant="ppg">Click me</Button>;
}
```

## Tailwind CSS Integration

Eclipse follows an app-owned Tailwind CSS setup:

- The consuming application imports `tailwindcss` once.
- Eclipse provides design tokens, component styles, and source detection directives through its stylesheet.
- Eclipse does not initialize Tailwind CSS independently.

This keeps CSS generation under the application's control and avoids duplicate Tailwind base and utility output.

### Avoid Duplicate Imports

Import Tailwind CSS once from the application entry stylesheet:

```css
@import "tailwindcss";
@import "@kumo-group/eclipse/styles/globals.css";

/* Other application or library styles */
```

## What's Included

- **Design Tokens** — Colors, typography, spacing, and other design foundations derived from Figma.
- **Components** — Reusable React components designed for consistent application interfaces.
- **Theming** — Light and dark theme support.
- **Tailwind CSS v4** — Utility-first styling and application-owned CSS generation.
- **TypeScript** — Type definitions and typed component APIs.

## Package Structure

```text
eclipse/
├── assets/
│   ├── full-color.png
│   └── mark.svg
├── src/
│   ├── components/       # React components
│   │   └── ui/           # Internal UI primitives
│   ├── lib/              # Internal utilities
│   ├── styles/           # Global styles and fonts
│   ├── tokens/           # Design tokens
│   └── index.ts          # Main package entry
├── test/                 # Tests
├── scripts/              # Build and maintenance scripts
├── tsdown.config.ts      # Build configuration
├── tsconfig.json         # TypeScript configuration
├── postcss.config.mjs    # PostCSS configuration
├── ARCHITECTURE.md       # Architecture overview
├── GETTING_STARTED.md    # Development guide
└── README.md
```

## Development

Clone the repository:

```bash
git clone https://github.com/kumo-group/eclipse.git
cd eclipse
```

Install dependencies:

```bash
pnpm install
```

Build the package:

```bash
pnpm build
```

Run tests:

```bash
pnpm test
```

Check TypeScript types:

```bash
pnpm types:check
```

## Documentation

For architecture, development setup, and design token information, see:

- [Getting Started](./GETTING_STARTED.md)
- [Architecture](./ARCHITECTURE.md)
- [Design Tokens](./TOKENS.md)
- [Troubleshooting](./TROUBLESHOOTING.md)

## Contributing

Contributions are welcome.

When adding components, updating design tokens, or changing shared styles, please follow the existing project conventions and include appropriate tests and documentation.

## Support

For bug reports, feature requests, or questions, please [open an issue](https://github.com/kumo-group/eclipse/issues) in the repository.

---

Maintained by **Kumo**.