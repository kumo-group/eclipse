# Eclipse Design System — Architecture

This document describes the architecture of the Eclipse Design System, its package organization, public API boundaries, build process, and integration model.

Eclipse is an independently maintained and distributed design system package in the Kumo ecosystem.

It provides reusable React components, design tokens, shared styles, and static assets. Applications consume Eclipse through its published package rather than depending on its source tree or repository structure.

## 1. Architectural Goals

Eclipse is designed around the following principles.

### Independent distribution

Eclipse is an independent npm package:

- Maintained in `github.com/kumo-group/eclipse`.
- Published as `@kumo-group/eclipse`.
- Versioned and released independently of consuming applications.
- Installed through standard package managers.
- Usable outside the Kumo monorepo.

The package must not depend on workspace-specific paths or application-level configuration.

### Explicit public API

Consumers should access Eclipse through documented package entry points.

The internal source structure and generated build files are implementation details. They may change without requiring consumers to change their imports, provided the public API remains compatible.

### Application-owned integration

Eclipse provides design-system resources but does not take ownership of the consuming application's runtime or build configuration.

In particular:

- The application initializes Tailwind CSS.
- Eclipse provides its shared stylesheet and design resources.
- The application controls theme activation.
- The application owns routing, application layout, and business-specific components.

### Consistent design language

Components, tokens, styles, and fonts should follow a shared design language.

The same design resources should be reusable across independent applications without copying or redefining them.

## 2. Package Structure

The package is organized around source code, published resources, build configuration, and development tooling.

```text
eclipse/
├── assets/                       # Repository-level brand and project assets
├── src/
│   ├── components/               # Public React components
│   │   ├── ui/                   # Shared primitive components
│   │   └── index.ts              # Component exports
│   ├── lib/                      # Internal component utilities
│   ├── styles/                   # Design-system stylesheets
│   │   └── globals.css           # Main shared stylesheet
│   ├── tokens/                   # Design token definitions
│   └── index.ts                  # Main package entry point
├── scripts/                      # Development and maintenance scripts
├── tests/                        # Package tests
├── dist/                         # Generated distribution output
├── package.json                  # Package metadata and public exports
├── tsdown.config.ts              # Package build configuration
├── postcss.config.mjs            # PostCSS configuration
├── tsconfig.json                 # TypeScript configuration
└── README.md
```

This tree describes the main architectural responsibilities. Generated output such as `dist/` is build output, not source code to maintain manually.

Repository documentation and additional configuration files may exist alongside these directories.

### 2.1 Components

`src/components/` contains the reusable React components exposed by Eclipse.

Responsibilities include:

- Component behavior and composition.
- Component properties and TypeScript types.
- Visual variants and sizes.
- Accessibility-related implementation.
- Integration with shared design tokens and styles.

The component export index defines the component API available to consumers.

`src/components/ui/` contains shared lower-level UI primitives used by higher-level components.

The distinction between internal primitives and public components is an implementation decision. Only explicitly exported components form part of the public API.

### 2.2 Internal utilities

`src/lib/` contains implementation utilities shared by components.

These utilities are not automatically public APIs.

For example, a class-name helper may be used internally by components without being exposed as a supported package subpath.

Consumers should use documented component APIs rather than depending on internal utility modules.

### 2.3 Styles

`src/styles/` contains the shared stylesheets provided by Eclipse.

The main stylesheet is:

```text
src/styles/globals.css
```

It provides the design-system styling environment, including:

- Shared CSS resources.
- Font stylesheet imports.
- Tailwind source registration for Eclipse components.
- Design-system-specific styling and utilities.
- Theme-related CSS variables and styling rules.

Eclipse's global stylesheet is designed to be imported by a consuming application after that application initializes Tailwind CSS.

It does not initialize a second Tailwind instance.

### 2.4 Design tokens

`src/tokens/` contains the design token definitions.

Tokens represent reusable design values such as:

