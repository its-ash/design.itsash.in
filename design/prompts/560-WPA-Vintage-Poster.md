# THEME: WPA Vintage Poster (PARKWAYS)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1935-1943 Works Progress Administration poster aesthetic; flat screen-printed color areas, bold simplified shapes, limited ink palette (rust/navy/mustard/paper), gradient skies, thick ink rules, hard offset shadows, optimistic public-service tone
- brand: PARKWAYS (fictional national-parks trip-planning service); optimistic 1930s public-service English copy; no lorem ipsum

## TOKENS
- light: `--primary: #c1502e` (rust red-orange); `--secondary: #1c3d5a` (ink navy); `--bg-primary: #e8d9b5` (aged paper); `--bg-secondary: #f0e6c8` (lighter paper); `--surface-strong: #dcc98f`; `--mustard: #d69c2f`; `--text-primary: #1c1c1c`; `--text-secondary: #4a3f2c`; `--text-success: #4f6f46`; `--text-error: #8a3a20`; `--border-default: #1c3d5a`; `--border-error: #8a3a20`; `--border-success: #4f6f46`; `--sky-gradient: linear-gradient(180deg, var(--mustard) 0%, var(--primary) 55%, var(--secondary) 100%)`; `--ink-band: 6px solid var(--border-default)`; `--sun-rays: repeating-conic-gradient(from 0deg, var(--mustard) 0deg 4deg, transparent 4deg 20deg)`; never `#ffffff` (nearest `#fefefe`)
- dark: `.dark` on `<html>` + `color-scheme`; `--bg-primary: #14212f`; `--bg-secondary: #1c3d5a`; `--surface-strong: #2a4a6b`; `--text-primary: #f0e6c8`; `--text-secondary: #c9b98f`; `--primary: #d9663f`; `--secondary: #7fa3c4`; `--mustard: #e2b04a`; `--text-success: #8fb573`; `--text-error: #e2694f`; `--border-default: #3d5a78`; `--border-error: #e2694f`; `--border-success: #8fb573`; `--shadow-sm: 2px 2px 0 #0b1622`; `--shadow-md: 4px 4px 0 #0b1622`; `--shadow-lg: 6px 6px 0 #0b1622`
- shape: `--radius-sm: 0px`, `--radius-md: 0px`, `--radius-lg: 0px`, `--radius-pill: 999px` (pill badges only); `--shadow-sm: 2px 2px 0 var(--border-default)`, `--shadow-md: 4px 4px 0 var(--border-default)`, `--shadow-lg: 6px 6px 0 var(--border-default)`; `--spacing-gap: 24px`, `--space-1`..`--space-24` (4/8/12/16/24/32/48/64/96px); `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`; breakpoints ~480/768/1024px
- motion: `--transition-fast: 120ms`; `--transition-normal: 250ms`; `--ease-standard: linear`

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Bebas Neue', 'Futura', sans-serif` (uppercase, tight tracking for headlines, prices, numerals); `--font-base: 'Jost', 'Century Gothic', sans-serif` (geometric body font; Futura/Century Gothic local fallback only)
- scale: `--text-xs: 0.75rem`, `--text-sm: 0.9rem`, `--text-base: 1rem`, `--text-lg: 1.2rem`, `--text-xl: 1.6rem`, `--text-2xl: 2.2rem`, `--text-3xl: 3rem`, `--text-4xl: 4rem`, `--text-5xl: 5.5rem`; fluid `clamp()` display sizing
- icons: Google Material Symbols Rounded (filled); glyphs: `dark_mode`, `light_mode`, `progress`, `star`, `check`

## COMPONENT OVERRIDES
- btn: `--surface-strong` fill, 3px `--border-default`, `--shadow-sm`, Bebas Neue label; hover print-lift `translate(-2px, -2px)` + `--shadow-md`; focus `outline: 3px solid var(--primary); outline-offset: 2px`; active stamp-press `translate(0, 0); box-shadow: none`; `.btn--primary` sky-gradient fill + `#f0e6c8` cream text; `.btn--secondary`, `.btn--danger` distinct in both themes; `.is-loading` swaps label for rotating `progress`/CSS spinner
- card: `--bg-secondary`, 3px ink border, `--shadow-lg`, 8px `--sky-gradient` top band via `::before`; hover `translateY(-2px)` + shadow shift; `:focus-within` border highlights `--primary`
- other: hand-written custom CSS in `style.css` (no Tailwind) with strict BEM (`.btn--primary`, `.card__title`, `.pricing-card--featured`); newsletter `.input-group` focus uses rust border + `--shadow-sm`, error text >= `--text-sm`; all illustrations/shapes pure CSS (gradients, `clip-path` polygons, borders, `aria-hidden="true"`)

## SECTIONS
- header: sticky `--bg-secondary`, `border-bottom: var(--ink-band)`, Bebas wordmark "PARKWAYS", anchor links (Features, How It Works, Pricing, FAQ), theme toggle, "Start Planning" `.btn--primary`; mobile menu collapse (`aria-expanded`)
- hero: full-bleed `--sky-gradient` + `--sun-rays` overlay + CSS flat scene (sun disc + layered hill silhouettes via `clip-path`); huge uppercase `h1` (e.g., "SEE AMERICA'S PARKS"), 1-line optimistic tagline, primary + secondary CTAs, small `.badge` trust strip
- features: 3 `.card`s; filled Material Symbol inside flat ink-bordered square, Bebas title, 2-3 lines copy (trail maps & guides, community-verified routes, trip-planning tools)
- how_it_works: 3 steps; oversized mustard/rust Bebas numerals (1-3) joined by dotted ink rule, title + 1 sentence (choose park -> plan with guides -> hit the trail)
- testimonials: 3 quote `.card`s; oversized decorative quote mark, CSS circle initials avatar with ink border, name + role (`--text-secondary`), mustard `star` icons
- pricing: 3 tiers: "Rambler" (free), "Explorer" (featured), "Ranger" (family); featured gets thicker border, `--sky-gradient` header band, `.badge` "MOST POPULAR", `.btn--primary` (others `.btn--secondary`); `check` feature icons
- faq: 5-6 accordion items (`<details>`/`<summary>` or ARIA button+region) with rotating chevron
- cta: full-width `--sky-gradient` + `--sun-rays` band, big Bebas headline, newsletter form + `.btn--primary`
- footer: `border-top: var(--ink-band)`, brand + tagline, 3 link groups (Explore / Company / Support), copyright with current year, fine print ("Inspired by the poster art of the WPA, 1935-1943")

## DO / DONT
- do: repeat `--sky-gradient` + `--ink-band` signature motif across nav, card top bands, primary buttons, and final CTA; build all artwork with CSS `clip-path` and gradients
- dont: use `#ffffff`, `border-radius > 0` (except `999px` pill `.badge`), inline SVGs, images, or Tailwind
