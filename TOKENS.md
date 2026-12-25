# Eclipse Design System — Tokens

This document describes the design tokens used by the Eclipse Design System.

Eclipse tokens originate from the Kumo design language and Figma design specifications. They provide a shared vocabulary for colors, spacing, sizing, typography, borders, and visual effects across Kumo applications.

Eclipse is distributed as an independent npm package:

```bash
pnpm add @kumo-group/eclipse
```

Applications consume its design resources through the published package API and shared stylesheet.

## 1. Token Architecture

Eclipse provides design tokens through two complementary interfaces.

### TypeScript tokens

TypeScript token definitions provide programmatic access to design values.

Import the package's token exports from the main entry point:

```ts
import { /* exported token definitions */ } from "@kumo-group/eclipse";
```

Use these exports when design values are needed in TypeScript or JavaScript logic.

### CSS design resources

Eclipse also provides shared CSS resources through its stylesheet:

```css
@import "tailwindcss";
@import "@kumo-group/eclipse/styles/globals.css";
```

The shared stylesheet provides the CSS variables and styling conventions used by Eclipse components and consuming applications.

Tailwind CSS is initialized by the consuming application. Eclipse does not require a separate Tailwind configuration or preset.

### Source of truth

The two interfaces have different responsibilities:

| Interface | Responsibility |
| --- | --- |
| TypeScript token exports | Programmatic access to design values |
| CSS variables | Runtime styling and theme-aware values |
| Semantic CSS utilities | Applying design-system styles in components |

Avoid maintaining independent copies of the same design values in application code.

## 2. Color Tokens

Color tokens describe the visual roles of backgrounds, foregrounds, borders, and branded surfaces.

Colors should be selected according to their semantic purpose rather than by appearance alone.

### 2.1 Background Colors

Background colors are used for surfaces, containers, and application backgrounds.

#### Neutral

| Token | Description |
| --- | --- |
| `background-default` | Primary background |
| `background-default-050` | 50% opacity background |
| `background-default-075` | 75% opacity background |
| `background-neutral-strong` | Strong neutral background |
| `background-neutral` | Default neutral background |
| `background-neutral-weak` | Weak neutral background |
| `background-neutral-weaker` | Weaker neutral background |
| `background-neutral-reverse-strong` | Strong inverted neutral background |
| `background-neutral-reverse` | Inverted neutral background |

#### Kumo Pulse & Accelerate (PPG)

| Token | Description |
| --- | --- |
| `background-ppg-strong` | Strong PPG background |
| `background-ppg` | Default PPG background |
| `background-ppg-reverse-strong` | Strong reverse PPG background |
| `background-ppg-reverse` | Reverse PPG background |

#### Kumo ORM (ORM)

| Token | Description |
| --- | --- |
| `background-orm-strong` | Strong ORM background |
| `background-orm` | Default ORM background |
| `background-orm-reverse-strong` | Strong reverse ORM background |
| `background-orm-reverse` | Reverse ORM background |

#### Semantic status colors

**Error**

- `background-error-strong`
- `background-error`
- `background-error-reverse-strong`
- `background-error-reverse`

**Success**

- `background-success-strong`
- `background-success`
- `background-success-reverse-strong`
- `background-success-reverse`

**Warning**

- `background-warning-strong`
- `background-warning`
- `background-warning-reverse-strong`
- `background-warning-reverse`

#### Additional colors

The following colors provide strong and default background variants:

| Color | Tokens |
| --- | --- |
| Cyan | `background-cyan-strong`, `background-cyan` |
| Fuchsia | `background-fuchsia-strong`, `background-fuchsia` |
| Lime | `background-lime-strong`, `background-lime` |
| Pink | `background-pink-strong`, `background-pink` |
| Purple | `background-purple-strong`, `background-purple` |
| Sky | `background-sky-strong`, `background-sky` |
| Violet | `background-violet-strong`, `background-violet` |
| Yellow | `background-yellow-strong`, `background-yellow` |

### 2.2 Foreground Colors

Foreground colors are used for text, icons, and other visible interface elements.

The design system defines the following strength conventions:

