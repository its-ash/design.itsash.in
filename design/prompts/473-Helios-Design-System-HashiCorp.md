# THEME: Helios Design System (HashiCorp)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Technical Enterprise, 2020s Technical SaaS; systemic, reliable, data-dense, technical, accessible, open-source, engineering-focused; precise grids, small radii (5-6px), subtle layered shadows
- brand: Fictional HashiCorp-style open-source infrastructure product; realistic engineering-focused English copy; no lorem ipsum

## TOKENS
- light: `--primary: #1060ff` (Action Blue); `--secondary: #0c56e9` (Action Hover); `--bg-primary: #fefefe` (Surface Primary, never `#ffffff`); `--bg-secondary: #fafafa` (Neutral Faint); `--text-primary: #0c0c0e` (Foreground Strong); `--text-secondary` (AA-paired); `--text-success: #008a22`; `--text-error: #e52228`; `--border-default: rgba(101, 106, 118, 0.2)`; `--border-error`; `--border-success`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` on `html`/`body`; deep near-black surface (`#0c0c0e` family) with light text; preserve `#1060ff` for actions (lighten only if AA contrast requires)
- shape: `--radius-sm: 5px`; `--radius-md: 6px`; `--radius-lg: 8px`; `--shadow-sm: 0 1px 3px 0 rgba(0,0,0,0.1), 0 1px 2px 0 rgba(0,0,0,0.06)`; `--shadow-md` (layered elevation for interactive surfaces); `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`; `--transition-normal: 0.2s`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: Google Font `Inter` bound to `--font-base`; fallback `-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif`
- scale: fluid responsive type sizing; data-dense hierarchy
- icons: Google Material Symbols exclusively; no raw inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-primary` (`--primary` bg, white text, hover `--secondary`), `.btn-secondary`, `.btn-danger` (distinct in both themes); `44x44px` min; active `scale(0.97)`
- card: `--bg-secondary` or `--bg-primary`, `1px` `--border-default`, `--radius-md`, `--shadow-sm`; hover `--shadow-md` and/or `translateY(-2px)`; empty state fallback with Material Symbol + guidance text (for testimonial/FAQ if absent)
- other: Tailwind CSS (CDN/build) or custom CSS via `@layer`/`@apply` mapped to CSS vars & reusable classes (`.btn`, `.card`, `.input-group`, `.section`, `.nav`); single consistent naming convention (BEM or fixed utility set, never mixed)

## SECTIONS
- header: theme toggle (Material Symbols icon) with `aria-pressed` & `aria-label`
- hero: data-dense technical headline, engineering copy, Action Blue `#1060ff` CTA
- features: 3 technical feature cards in precise responsive grid
- how_it_works: 3 numbered/sequential infrastructure workflow steps
- testimonials: engineering/enterprise testimonial cards (support empty-state fallback)
- pricing: 3 tiers in responsive grid
- faq: FAQ items (accordions or modal) + optional FAQ search input
- cta: Final CTA with optional newsletter signup form
- footer: secondary links + optional newsletter signup

## DO / DONT
- do: reserve `#1060ff` for actions and links; use `#fefefe` for `--bg-primary`; keep radii compact (5-6px) with subtle layered shadows; pair every bg/text token for AA contrast in both modes
- dont: never use `#ffffff` for `--bg-primary`; no inline `style="..."`, raw SVGs, or local icon files; never mix BEM and utility conventions; no lorem ipsum
