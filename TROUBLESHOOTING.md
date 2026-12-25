# Eclipse Design System — Troubleshooting

This guide covers common integration and usage issues when consuming Eclipse as an independent npm package.

Eclipse is published as:

```text
@kumo-group/eclipse
```

It provides React components, design tokens, shared stylesheets, and static resources.

The consuming application is responsible for its own build environment, Tailwind CSS initialization, and theme management.

## 1. Styles Are Not Applied

### Symptoms

- Eclipse components render without their expected appearance.
- Component styles are missing.
- Tailwind utility classes do not produce the expected styles.
- The page looks different from the Eclipse component examples.

### Check 1: Verify the package installation

Run:

```bash
pnpm why @kumo-group/eclipse
```

If Eclipse is not installed, add it:

```bash
pnpm add @kumo-group/eclipse
```

### Check 2: Verify the global stylesheet import

The consuming application should initialize Tailwind CSS and import Eclipse's shared stylesheet.

```css
/* src/styles/globals.css */

@import "tailwindcss";
@import "@kumo-group/eclipse/styles/globals.css";
```

Make sure the application's entry point actually loads this stylesheet.

For example:

```tsx
import "./styles/globals.css";
```

The exact entry point depends on the application's framework.

### Check 3: Verify the PostCSS integration

For a PostCSS-based Tailwind CSS v4 setup, install the required dependencies:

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

If your build tool uses a different Tailwind integration, follow that tool's supported configuration instead.

### Check 4: Inspect the generated CSS

Use browser developer tools to inspect the affected element.

Check:

- Whether the expected CSS file is loaded.
- Whether the relevant class exists on the element.
- Whether the corresponding CSS rule was generated.
- Whether another CSS rule overrides it.

Do not assume that every class name in an older design-system document is still part of the published stylesheet.

## 2. Colors Are Not Rendering

### Symptoms

- Background colors are missing.
- Text colors do not match the design system.
- Semantic color utilities have no effect.
- Components appear with default browser colors.

### Root Causes

Common causes include:

1. Eclipse's global stylesheet was not imported.
2. Tailwind CSS was not initialized by the application.
3. The expected utility class is not available in the published CSS.
4. CSS variables are missing or incorrectly defined.
5. Another stylesheet overrides the expected color.

### Troubleshooting

#### Verify the stylesheet

Confirm that both imports are present:

```css
@import "tailwindcss";
@import "@kumo-group/eclipse/styles/globals.css";
```

Tailwind CSS is initialized by the application. Eclipse provides its shared design-system stylesheet.

#### Inspect CSS variables

Inspect the affected element in browser developer tools.

Check whether the expected CSS custom property exists and whether it resolves to a valid value.

For example, if a component uses a semantic background variable, verify that the variable is defined in the loaded stylesheets.

#### Distinguish CSS variables from utility classes

A design token name, CSS custom property, and Tailwind utility class are not necessarily the same thing.

For example:

- A token describes a design value.
- A CSS variable exposes a runtime value.
- A utility class applies a style using that value.

Do not assume that defining a CSS variable automatically creates every utility class with a similar name.

Use the published Eclipse stylesheet and its actual generated CSS as the reference.

#### Check CSS overrides

Inspect the computed style of the affected element.

If the expected value exists but is crossed out in the Styles panel, another rule has higher precedence.

Check application-level styles, component styles, CSS layers, and inherited properties.

## 3. Dark Mode Does Not Work

### Symptoms

- Activating dark mode does not change the appearance.
- Some colors switch while others remain unchanged.
- The application starts in the wrong theme.
- Components do not respond to the application's theme state.

### Responsibility

Eclipse provides theme-aware styling.

The consuming application controls when dark mode is activated and how the user's preference is stored.

### Solution

If the application uses a class-based theme convention, apply the `dark` class to the document root:

```ts
document.documentElement.classList.add("dark");
```

To switch back to light mode:

```ts
document.documentElement.classList.remove("dark");
```

A React application can synchronize its theme state with the document root:

```tsx
import * as React from "react";

export function ThemeExample() {
  const [isDark, setIsDark] = React.useState(false);

  React.useEffect(() => {
    document.documentElement.classList.toggle("dark", isDark);
  }, [isDark]);

  return (
    <button onClick={() => setIsDark((value) => !value)}>
      Toggle theme
    </button>
  );
}
```

### Verification

Check the following:

1. The `dark` class is applied to the document root.
2. The relevant theme CSS is loaded.
3. The CSS variables used by the affected components have dark-theme values.
4. Application styles do not override the theme values.
5. Components are using theme-aware design resources.

Do not add an obsolete Tailwind v3 `darkMode: "class"` configuration solely to make Eclipse dark mode work.

The theme selector and the CSS variables must follow the actual styling conventions provided by the published Eclipse stylesheet.

## 4. Fonts Are Not Loading

### Symptoms

- Text uses a browser fallback font.
- Headings do not use the expected display font.
- Code blocks do not use the expected monospaced font.

### Troubleshooting

#### Verify the global stylesheet

Make sure Eclipse's shared stylesheet is imported:

```css
@import "@kumo-group/eclipse/styles/globals.css";
```

The shared stylesheet is responsible for including the design-system font resources.

#### Verify font requests

