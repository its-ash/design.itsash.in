# THEME: Material Design 3 / Material You
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Google Material Design 3 / Material You (2021-present); tonal palettes, large rounded shapes, shape-morphing tokens, expressive spring-physics motion, design tokens as single source of truth
- brand: invent coherent English product & copy across every section; zero lorem ipsum or unrequested placeholders

## TOKENS
- light: `--color-bg: #fef7ff`; `--color-surface: #fef7ff`; `--color-surface-container: #f3edf7`; `--color-surface-variant: #e7e0ec`; `--color-text: #1d1b20`; `--color-text-muted: #49454f`; `--color-primary: #6750a4`; `--color-on-primary: #ffffff`; `--color-secondary: #625b71`; `--color-tertiary: #7d5260`; `--color-outline: #79747e`; `--color-error: #b3261e`; plus `--color-success`, `--color-border`, `--color-accent`; never `#ffffff` as background (use `#fef7ff`/`#fefefe`)
- dark: `.dark` + `@media (prefers-color-scheme: dark)` (`localStorage` persistence): `#1d1b20`-family container surfaces, `#e6e0e9`-family text (`#fef7ff`-family on `#1d1b20`-family surfaces), lighter tonal `--color-primary` (e.g. `#d0bcff`) paired with `--color-on-primary` (`#381e72`-family dark text)
- shape: `--radius-xs: 4px`, `--radius-sm: 8px`, `--radius-md: 12px`, `--radius-lg: 16px`, `--radius-xl: 28px`, `--radius-pill: 999px`; `--shadow-e1`, `--shadow-e2`, `--shadow-e3` (M3 layered rgba); `--space-1` to `--space-24` (4px-96px); `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--ease-standard: cubic-bezier(0.2, 0, 0, 1)`, `--ease-emphasized`, `--ease-spatial-expressive: cubic-bezier(0.38, 1.21, 0.22, 1)` (spring overshoot); `--transition-fast: 120ms`, `--transition-normal: 240ms`; state layers `--state-hover: rgba(103,80,164,0.08)`, `--state-pressed: rgba(103,80,164,0.12)` via pseudo-element overlays; hover shape-morphing via `transition: border-radius` (e.g. `--radius-lg` -> `--radius-xl`)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Roboto`, `Roboto Flex`, `Roboto Mono` -> `--font-sans: 'Roboto', 'Roboto Flex', system-ui, sans-serif`, `--font-display: 'Roboto Flex', 'Roboto', system-ui, sans-serif`, `--font-mono`; Tailwind utilities or clean custom CSS mapped to tokens; BEM naming
- scale: `--text-label-sm` through `--text-display-lg` (0.6875rem -> 3.5625rem); fluid `clamp()` display/headline sizes
- icons: Google Material Symbols exclusively (no raw inline SVGs or local icon files)

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary` (filled, `--radius-pill`), `.btn--tonal`, `.btn--danger` (distinct in light & dark); text buttons `--radius-sm`; hover `--state-hover` pseudo-element overlay + subtle elevation shift; `:focus-visible` 2px `--color-primary` outline offset 2px; active `--state-pressed` overlay + `scale(0.97)` with `--ease-spatial-expressive`; hover radius morphing optional
- card: `--color-surface` or `--color-surface-container`, `1px solid var(--color-outline)` at 40% or `--shadow-e2`, `--radius-lg`/`--radius-xl`; hover `--shadow-e3` + `translateY(-2px)` with spring easing + optional radius morph (`--radius-lg` -> `--radius-xl`); `.skeleton` shimmer; empty state with Material Symbol
- other: `.input-group` (focused `2px` `--color-primary` outline ring); FAQ `<details>/<summary>` or ARIA disclosure animated with `--ease-emphasized` + rotating chevron Material Symbol

## SECTIONS
- header: sticky nav + visible sun/moon Material Symbol theme toggle (`aria-pressed`, `aria-label`)
- hero: fluid `clamp()` `--text-display-lg` headline, subcopy, primary filled CTA + tonal secondary CTA, decorative pure-CSS M3 tonal blob shapes (`--radius-xl`/`--radius-pill`, blurred gradients)
- features: 3 cards, each with Material Symbol, title, body copy
- how_it_works: 3 numbered steps (responsive flex row -> col) with connector styling
- testimonials: 3 quote cards with initials avatar in tonal circle, name, role
- pricing: 3 tiers; middle tier highlighted with `--color-primary` filled card and "Most popular" `.badge` (`--radius-pill`); check Material Symbols + CTA
- faq: 5-6 accessible accordions
- cta: full-width tonal container (`--color-surface-container`), headline + primary button
- footer: brand block, secondary link columns, Material Symbol social icons, copyright line

## DO / DONT
- do: implement interactive state layers (`--state-hover`/`--state-pressed`) as pseudo-elements, M3 spring easing (`--ease-spatial-expressive`), and shape-morphing `border-radius` transitions; keep JS minimal (theme toggle, FAQ if not `<details>`, button loading-state demo)
- dont: use `#ffffff` as background, hardcode hex values outside `:root`/theme blocks, or use raw inline SVGs/local icon files
