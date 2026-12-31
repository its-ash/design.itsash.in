# THEME: Airbnb Coral Marketplace
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 warm, photography-first travel marketplace aesthetic
- brand: Airbnb Coral Marketplace; realistic English marketplace copy (travel hosting/booking context); no lorem ipsum

## TOKENS
- light: primary default; `--primary: #ff385c` (Rausch Red); `--secondary: #460479` (Luxe Purple); `--bg-primary: #ffffff`; `--bg-secondary: #f2f2f2` (Light Surface); `--text-primary: #222222` (warm near-black, never pure black); `--text-secondary: #6a6a6a`; `--text-success`; `--text-error`; `--border-default: #c1c1c1`; `--border-error`; `--border-success`; `--focused-gray: #3f3f3f`
- dark: mandatory despite source "Not Recommended"; `@media (prefers-color-scheme: dark)` + `.dark` class + visible toggle (`localStorage`, `prefers-color-scheme` fallback); warm charcoal surfaces (`#1c1c1e` / `#2b2b2d`), light text `#f5f5f5`, retain `#ff385c` accent (lighten to `#ff5a76` if contrast requires)
- shape: `--radius-sm: 8px` (buttons); `--radius-md: 14px` (badges); `--radius-lg: 20px` (cards); `--radius-xl: 32px` (large surfaces); `--radius-circle: 50%` (circular carousel/step controls); mandatory 3-layer shadows `--shadow-sm`, `--shadow-md`: `rgba(0,0,0,0.02) 0px 0px 0px 1px, rgba(0,0,0,0.04) 0px 2px 6px, rgba(0,0,0,0.1) 0px 4px 8px`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast: 150ms`; `--transition-normal: 250ms`; `--ease-standard: cubic-bezier(0.25, 0.8, 0.4, 1)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` `Inter` (variable, weights 500-700, Cereal VF substitute) bound to `--font-base`; rounded, warm feel
- scale: negative letter-spacing (`-0.44px` at ~22px, scaling to `-0.18px`/`-0.24px` on large display headings) for intimate Airbnb-like feel
- icons: Google Material Symbols only; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `border-radius: var(--radius-sm)` (`8px`); primary CTA Rausch Red fill + white text; hover brightness shift + shadow lift; active `scale(0.97)`; `.btn-danger` distinct in both themes
- card: `--bg-secondary` or white surface, `--radius-lg` (`20px`), 3-layer shadow tokens; hover `-2px` + shadow elevation shift; photography-first with `https://picsum.photos/...` imagery as primary content + text overlays or captions below
- other: Tailwind CSS (CDN or build) with `@layer`/`@apply` mapped to CSS variables; circular (`50%`) controls for carousel/step navigation; FAQ accordion animated via `max-height` or `grid-template-rows`

## SECTIONS
- header: navigation + visible theme toggle (`aria-pressed`, `aria-label`)
- hero: headline + primary/secondary CTA + hero photography (`picsum.photos`)
- features: 3 photography-first cards
- how_it_works: 3 numbered steps with circular (`50%`) step indicators
- testimonials: photography-first / listing-style cards
- pricing: 3 tiers, middle tier highlighted with Rausch Red (`#ff385c`)
- faq: FAQ search input + animated accordion
- cta: Final CTA as Rausch Red (`#ff385c`) panel or full-bleed section + newsletter/form capture
- footer: secondary link columns + newsletter form

## DO / DONT
- do: optimize light theme as primary; enforce exact 3-layer Airbnb shadow stack and warm `#222222` text
- dont: use pure `#000000` text in light mode; mix class naming conventions; use inline SVGs or local icon files
