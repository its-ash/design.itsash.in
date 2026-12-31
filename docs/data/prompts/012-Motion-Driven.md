# THEME: Motion-Driven
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Animated, kinetic, scroll-driven, dynamic corporate SaaS landing page
- brand: Realistic English corporate SaaS copy (product name, feature descriptions, pricing); zero lorem ipsum

## TOKENS
- light: `--bg-primary` mood-fitting non-pure-white (`#fefefe` where near-white needed); `--bg-secondary`, `--primary`, `--secondary`, `--text-primary`, `--text-secondary`, `--border-default`; `--text-success` `#22C55E`; `--text-error` `#EF4444`; `--border-success`, `--border-error`; bold high-contrast accents + dynamic animated gradients as primary visual device; strict dark-text-on-light pairing
- dark: Same tokens under `@media (prefers-color-scheme: dark)` and `.dark`; bold accents + dynamic gradients preserved; strict light-text-on-dark pairing
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal` (300-400ms), `--ease-standard`; Intersection Observer adds `.is-visible` triggering `@keyframes scroll-reveal` (`translateY`/`translateX`); `will-change: transform` on animated layers; `scroll-behavior: smooth`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts (e.g., Inter or Poppins) via `<link>`/`@import`, bound to `--font-base`
- scale: Hero animated gradient headline scales for full-viewport impact; source defines no fixed numeric type ramp
- icons: Google Material Symbols/Icons only; zero raw inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Dynamic animated gradient treatment on primary/hero CTAs; state changes use `transition: var(--transition-normal)` (300-400ms) with `--ease-standard`; `.btn-danger` visually distinct in both themes
- card: `--bg-secondary` surface with scroll-reveal entrance; hover `translateY(-2px)` + shadow shift using `var(--transition-normal)`
- other: Animated FAQ accordion open/close (`details`/`summary` or ARIA-compliant custom); every click, hover, and submission gives visible kinetic feedback via `transform`/`opacity`

## SECTIONS
- header: Anchor navigation (`scroll-behavior: smooth`) + visible theme toggle (`aria-pressed`, `aria-label`)
- hero: Full-viewport; animated gradient headline; CTA buttons; parallax background with 3-5 layers (e.g., floating gradient orbs/shapes moving at distinct scroll speeds via `transform: translate3d()` only)
- features: 3 interactive cards with scroll-reveal animations
- how_it_works: 3 numbered steps with staggered scroll-reveal animations
- testimonials: Minimum 2 quotes with Google Icon avatars, revealed on scroll
- pricing: 3 tiers (Basic, Pro highlighted, Enterprise), each with CTA button and scroll-reveal entrance
- faq: Animated open/close accordion (`details`/`summary` or ARIA-compliant custom)
- cta: Final bold gradient panel with primary CTA button
- footer: Secondary links, Google Icon social icons, copyright

## DO / DONT
- do: GPU-accelerate parallax (`transform: translate3d()`) and animations (`transform`/`opacity` + `will-change: transform`); keep `--transition-normal` at 300-400ms; disable parallax and heavy animations under `prefers-reduced-motion: reduce` while keeping instant state changes; default flex containers to `align-items: center` unless justified in a CSS comment; map utilities/classes (`@layer`/`@apply` or BEM) to CSS variables; note any rule conflict explicitly in a code comment
- dont: Never animate `top`/`margin` for parallax; never default light `--bg-primary` to pure `#ffffff`; never use raw inline SVGs, local icon files, or lorem ipsum; never mix naming conventions (use one consistent BEM or fixed utility set)