| Variant | Meaning |
| --- | --- |
| `strong` | Highest contrast |
| Default | Standard contrast |
| `weak` | Lower contrast |
| `reverse` | Intended for colored or inverted backgrounds |
| `reverse-weak` | Lower contrast on colored or inverted backgrounds |

Available foreground color families:

- `foreground-neutral-*`
- `foreground-ppg-*`
- `foreground-orm-*`
- `foreground-error-*`
- `foreground-success-*`
- `foreground-warning-*`
- `foreground-cyan-*`
- `foreground-fuchsia-*`
- `foreground-lime-*`
- `foreground-pink-*`
- `foreground-purple-*`
- `foreground-sky-*`
- `foreground-violet-*`
- `foreground-yellow-*`

### 2.3 Stroke Colors

Stroke colors are used for borders, dividers, outlines, and other structural boundaries.

| Token | Description |
| --- | --- |
| `stroke-neutral-stronger` | Strongest neutral stroke |
| `stroke-neutral-strong` | Strong neutral stroke |
| `stroke-neutral` | Default neutral stroke |
| `stroke-neutral-weak` | Weak neutral stroke |
| `stroke-ppg` | PPG stroke |
| `stroke-orm` | ORM stroke |
| `stroke-error` | Error stroke |
| `stroke-success` | Success stroke |
| `stroke-warning` | Warning stroke |
| `stroke-cyan` | Cyan stroke |
| `stroke-fuchsia` | Fuchsia stroke |
| `stroke-lime` | Lime stroke |
| `stroke-pink` | Pink stroke |
| `stroke-purple` | Purple stroke |
| `stroke-sky` | Sky stroke |
| `stroke-violet` | Violet stroke |
| `stroke-yellow` | Yellow stroke |

### 2.4 Gradients

Eclipse defines branded gradients:

- `bg-gradient-orm` — ORM branded gradient.
- `bg-gradient-ppg` — PPG branded gradient.

Use these gradients when an interface needs the corresponding product visual identity.

## 3. Spacing and Sizing Tokens

Spacing and sizing tokens provide consistent dimensions across components and layouts.

### 3.1 Margin

| Token | Value |
| --- | ---: |
| `margin-4xs` | 4px |
| `margin-3xs` | 8px |
| `margin-2xs` | 12px |
| `margin-xs` | 16px |
| `margin-sm` | 20px |
| `margin-md` | 24px |
| `margin-lg` | 28px |
| `margin-xl` | 32px |
| `margin-4xl` | 48px |

### 3.2 Element Size

| Token | Value |
| --- | ---: |
| `size-element-2xs` | 12px |
| `size-element-xs` | 16px |
| `size-element-sm` | 20px |
| `size-element-md` | 24px |
| `size-element-lg` | 28px |
| `size-element-xl` | 32px |
| `size-element-2xl` | 36px |
| `size-element-3xl` | 40px |
| `size-element-4xl` | 48px |
| `size-element-5xl` | 64px |
| `size-element-6xl` | 96px |

Use these values to maintain consistent component dimensions and spacing relationships.

## 4. Typography Tokens

Typography tokens define the font families, sizes, weights, and line heights used by the design system.

### 4.1 Font Families

| Token | Font | Usage |
| --- | --- | --- |
| `font-sans-display` | Sora | Display and prominent headings |
| `font-sans` | Inter | General interface text |
| `font-mono` | Mona Sans Mono | Code and monospaced content |

### 4.2 Font Sizes

All font sizes include a corresponding line height.

| Token | Font size | Line height |
| --- | ---: | ---: |
| `text-2xs` | 11px | 16px |
| `text-xs` | 12px | 16px |
| `text-sm` | 14px | 20px |
| `text-md` | 16px | 24px |
| `text-lg` | 18px | 28px |
| `text-xl` | 20px | 28px |
| `text-2xl` | 24px | 32px |
| `text-3xl` | 30px | 36px |

### 4.3 Font Weights

| Token | Light mode | Dark mode |
| --- | ---: | ---: |
| `font-normal` | 400 | 375 |
| `font-medium` | 500 | 475 |
| `font-semibold` | 600 | 575 |
| `font-bold` | 750 | 725 |
| `font-ultra-bold` | 900 | 850 |