- Border radius.
- Spacing.
- Sizing.
- Typography.
- Other shared visual properties.

Tokens are exported through the main package entry point.

The TypeScript token definitions and CSS design resources serve different purposes:

- TypeScript exports provide programmatic access to token values.
- CSS variables and semantic utilities provide styling access at runtime.

They should remain consistent without introducing duplicate or conflicting sources of truth.

### 2.5 Static assets

Static resources such as fonts are included in the package distribution when they are part of the public design-system experience.

Fonts are exposed through the package's public font path.

Repository-level branding assets, such as project logos, are separate from runtime package assets unless explicitly included in the package distribution.

## 3. Public Package API

The `package.json` `exports` field defines the supported consumer-facing entry points.

The current public interface includes:

| Import path | Responsibility |
| --- | --- |
| `@kumo-group/eclipse` | Main package API, including components and tokens |
| `@kumo-group/eclipse/components` | Component exports |
| `@kumo-group/eclipse/components/*` | Individual component modules |
| `@kumo-group/eclipse/styles/*` | Published stylesheets |
| `@kumo-group/eclipse/fonts/*` | Published font resources |
| `@kumo-group/eclipse/postcss.config` | Published PostCSS configuration |

The main package entry point is:

```text
src/index.ts
```

The component entry point is:

```text
src/components/index.ts
```

Consumers should import from these public paths.

For example:

```tsx
import { Button } from "@kumo-group/eclipse";
```

Or:

```tsx
import { Button } from "@kumo-group/eclipse/components";
```

The following are not supported public interfaces unless explicitly added to `package.json` exports:

- Direct imports from `src/`.
- Direct imports from `dist/`.
- Internal utility paths.
- Internal build chunks.
- Repository-specific configuration files.

The package exports contract is the boundary between Eclipse and its consumers.

## 4. Styling Architecture

Eclipse uses Tailwind CSS v4 and provides shared styles for applications.

The styling architecture deliberately separates application initialization from design-system resources.

### 4.1 Tailwind initialization belongs to the application

The consuming application initializes Tailwind CSS:

```css
@import "tailwindcss";
```

It then imports Eclipse's shared stylesheet:

```css
@import "@kumo-group/eclipse/styles/globals.css";
```

A typical global stylesheet therefore looks like:

```css
@import "tailwindcss";
@import "@kumo-group/eclipse/styles/globals.css";
```

Tailwind should be initialized once by the application.

Eclipse does not provide a Tailwind preset that consumers must extend.

### 4.2 Component source registration

Eclipse's stylesheet registers the component source files needed for Tailwind CSS to discover styles used by the package.

This is important because the component implementation is distributed through an installed package rather than located inside the application's own source directory.

The source registration belongs to Eclipse's shared stylesheet and should not require consumers to reference Eclipse's repository or source directory.

### 4.3 Semantic styling

Components should use the design system's shared styling conventions.

Applications should prefer semantic styles and shared design tokens over repeatedly defining equivalent values.

This keeps the visual language consistent and makes global design changes easier to maintain.

### 4.4 PostCSS

Eclipse provides a PostCSS configuration entry point for consumers that need it.

The configuration uses the Tailwind CSS v4 PostCSS integration:

```js
export default {
  plugins: {
    "@tailwindcss/postcss": {},
  },
};
```

The application remains responsible for installing and configuring the build dependencies required by its own toolchain.

Eclipse's published PostCSS configuration is an integration resource, not a replacement for the application's build configuration.

## 5. Theme Architecture

Eclipse provides shared theme-aware styling.

The consuming application controls theme activation.

A common integration uses a `dark` class on the document root:

```ts
document.documentElement.classList.toggle("dark");
```

Theme-related CSS variables are resolved at runtime, allowing components and application styles to respond to the active theme.

This separation has several benefits:

- Applications can choose their own theme preference and persistence strategy.
- Eclipse does not impose a theme-management dependency.
- Multiple applications can share the same design language while retaining independent theme controls.

