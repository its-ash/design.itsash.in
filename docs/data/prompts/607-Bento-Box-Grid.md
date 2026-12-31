# THEME: Bento Box Grid
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Modular, Grid, Organized, Apple-Inspired (2020s Apple aesthetic); asymmetric mosaic of rounded bento tiles with generous negative space and clean typographic hierarchy
- brand: Realistic English copy (no lorem ipsum); no local icon files or inline SVGs

## TOKENS
- light: `--bg-primary: #F5F5F7` (page background); `--bg-secondary: #fefefe` (card surfaces, never `#ffffff`); `--primary`, `--secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success` paired dark-on-light
- dark: `@media (prefers-color-scheme: dark)` + `.dark`; Apple-clean near-black `#0d0d0f` (or similar) background, elevated card surfaces, full light-on-dark contrast pairing; visible toggle (`aria-pressed`, `aria-label`) + `localStorage`
- shape: `--radius-sm: 12px`; `--radius-md: 16px`; `--radius-lg: 24px` (bento tiles); `--shadow-sm: 0 4px 6px rgba(0,0,0,0.05)`; `--shadow-md`; `--spacing-gap: 16px`; `--z-dropdown`, `--z-modal`, `--z-toast`; Bento grid core (`display: grid; grid-template-columns: repeat(4, 1fr); grid-auto-rows: 200px; gap: 16px;`) with varied spans (`grid-column: span 2`, `grid-row: span 2`, asymmetric 1x1 / 2x1 / 2x2 tiles), collapsing to 2 cols `< 900px` and 1 col `< 600px`; Flexbox inside cards (`align-items: center` default); Tailwind CSS or `@layer`/`@apply` custom CSS + consistent BEM or fixed utility set
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; tile hover `scale(1.02)` + shadow shift; `prefers-reduced-motion` respected

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`/`@import`: `Inter` or `Poppins` bound to `--font-base`
- scale: clean Apple-inspired typographic hierarchy, fluid sizing
- icons: Google Material Symbols only (no raw inline SVGs or local icon files)

## COMPONENT OVERRIDES
- btn: `.btn-danger` visually distinct in both light and dark themes
- card: `.bento-tile` / `.card`; `--radius-lg` (24px), `--bg-secondary` (`#fefefe` in light), subtle border, `--shadow-sm`, generous negative space; hover `transform: scale(1.02)` with `--transition-normal` + shadow elevation shift; focus-within border highlight
- other: `.input-group` used for FAQ search and newsletter signup in Final CTA/Footer; modal with Google Icon close button

## SECTIONS
- header: navigation bar with visible dark-mode toggle (`aria-pressed`, `aria-label`)
- hero: large 2x2 bento tile with headline + CTA inside asymmetric 4-column bento grid
- features: 3 varied-span bento tiles (1x1 / 2x1 / 2x2 mosaic)
- how_it_works: 3 numbered step tiles
- testimonials: quote tiles
- pricing: 3 tier cards with middle tier visually elevated
- faq: accessible accordion (plus FAQ search input)
- cta: full-width accent tile with newsletter signup `.input-group`
- footer: secondary links in responsive flex/grid layout + newsletter signup

## DO / DONT
- do: enforce 4-col (`grid-auto-rows: 200px; gap: 16px`) bento grid collapsing at `< 900px` (2 cols) and `< 600px` (1 col); use `#fefefe` for light card surfaces on `#F5F5F7` canvas; keep one consistent naming convention
- dont: never use `#ffffff` for light card surfaces; never use raw inline SVGs or local icon files; never mix naming conventions
