# THEME: Solarpunk
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Eco-futurism (2008-present); lush greenery + clean tech; warm sunlit greens, gold, sky blue, terracotta; Art-Nouveau organic linework; hopeful, sustainable, community-centered retrofuturism; soft shadows, blur glows, layered foliage gradients
- brand: Original English Solarpunk marketing copy + realistic fictional personas/communities; no real trademarks or lorem ipsum

## TOKENS
- light: `--primary: #2f9e6e` (Solarpunk green); `--secondary: #f4b23e` (sun gold); `--bg-primary: #f5f9e8` (warm cream-green); `--bg-secondary: #fefefe` (near-white override over `#ffffff`); `--text-primary: #1f3a2e`; `--text-secondary: #4f6f5f`; `--text-success: #1f6b45` (AA deepened green); `--text-error: #b3402a` (terracotta-red); `--border-default: rgba(79,111,95,0.25)`; `--border-success: #2f9e6e`; `--border-error: #b3402a`; ext `--leaf: #6cbf6c`, `--sky: #8fd0e6`, `--clay: #d98a5c`, `--foliage: radial-gradient(circle at 20% 10%, rgba(108,191,108,0.25), transparent 40%)`, `--art-nouveau-line: 2px solid #2f9e6e`; strict light-bg/dark-text pairing
- dark: "night garden" (`prefers-color-scheme: dark` + `.dark`); `--bg-primary: #0e1f18`; `--bg-secondary: #1a3327`; `--text-primary: #eef5e2`; `--text-secondary: #a8c3b0`; brightened `--primary`/`--secondary`/`--leaf`/`--sky`/`--clay`; lighter `--art-nouveau-line`; verify >=4.5:1 body and >=3:1 large/graphics
- shape: `--radius-sm: 10px`; `--radius-md: 20px`; `--radius-lg: 32px`; `--radius-pill: 999px`; `--shadow-sm: 0 4px 12px rgba(47,158,110,0.12)`; `--shadow-md: 0 8px 24px rgba(47,158,110,0.15)` (green-tinted); `--spacing-gap: 24px`; `--space-1`..`--space-24`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`
- motion: `--transition-fast: 120ms`; `--transition-normal: 240ms`; `--ease-standard: cubic-bezier(0.34, 1.2, 0.64, 1)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-base: Quicksand, Nunito` (body/UI); `--font-display: Fraunces` (headings)
- scale: `--text-xs`..`--text-5xl`
- icons: Google Material Symbols Rounded variant only; `format_quote` (testimonials), sun/moon (theme toggle), chevron (FAQ); zero local icons or inline SVGs

## COMPONENT OVERRIDES
- btn: `.btn--primary` (green fill, dark text), `.btn--secondary` (gold/outline), `.btn--danger` (terracotta-based, distinct in both modes); active `transform: scale(0.97)`
- card: `--bg-secondary`, `--radius-md`, `--shadow-md`, `--border-default`; hover `translateY(-2px)` + shadow shift
- other: Tailwind CSS (`@layer`/`@apply` mapped to CSS variables, no hardcoded hex in utilities); all Art-Nouveau flourishes, curves, and dividers rendered in pure CSS (borders, `border-radius`, gradients, `--foliage`, blur)

## SECTIONS
- header: sticky `.nav` (`--bg-secondary`, `--shadow-sm`), anchor links to all sections, sun/moon theme toggle, mobile menu at `--z-dropdown`
- hero: `Fraunces` headline, subcopy, primary + secondary CTAs; CSS-only sunlit scene with layered radial gradients (gold sun, `--foliage`, blurred `--leaf`/`--sky` blobs) and CSS organic curved divider (no images, no SVG)
- features: 3 cards with Material Symbols Rounded icon, title, copy covering renewable energy, community gardens, and clean tech
- how_it_works: 3 steps with numbered CSS circle markers + Material Symbols, joined by `--art-nouveau-line` connector (horizontal desktop, vertical mobile)
- testimonials: 3 quote cards with `format_quote`, fictional personas (name, role, community), initial-based avatar circles rotating `--leaf`/`--sky`/`--clay` (no external images)
- pricing: 3 tiers (e.g., Sprout / Grove / Canopy), price, features, CTA; middle tier highlighted with `--secondary` gold, `.badge`, slight elevation, and text marker
- faq: 5-6 CSS-animated accordion items with rotating chevron Material Symbol
- cta: centered block, `Fraunces` headline, inline-validated newsletter form, `--foliage` + blur glow backdrop
- footer: grouped secondary link columns (e.g., Product, Community, Learn, Legal), `aria-label` icon links, copyright

## DO / DONT
- do: ship `#fefefe` (never `#ffffff`) for `--bg-secondary`; map spec tokens (`--color-bg`, `--font-sans`) to canonical vars; build all Art-Nouveau curves/flourishes in pure CSS; validate both light and dark AA contrast before finalizing
- dont: never use inline `<svg>`, local icon files, external images, pure `#ffffff` backgrounds, raw hex in Tailwind utilities, or lorem ipsum