Open the browser Network panel and filter requests by font resources.

Check:

- Whether font requests are being made.
- Whether the requests return successful responses.
- Whether the browser reports font decoding errors.
- Whether Content Security Policy or asset configuration blocks the requests.

#### Verify the font family

Inspect the computed `font-family` value of the affected element.

Confirm that the expected font is available and that the browser is not falling back to another font.

If your application has custom font declarations, check whether they override Eclipse's font settings.

## 5. Components Cannot Be Imported

### Symptoms

- TypeScript reports that a component cannot be found.
- The bundler cannot resolve an Eclipse import.
- Runtime errors indicate a missing package entry point.

### Check 1: Verify the import path

Use supported public package entry points.

Main package:

```tsx
import { Button } from "@kumo-group/eclipse";
```

Components entry point:

```tsx
import { Button } from "@kumo-group/eclipse/components";
```

Avoid importing internal source or generated files directly:

```tsx
// Do not depend on internal package paths.
import { Button } from "@kumo-group/eclipse/src/components/Button";
```

### Check 2: Verify the installed version

```bash
pnpm list @kumo-group/eclipse
```

Confirm that the installed version contains the component and export you are trying to use.

### Check 3: Verify package manager installation

If the package installation appears inconsistent, reinstall dependencies:

```bash
pnpm install
```

If the issue persists, inspect the package manager lockfile and the installed package contents.

## 6. TypeScript Errors

### Symptoms

- TypeScript cannot resolve an Eclipse declaration file.
- Component properties are not recognized.
- A token import reports a missing export.
- The application builds but type checking fails.

### Troubleshooting

#### Use public exports

Import components and tokens through the documented package entry points.

For example:

```tsx
import { Button } from "@kumo-group/eclipse";
```

Do not rely on internal implementation files or generated build chunks.

#### Verify the exported API

Check whether the symbol is exported from the package's public entry point.

A file existing under `src/` does not automatically make its exports available to consumers.

#### Check package version

Some exports may be introduced or changed in a later release.

Verify that the installed version matches the API documented for your application.

#### Check TypeScript module resolution

Use a module resolution strategy compatible with the application's bundler and the package's ESM exports.

If TypeScript cannot resolve a valid package export, inspect the application's TypeScript configuration and the installed package's declaration files.

## 7. PostCSS Plugin Not Found

### Symptoms

The build reports an error similar to:

```text
Cannot find package '@tailwindcss/postcss'
```

### Solution

Install the PostCSS plugin in the consuming application:

```bash
pnpm add -D @tailwindcss/postcss
```

If Tailwind CSS itself is not installed:

```bash
pnpm add -D tailwindcss @tailwindcss/postcss
```

Then verify that the application's PostCSS configuration references the installed plugin.

Eclipse does not automatically install or manage the consuming application's build dependencies.

## 8. Package Styles Work Locally but Fail After Publishing

### Symptoms

- Components work in the Eclipse repository but not in an installed application.
- Stylesheets cannot be resolved after installation.
- Font resources return 404 errors.
- TypeScript declarations are missing from the published package.

### Root Causes

A package can work inside its own repository while still having incomplete distribution contents.

Common problems include:

- Missing files in the published package.
- Incorrect package export targets.
- Incorrect relative paths in generated CSS.
- Missing font assets.
- Build output that differs from the declared exports.

### Troubleshooting

Verify the installed package:

```bash
pnpm pack --dry-run
```

Inspect the package contents and confirm that all required files are included.

Check that every public export target exists in the package.

For a more reliable test, pack the package and install the resulting archive in an independent consumer project.

Validate:

- Main package imports.
- Component imports.
- Stylesheet imports.
- Font resource resolution.
- TypeScript declaration resolution.

A successful build inside the Eclipse repository does not by itself guarantee that the published package is consumable.

## 9. Port Already in Use

### Symptoms

The development server reports that the configured port is already occupied.

### Solution

Check the terminal output for the actual port selected by the development server.

Some development servers automatically select another available port. Others require the conflicting process to be stopped or the configured port to be changed.

This is an application development environment issue, not an Eclipse package issue.

## 10. Reporting an Issue

If the problem persists, collect the following information before reporting it:

- Eclipse package version.
- Package manager and version.
- React version.
- Tailwind CSS version.
- Build tool and version.
- Relevant global CSS imports.
- Relevant PostCSS configuration.
- Browser console errors.
- Build or TypeScript error output.
- A minimal reproduction when possible.

Report package-related issues in the Eclipse repository:

[https://github.com/kumo-group/eclipse/issues](https://github.com/kumo-group/eclipse/issues)

Include enough information to reproduce the problem without requiring access to your entire application.

---

## Integration Checklist

When integrating Eclipse into a new application, verify the following:

- [ ] `@kumo-group/eclipse` is installed.
- [ ] Tailwind CSS v4 is initialized by the application.
- [ ] The application's global stylesheet imports `@kumo-group/eclipse/styles/globals.css`.
- [ ] The application loads its global stylesheet.
- [ ] Eclipse components are imported through public package entry points.
- [ ] Dark mode follows the application's theme strategy.
- [ ] Fonts and static resources load successfully.
- [ ] The application builds and passes TypeScript checks.

**Eclipse owns the design system. The consuming application owns its integration environment.**
