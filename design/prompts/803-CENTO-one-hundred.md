# THEME: CENTO - one hundred
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Glassmorphism, 2020s Digital, soft neumorphic details (cento, hundred, tiles, glass, translucent, blur, grid-layout); frosted surfaces over ink, lavender mist, and gold
- brand: "CENTO - one hundred" (locked); glassmorphism design toolkit of exactly 100 modular glass "tiles" (buttons, cards, inputs, navs); number 100 motif across hero mosaic, stats, and tier names; realistic English copy, no lorem ipsum

## TOKENS
- light: Default theme; `--primary: #141419` (ink); `--secondary: #6a6a78` (slate); `--accent: #c9a84a` (gold); `--bg-primary: #f2f2f8` (near-white lavender); `--bg-secondary: #e8e8f0` (lavender mist); `#fefefe` near-white (never `#ffffff`); `#8a8a96` cool gray; `--text-primary: #141419`; `--text-secondary: #6a6a78`; `--on-primary: #fefefe`; `--on-accent: #141419`; `--text-success: #1e7a46`; `--text-error: #b3261e`; `--border-default: rgba(20,20,25,0.12)`; `--border-error: #b3261e`; `--border-success: #1e7a46`; `--glass-bg: rgba(232,232,240,0.55)`; `--glass-border: rgba(255,255,255,0.65)`; `--glass-blur: 16px`; `--glass-saturate: 160%`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` on `<html>`, `localStorage` key `cento-theme`; `--bg-primary: #141419`; `--bg-secondary: #1c1c24`; `--text-primary: #e8e8f0`; `--text-secondary: #8a8a96`; `--primary: #e8e8f0`; `--on-primary: #141419`; `--glass-bg: rgba(20,20,25,0.55)`; `--glass-border: rgba(232,232,240,0.12)`; `--border-default: rgba(232,232,240,0.14)`; accessible dark `--text-success`/`--text-error` and inverted neumorphic shadows
- shape: `--radius-sm: 8px`; `--radius-md: 14px`; `--radius-lg: 24px`; `--shadow-sm`, `--shadow-md` (dual neumorphic shadows from top-left: `#6a6a78`-tinted shadow + white highlight); `--spacing-gap: 1.5rem`; `--z-dropdown: 100`; `--z-modal: 1000`; `--z-toast: 1100`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `prefers-reduced-motion` strips transforms and stagger to instant swaps

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Space Grotesk` (600/700) -> `--font-display: 'Space Grotesk', sans-serif` (headings, numerals, brand); `Inter` (400/500/600) -> `--font-base: 'Inter', sans-serif` (body, UI)
- scale: Fluid `clamp()` headings; subtle text-shadow on hero `h1`
- icons: Google Material Symbols Rounded (`material-symbols-rounded`); glyphs: `light_mode`, `dark_mode`, `menu`, `progress`, `check_circle`, `error`, `close`, `format_quote`, `check`, `expand_more`, `alternate_email`, `public`, `rss_feed`

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--primary` bg + `--on-primary`), `.btn--accent` (gold `--accent` bg + `--on-accent`), `.btn--glass` (glass tokens + neumorphic shadow), `.btn--danger` (error-tinted glass with `--text-error`); focus-visible: `outline: 2px solid var(--accent); outline-offset: 2px`; `.is-loading`: rotating `progress` icon or CSS spinner with fixed `min-width`
- card: `background: var(--glass-bg)`, `backdrop-filter: blur(var(--glass-blur)) saturate(var(--glass-saturate))`, `1px solid var(--glass-border)`, `--radius-lg`, `--shadow-md`; hover: `translateY(-2px)` + shadow growth + subtle gold border brighten; focus-within: `--accent` border + soft glow ring; `.card--featured`: `--accent` border, "Most popular" `.badge`, slight elevation/scale; `.card--skeleton` shimmer; `.card--empty`
- other: Clean custom CSS (no framework), strict BEM (`.glass-panel`, `.tile`); CSS Grid permitted for macro structures (10x10 hero mosaic, 3-col grids, step flow, footer columns) while flex interiors default to `align-items: center`; neumorphic glass pill theme toggle; glass "Confirm your plan" modal (`role="dialog"`, scale 0.96 -> 1, dark blurred backdrop) wired to every pricing CTA

## SECTIONS
- header: Fixed glass bar (`--z-dropdown`); left "CENTO" wordmark in Space Grotesk with gold "100" mark; center anchor links (Features, How It Works, Testimonials, Pricing, FAQ); right neumorphic theme toggle + `.btn--accent` "Get CENTO"; <768px collapses to `menu` button
- hero: CSS Grid 10x10 mosaic (`aspect-ratio: 1/1`, small gap) of 100 translucent palette-gradient `.tile`s generated via JS loop (`aria-hidden="true"`), staggered load fade, gold `:hover` glow via CSS filters; Space Grotesk `h1` with text-shadow, subcopy, `.btn--accent` + `.btn--glass`, 3 glass stat chips ("100 tiles / 1 kit / 0 clutter" style)
- features: 1->3 grid of `.card`s; Material Symbol inside neumorphic glass circle, title, 2-3 sentence copy, "Learn more" link
- how_it_works: 3 steps (`01 / 02 / 03` gold Space Grotesk numerals over glass tiles) connected by thin rule (hidden on mobile); pick tiles -> compose on grid -> ship glass
- testimonials: 3 glass quote cards; oversized gold `format_quote`, quote, neumorphic glass-circle initials avatar (no external images), name + role
- pricing: 3 tiers: "Dieci" ($10/mo, 10 tiles), "Cinquanta" ($50/mo, 50 tiles, `.card--featured` + "Most popular"), "Cento" ($100/mo, all 100 tiles); `check` bullets; `.btn--accent` on featured, `.btn--glass` on others; all tier CTAs open the plan-confirmation modal (loading -> success feedback)
- faq: 5-6 real Q&As in `grid-template-rows: 0fr -> 1fr` accordion with 180deg rotating `expand_more`
- cta: Full-width `.glass-panel` floating over pure-CSS blurred radial-gradient ink/gold orbs; Space Grotesk statement + `.input-group` + `.btn--accent` "Claim your tiles" -> ~1s loading -> `check_circle` "You're on the list, welcome to the hundred."
- footer: Ink band (`--primary: #141419` bg, `--text-primary: #e8e8f0` text); brand block + Product (Tiles, Pricing, FAQ), Company (About, Journal, Contact), Legal (Privacy, Terms, Licenses); Material Symbols `alternate_email`, `public`, `rss_feed`; copyright "(c) 2025 CENTO - one hundred."

## DO / DONT
- do: Use CSS Grid for macro tile/card/step/footer layouts; apply dual-source neumorphic shadows on theme toggle, icon chips, and glass buttons; generate 100 tiles via JS into `aria-hidden="true"` container
- dont: Never use `#ffffff` (use `#fefefe`); never stack glass on glass without contrast separation; never use external avatar images; never use CSS frameworks
