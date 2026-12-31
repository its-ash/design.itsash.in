# THEME: Vectordelia
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Retrofuturism, 2004-2010 Web 2.0 vector-art and Windows-Vista-promo-art energy; swooping blue-violet-magenta swirl gradients, glossy sheens, CSS floral flourish accents.
- brand: Mid-2000s-flavored SaaS product in real English marketing copy.

## TOKENS
- light: `--bg-primary:#eaf6ff` (`#fefefe` for near-white, never `#ffffff` page bg); `--bg-secondary:#f2fbff`; `--primary:#0ea5e9`; `--text-primary:#0b2545`; `--text-secondary`/`--text-muted:#45607e`; `--text-success` derived from `--color-lime:#a3e635` (paired with dark text); `--text-error` derived from `--color-accent:#ec4899` family; `--secondary`, `--border-default`, `--border-error`, `--border-success`; signature `--swirl-gradient` (blue->violet->magenta wirebird gradient) & `--gloss-sheen` (glass highlight band).
- dark: `@media (prefers-color-scheme:dark)` & `.dark`; derived from Vectordelia hues (deep navy `#0b2545` family bgs, desaturated sky-blue surfaces, brightened primary/accent); darker `--swirl-gradient` stops keeping `#ffffff` text >=4.5:1.
- shape: `--radius-sm:8px`; `--radius-md:14px`; `--radius-lg:22px`; `--radius-pill:999px`; `--shadow-sm`/`--shadow-md`/`--shadow-lg`; `--shadow-inset-hi`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast`, `--transition-normal`; `--ease-standard:cubic-bezier(0.34,1.56,0.64,1)`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts equivalents for Trebuchet/Segoe: `Nunito` (`--font-display`) and `PT Sans` or `Inter` (`--font-sans`).
- scale: Crisp mid-2000s Web 2.0 proportions; readable contrast on both sky-blue and swirl surfaces.
- icons: Google Material Symbols only; swirls, wirebirds, and floral flourishes rendered purely via CSS gradients and pseudo-elements, never SVG.

## COMPONENT OVERRIDES
- btn: Primary uses `--swirl-gradient` bg + `--gloss-sheen` overlay via `::before`; `.btn-danger` defined and distinct in both themes.
- card: `--color-surface` bg, 6px `--swirl-gradient` top edge via `::before`, `--shadow-md`.
- other: Plain CSS driven by `.block--variant` classes (`.btn`, `.btn--primary`, `.card`, `.nav`, `.input`, `.badge`), no Tailwind unless requested.

## SECTIONS
- header: `.nav` with `--swirl-gradient` and `--gloss-sheen` flourish; theme toggle (`localStorage`, `prefers-color-scheme` fallback).
- hero: Glossy Web 2.0 hero with CSS swirl/flourish backdrop, headline, primary/secondary CTAs.
- features: 3 cards with 6px swirl-gradient top edge and Material Symbols.
- how_it_works: 3 steps.
- testimonials: Quote cards.
- pricing: 3 tiers stacking to single column on mobile (>=320px).
- faq: `<details>`/`<summary>` or ARIA accordion.
- cta: Final CTA with email capture `.input-group` and `aria-live="polite"` feedback.
- footer: Secondary links.

## DO / DONT
- do: Validate WCAG contrast in both light and dark modes before finishing; keep all copy English; build swirls and flourishes with CSS gradients/pseudo-elements.
- dont: Pure `#ffffff` as page bg; inline SVGs or local icon files; Tailwind unless requested; mixing conventions outside `.block--variant`.