The design specification defines different weight values for light and dark modes.

These values should be treated as design-system typography settings rather than assumptions about standard browser font-weight mappings.

## 5. Border Radius Tokens

Border radius tokens define the shape language of components and surfaces.

| Token | Value | Usage |
| --- | ---: | --- |
| `rounded-circle` | 999px | Fully rounded elements |
| `rounded-square-low` | 6px | Low-radius corners |
| `rounded-square` | 10px | Standard rounded corners |
| `rounded-square-high` | 14px | High-radius corners |

## 6. Blur Tokens

Blur tokens define surface blur levels for visual effects.

| Token | Value |
| --- | ---: |
| `blur-surface-low` | 16px |
| `blur-surface` | 24px |
| `blur-surface-high` | 40px |

Use blur effects selectively to preserve readability and visual hierarchy.

## 7. Using Tokens

Applications should use Eclipse's published styling resources rather than depending on its internal source files.

The examples below illustrate the intended semantic usage and naming conventions. The availability of a specific CSS utility must match the utilities generated by the published Eclipse stylesheet.

### 7.1 Colors

```tsx
<div className="bg-background-neutral text-foreground-neutral">
  Content
</div>
```

Product-specific colors:

```tsx
<Button className="bg-background-ppg-reverse text-foreground-ppg-reverse">
  Kumo Pulse
</Button>
```

Semantic status colors:

```tsx
<div className="bg-background-error text-foreground-error">
  Error message
</div>
```

### 7.2 Spacing and sizing

```tsx
<div className="m-margin-md">
  Spaced content
</div>
```

Element sizing:

```tsx
<div className="w-size-xl h-size-xl">
  Square element
</div>
```

### 7.3 Typography

```tsx
<h1 className="font-sans-display text-3xl font-bold">
  Display Heading
</h1>

<p className="font-sans text-md">
  Body text
</p>

<code className="font-mono text-sm">
  const code = true;
</code>
```

### 7.4 Border radius

```tsx
<div className="rounded-square-high p-4">
  Card with rounded corners
</div>

<button className="rounded-circle p-4">
  Circular button
</button>
```

### 7.5 Dark mode

Eclipse provides theme-aware CSS resources.

The consuming application controls theme activation. For example:

```ts
document.documentElement.classList.toggle("dark");
```

When the `dark` class is activated, the corresponding CSS theme values are applied.

Applications should manage their own theme preference and persistence.

### 7.6 Gradients

```tsx
<div className="bg-gradient-orm">
  ORM branded surface
</div>

<div className="bg-gradient-ppg">
  PPG branded surface
</div>
```

## 8. Token Maintenance

Token changes should be made in the Eclipse source repository:

`github.com/kumo-group/eclipse`

When adding or changing tokens:

1. Update the relevant TypeScript token definitions when programmatic access is required.
2. Update the corresponding CSS variables and semantic styling resources.
3. Ensure light and dark theme values remain consistent where applicable.
4. Verify the generated CSS and published package exports.
5. Update this document.
6. Run package type checks and build validation.
7. Validate the package from an independent consumer project.

Do not add a consumer-side Tailwind configuration solely to register Eclipse tokens.

Eclipse's published stylesheet and package API are responsible for exposing the design-system resources.

## 9. Token Design Principles

### Semantic naming

Prefer names that describe the role of a value rather than its raw appearance.

For example, `background-neutral` communicates a design role, while a hexadecimal color only communicates a literal value.

### Consistency

Related components should use the same token conventions for colors, spacing, typography, and geometry.

### Theme awareness

Color resources should support the design system's theme model without requiring consumers to redefine every color.

### Controlled evolution

Token names and values are part of the design-system interface.

Changes should be reviewed for their impact on existing components and consuming applications.

### Public API stability

Only documented package exports and published stylesheet resources should be treated as supported consumer interfaces.

Internal TypeScript files and build artifacts are not public APIs simply because they exist in the repository.

---

**Eclipse provides the shared design language; consuming applications apply it through the published package API and stylesheet.**
