# Pints UI Tokens

A design system token package that provides CSS custom properties (variables) for consistent styling across all Pints UI components.

## Installation

```bash
npm install @pints-ui/tokens
# or
pnpm add @pints-ui/tokens
```

## Usage

### In CSS/SCSS Files

Import the tokens CSS file to access all design tokens:

```css
@import '@pints-ui/tokens/tokens.css';

.my-element {
  background-color: var(--color-primary-500);
  padding: var(--space-4);
  border-radius: var(--radius-md);
  font-size: var(--font-size-lg);
}
```

### Available Token Categories

#### Colors

- **Primary**: `--color-primary-50` to `--color-primary-900` (Red scale)
- **Secondary**: `--color-secondary-50` to `--color-secondary-900` (Blue scale)
- **Neutral**: `--color-neutral-50` to `--color-neutral-900` (Gray scale)
- **Semantic**: `--color-success`, `--color-warning`, `--color-error`, `--color-info`

#### Typography

- **Font Families**: `--font-family-sans`, `--font-family-mono`
- **Font Sizes**: `--font-size-xs` to `--font-size-4xl`
- **Font Weights**: `--font-weight-light` to `--font-weight-bold`
- **Line Heights**: `--line-height-tight`, `--line-height-normal`, `--line-height-relaxed`

#### Spacing

- **Scale**: `--space-1` (4px) to `--space-24` (96px)

#### Border Radius

- **Scale**: `--radius-none` to `--radius-full`

#### Shadows

- **Scale**: `--shadow-sm` to `--shadow-xl`

#### Transitions

- **Durations**: `--transition-fast`, `--transition-base`, `--transition-slow`

#### Z-Index

- **Layers**: `--z-index-dropdown` to `--z-index-tooltip`

## Example Component

```scss
// my-component.scss
:host {
  display: block;
}

.card {
  background-color: var(--color-neutral-50);
  border: 1px solid var(--color-neutral-200);
  border-radius: var(--radius-lg);
  padding: var(--space-6);
  box-shadow: var(--shadow-sm);
  transition: box-shadow var(--transition-base);

  &:hover {
    box-shadow: var(--shadow-md);
  }
}

.title {
  font-family: var(--font-family-sans);
  font-size: var(--font-size-xl);
  font-weight: var(--font-weight-semibold);
  color: var(--color-neutral-900);
  margin-bottom: var(--space-2);
}

.content {
  color: var(--color-neutral-700);
  line-height: var(--line-height-relaxed);
}
```

## Development

To modify tokens:

1. Edit `src/tokens.css`
2. Build the package: `nx build tokens`
3. The tokens will be available in `dist/packages/tokens/tokens.css`

## Integration with Components

This package is automatically included in the `@pints-ui/components` library through the global CSS import.