Eclipse is responsible for providing the styling rules. The consuming application is responsible for deciding when a theme is active.

## 6. Build and Distribution

Eclipse is built as an independently consumable ESM package with TypeScript declaration files.

The build process produces the distribution files consumed by applications.

The generated output includes:

- Main package modules.
- Component modules.
- TypeScript declarations.
- Published stylesheets.
- Static font resources.
- Published configuration resources.

The build configuration is maintained in:

```text
tsdown.config.ts
```

The generated package is exposed through the `exports` field in `package.json`.

### 6.1 Build output

The `dist/` directory is generated by the package build process.

It should not be treated as the source of truth.

Changes should be made in the source files and build configuration, then regenerated through the package build.

### 6.2 Package contents

The npm package should contain only the files required by consumers.

Repository-only resources, development tools, tests, and temporary files should not be included unless they are intentionally part of the published package.

The package's published file list and export targets should be kept consistent.

### 6.3 Independent release

Eclipse follows its own versioning and release lifecycle.

A consuming application installs a released package version and upgrades it independently.

A release should validate at least:

- Package build.
- TypeScript declarations.
- Export target resolution.
- npm package contents.
- Installation and imports from an independent consumer project.

A successful build inside the Eclipse repository alone is not sufficient to establish that the published package works correctly.

## 7. Development and Consumer Environments

Eclipse has two distinct environments.

### Package development

Package development takes place in the Eclipse repository.

It is responsible for:

- Implementing and maintaining components.
- Updating tokens and shared styles.
- Running tests and type checks.
- Building distribution files.
- Validating package exports and publication contents.

### Consumer applications

Consumer applications install Eclipse as a dependency.

They are responsible for:

- Application-level Tailwind initialization.
- Importing Eclipse styles.
- Managing theme activation.
- Using public component and token APIs.
- Implementing application-specific components and behavior.

These environments should remain independent.

A consumer should not need to clone the Eclipse repository, reference its source files, or reproduce its internal build process.

## 8. Architectural Boundaries

The following responsibilities belong to Eclipse:

- Reusable React components.
- Shared component primitives.
- Design token definitions.
- Shared design-system styles.
- Published fonts and other required static resources.
- Public package exports.
- Package build and release.

The following responsibilities belong to consuming applications:

- Application entry points and routing.
- Application layout and navigation.
- Tailwind initialization.
- Application-specific theme preference and persistence.
- Business-specific components and logic.
- Application build and deployment.

This boundary prevents Eclipse from becoming coupled to a particular application or repository structure.

## 9. Design Principles

### Avoid duplicate definitions

Shared design values should have a clear source of truth.

Do not independently redefine the same design tokens in component implementations, application stylesheets, and application configuration.

### Keep internal implementation private

Do not expose internal utilities simply because they exist in the source tree.

Public APIs should be intentional, documented, and stable.

### Keep integration lightweight

Consumers should only need to install the package, initialize their styling environment, import the shared stylesheet, and use the public APIs.

### Preserve independent release capability

Eclipse must be buildable, testable, installable, and publishable without relying on a parent monorepo.

### Prefer compatibility through public contracts

Changes to internal directory structures and build output should not unnecessarily affect consumers.

Changes to public exports, component properties, token exports, and stylesheet behavior should be treated as API changes and reviewed accordingly.

## 10. Summary

Eclipse is an independent design-system package with a clear separation of responsibilities:

| Layer | Responsibility |
| --- | --- |
| Components | Reusable React UI |
| Tokens | Shared design values |
| Styles | Shared visual language and theme-aware CSS |
| Assets | Fonts and other published resources |
| Package exports | Stable consumer-facing API |
| Build system | ESM modules, declarations, and distribution |
| Consuming application | Tailwind initialization, theme control, and application behavior |

The central architectural rule is:

**Eclipse owns the design system. Applications own their integration and runtime environment.**

This separation allows Eclipse to evolve and release independently while providing a consistent UI foundation across the Kumo ecosystem.