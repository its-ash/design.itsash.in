# THEME: Halftone
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Retro & Pop / Print heritage; retro comic/newsprint aesthetic built on Ben-Day dot grids, hard CMYK-misregistration offset shadows, and bold print-heritage typography (Roy Lichtenstein panel / retro newsprint poster feel).
- brand: Original, on-theme English copy for every section; no lorem ipsum.

## TOKENS
- light: Default palette in `:root`: `--bg-primary: #fdf6e8` (warm cream, never pure white; `#fefefe`/`#ffffff` for surfaces only); `--bg-secondary: #ffffff`; `--surface-strong: #fff2c9`; `--border-default: #16130f`; `--text-primary: #16130f`; `--text-secondary: #4d463a`; `--primary: #e0263b` (CMYK red); `--secondary: #1f6fd6` (CMYK blue); `--yellow: #f6c93b` (CMYK yellow); `--text-success: #1a7a3a`; `--text-error: #c0182c`; `--border-error: #c0182c`; `--border-success: #1a7a3a`; `--dot-grid: radial-gradient(var(--primary) 32%, transparent 34%) 0 0/10px 10px`; `--dot-grid-blue: radial-gradient(var(--secondary) 32%, transparent 34%) 0 0/8px 8px`.
- dark: `@media (prefers-color-scheme: dark)` + `.dark` class; deep ink backgrounds (`#16130f` / `#1e1a14` surfaces), light cream text (`#fdf6e8`), adjusted dot-grid tiles (lighter dot colors on dark surfaces so halftone texture stays visible); `localStorage` persistence + `prefers-color-scheme` fallback; validate contrast in both modes.
- shape: `--radius-sm: 2px`, `--radius-md: 4px`, `--radius-lg: 8px`, `--radius-pill: 999px`; hard comic-panel shadows (NO blur): `--shadow-sm: 3px 3px 0 var(--border-default)`, `--shadow-md: 5px 5px 0 var(--border-default)`, `--shadow-lg: 8px 8px 0 var(--border-default)`; 3px solid `--border-default` borders; `--spacing-gap: 24px`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`.
- motion: Comic overshoot `--ease-standard: cubic-bezier(0.34, 1.56, 0.64, 1)`; `--transition-fast: .15s cubic-bezier(0.34, 1.56, 0.64, 1)`; `--transition-normal: .25s cubic-bezier(0.34, 1.56, 0.64, 1)`; comic press transforms encouraged; `prefers-reduced-motion` disables transforms and transitions.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-display: 'Bangers', 'Anton', 'Archivo Black', sans-serif` (display headings); `--font-base: 'Archivo Black', 'Helvetica Neue', sans-serif` (body/UI); optional `--font-mono: 'Courier New', ui-monospace, monospace`.
- scale: Bold Bangers display headings, heavy Archivo Black body/UI, `--spacing-gap: 24px` internal spacing.
- icons: Google Material Symbols via Google Fonts CDN; no inline SVGs or local icon files.

## COMPONENT OVERRIDES
- btn: 3px solid `--border-default`, `--shadow-sm`, `--radius-md`; hover `translate(-2px,-2px)` + `--shadow-md`; focus `outline: 3px solid var(--secondary); outline-offset: 2px`; active `translate(1px,1px)` + shadow `1px 1px 0`; `.btn--primary` uses Ben-Day red `--dot-grid` over `--primary` with light cream text; `.btn-danger` visually distinct in both themes.
- card: `.card` 3px solid `--border-default`, `--radius-lg`, `--shadow-md`, Ben-Day dot texture (`--dot-grid-blue` over `--bg-secondary`), `--spacing-gap` padding; hover `translateY(-2px)` + `--shadow-lg`; `.card--skeleton` shimmer; `.card--empty`.
- other: Tailwind CSS or clean custom CSS (`@layer`/`@apply`) mapped to tokens; BEM naming (`.btn--primary`, `.card__title`, `.pricing__tier`); Ben-Day `--dot-grid`/`--dot-grid-blue` visibly tinting nav, cards, badges, and primary buttons.

## SECTIONS
- header: Nav tinted with Ben-Day dot texture, wordmark, anchor links, theme toggle, primary CTA, mobile menu collapse.
- hero: Bold Bangers display headline, CMYK red/blue/yellow palette, Ben-Day dot grid, comic-panel buttons (`--shadow-sm`), collapses to column on mobile.
- features: 3 `.card`s with `--dot-grid-blue` over `--bg-secondary`, 3px borders, `--shadow-md`, Material icons, comic press hover.
- how_it_works: 3 numbered steps in retro print/comic panel style, collapses on mobile.
- testimonials: Quote `.card`s with Ben-Day dot texture, 3px borders, hard offset shadows.
- pricing: 3 tiers; recommended tier highlighted with `--yellow` surface (`#f6c93b`) and `.badge` ("Most Popular"); full-state CTA buttons per tier.
- faq: Accordion (`<details>/<summary>` or ARIA disclosure) with rotating Material Symbol expand/collapse icon and 250ms transition.
- cta: Newsletter / final CTA with `.input-group` (focused state uses accent border + `--shadow-sm`) and full-state submit button.
- footer: Secondary link columns (row -> column on mobile), Ben-Day/hard-shadow dividers, copyright.

## DO / DONT
- do: Feature Ben-Day dot textures (`--dot-grid`, `--dot-grid-blue`), hard offset `--shadow-*`, bold display typography, and CMYK red/blue/yellow palette across nav, cards, badges, buttons, and dividers; use BEM consistently; validate AA contrast in light and dark.
- dont: Never replace hard offset shadows with soft blurred shadows; never use pure white for light `--bg-primary` (use `#fdf6e8`); never mix naming conventions; never omit dark-mode dot-grid contrast adjustments.
