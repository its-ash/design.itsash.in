# THEME: Arts & Crafts (William Morris Revival)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1880s-1910 Arts & Crafts movement (William Morris, John Ruskin, Morris & Co. wallpapers, Kelmscott Press); hand-printed parchment volume feel, botanical repeats, handcraft over machine production, earthy palette, ornamental double rules, historical medieval revival typography
- brand: English handcraft/guild copy (e.g. hero "Crafted by Hand, Built to Endure"; pricing tiers Apprentice / Journeyman / Guild Master); no lorem ipsum

## TOKENS
- light: `--color-bg: #ece2cd` (parchment, never `#ffffff`, near-white fallback `#fefefe`); `--color-surface: #fbf5e6`; `--color-surface-strong: #e3d3ac`; `--color-border: #6b4a2b`; `--color-text: #2b2013`; `--color-text-muted: #5c4a30`; `--color-primary: #7a2e2e` (Morris red); `--color-accent: #4a6741` (sage); `--text-success: #3f5c38`; `--text-error: #9c3434`; semantic aliases `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--border-default`, `--border-success`, `--border-error`; `--shadow-sm: 0 1px 3px rgba(43,32,19,.2)`; `--shadow-md: 0 4px 10px rgba(43,32,19,.22)`; `--shadow-lg: 0 10px 22px rgba(43,32,19,.26)`
- dark: aged-umber palette under `.dark` & `@media (prefers-color-scheme: dark)` (key `theme`): `--color-bg: #211a11`; `--color-surface: #2b2013`; `--color-surface-strong: #3b2d1b`; `--color-border: #a5875c`; `--color-text: #ece2cd`; `--color-text-muted: #bda984`; `--color-primary: #9c4444`; `--color-accent: #8fae7d`; dark-adapted success/error tokens (>=4.5:1); deeper `rgba(0,0,0,.45)`-based shadows; `--leaf-repeat` & `--border-frame` re-derive automatically
- shape: `--radius-sm: 3px`; `--radius-md: 4px`; `--radius-lg: 6px`; `--radius-pill: 4px` (soft handcraft corners, never full pill); `--space-1: 4px`; `--space-2: 8px`; `--space-3: 12px`; `--space-4: 16px`; `--space-6: 24px`; `--space-8: 32px`; `--space-12: 48px`; `--space-16: 64px`; `--space-24: 96px`; `--spacing-gap: var(--space-4)`; `--border-frame: 3px double var(--color-border)`; `--leaf-repeat: repeating-linear-gradient(135deg, var(--color-accent) 0 3px, transparent 3px 14px)`
- motion: `--ease-standard: ease-out`; `--transition-fast: 150ms`; `--transition-normal: 250ms`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; reduced-motion disables shimmer, spinner, leaf-band motion, accordion transitions, and smooth scroll

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` `IM Fell English` (`--font-display: 'IM Fell English','Crimson Text',Georgia,serif`), `Crimson Text` + `EB Garamond` (`--font-sans: 'Crimson Text','EB Garamond',Georgia,serif`)
- scale: `--text-xs: .75rem`; `--text-sm: .875rem`; `--text-base: 1rem`; `--text-lg: 1.125rem`; `--text-xl: 1.375rem`; `--text-2xl: 1.75rem`; `--text-3xl: 2.25rem`; `--text-4xl: 3rem`; `--text-5xl: 4rem`; fluid `clamp()` encouraged
- icons: Google Material Symbols Outlined (`dark_mode`, `light_mode`, `progress`, `check`, `error`, `expand_more`); pure CSS botanical ornament (`--leaf-repeat`, `--border-frame`, layered `repeating-linear-gradient`, pseudo-elements); zero SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `.btn` parchment surface, umber text, 2px solid border, `--radius-md`, `--shadow-sm`; `.btn--primary` `#7a2e2e` bg with `#f7ecd8` text; hover `translateY(-1px)` + `--shadow-md`; focus-visible `outline: 2px solid var(--color-accent); outline-offset: 2px`; active `transform: scale(0.97)` (overrides ref `translateY(0)`); loading spinner via `currentColor` border or rotating `progress` glyph
- card: `.card` `--color-surface` bg, `--radius-lg`, `--border-frame` (3px double), signature top `border-image: var(--leaf-repeat) 8`, `--shadow-md`; interactive hover `translateY(-2px)` + `--shadow-lg`; focus-within shifts border to `--color-primary`; `.card--skeleton` shimmer & empty state defined
- other: `.input` focus ring `0 0 0 3px rgba(122,46,46,.18)` (re-derived for dark mode); valid adds `check`, invalid adds `error`; FAQ `<details>`/`<summary>` styled as button row with CSS-rotated `expand_more` (zero JS); BEM throughout; Flexbox (`align-items: center` default); Tailwind layout utilities only if `@apply` maps to vars

## SECTIONS
- header: wordmark in `--font-display`, section anchor links, theme toggle, primary CTA, ornamental bottom border
- hero: double-framed ornamental panel (`--border-frame`), badge, single `<h1>` in `--font-display`, supporting copy, primary + secondary buttons, `--leaf-repeat` botanical band (subtle or edge-confined so text contrast >=4.5:1)
- features: 3 `.card`s, each with Material Symbol, title, copy
- how_it_works: 3 steps numbered with Roman numerals `I`, `II`, `III` in `--font-display`, connected by `--leaf-repeat` rule (vertical rule on mobile)
- testimonials: >=3 quote cards, each with CSS-only ornamental circle monogram medallion (initials, no external images), quote, name, role
- pricing: 3 tiers (Apprentice / Journeyman / Guild Master); middle tier highlighted with thicker ornamental frame, `.badge` ("Guild's Choice" or "Most Popular"), and `--color-primary` framing (distinct in dark mode)
- faq: >=5 native `<details>`/`<summary>` items, zero JS
- cta: newsletter email capture (`.input-group` + submit button with full idle/loading/success/error flow)
- footer: secondary link columns, Material Symbol social icons with `aria-label`, small print, ornamental top border

## DO / DONT
- do: pair light backgrounds (`#ece2cd`, `#fbf5e6`, `#e3d3ac`) strictly with dark text (`#2b2013`, `#5c4a30`) and dark backgrounds with parchment text; keep all botanical ornament pure CSS
- dont: use `#ffffff`, inline `style=`, inline `<script>`, SVGs (even decorative), unrequested modals, or mix non-BEM naming
