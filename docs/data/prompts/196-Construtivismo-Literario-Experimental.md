# THEME: Experimental Literary Constructivism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2026+ Visual Narratives; geometric, dynamic, unconventional, creative, engaging, modern; narrative-driven asymmetrical compositions (each section continues a story, no uniform centered stacks), text-and-image collages with overlays, geometric framing, hover/focus/tap hidden-text reveals, abstract page-turn transitions, sharp corners, hard offset shadows
- brand: independent experimental-literature book publisher; original English copy (press name, catalog, submissions, events); CSS-only geometric compositions preferred, or seeded `picsum.photos` with `alt` and `loading="lazy"`

## TOKENS
- light: `--primary: #8B0000` (Dark Red); `--secondary: #36454F` (Charcoal); `--bg-primary: #fefefe` (canvas); `--bg-secondary: #F4F1EA` (paper-tinted surface); `--text-primary: #000000`; `--text-secondary: #36454F`; `--text-success: #6B8E23` (Olive); `--text-error: #CC5500` (Burnt Orange); `--border-default: #36454F`; `--border-error: #CC5500`; `--border-success: #6B8E23`; accents: `--accent-ochre: #CC7722`, `--accent-teal: #008080`, `--accent-olive: #6B8E23`, `--accent-burnt: #CC5500`, `--ink-black: #000000`, `--paper-white: #FFFFFF` (`#FFFFFF` permitted ONLY as fill of collage cutout panels and geometric shapes)
- dark: `@media (prefers-color-scheme: dark)` (first paint) + `.dark` class (persisted in `localStorage`); `--bg-primary: #0D0D0D`; `--bg-secondary: #1C1C1C`; `--text-primary: #fefefe`; `--text-secondary: #B9C0C6`; `--border-default: #3A3F45`; lightened text/border accents for >= 4.5:1 contrast: red `#E06650`, ochre `#E8934A`, teal `#3FA9A5`, olive `#A3B862`, burnt orange `#F07850`; filled primary buttons may keep `#8B0000` with `#fefefe` text in both themes
- shape: `--radius-sm: 0`; `--radius-md: 2px`; `--radius-lg: 4px`; `--shadow-sm: 4px 4px 0 var(--ink-black)` / `--shadow-md: 8px 8px 0 var(--ink-black)`; `--spacing-gap`; `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`; signature `border-bottom: 3px solid var(--primary)` (`#8B0000`) on header/footer/rules; `transform: skewX(2deg)` on decorative blocks and button shells only (counter-skew inner text upright)
- motion: `--transition-fast: 0.15s`; `--transition-normal: 0.4s`; `--ease-standard: ease-in-out` (`transition: var(--transition-normal) var(--ease-standard)` = `all 0.4s ease-in-out`)

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'PT Sans', sans-serif` (body, UI, labels); `--font-serif: 'PT Serif', serif` (display headlines, oversized numerals, pull quotes); Google Fonts `<link>`
- scale: fluid `clamp()` typography; PT Serif vs PT Sans contrast is a core design device; ochre/teal on light backgrounds restricted to large display type (>= 24px or >= 18.66px bold), borders, and decorative shapes
- icons: Google Material Symbols Outlined (ligature-based; `check`, chevron, close, hamburger, social icons)

## COMPONENT OVERRIDES
- btn: `.btn--primary` (dark red), `.btn--secondary` (charcoal/outline), `.btn--ghost`, `.btn--danger` (distinct in both themes); shell may carry `transform: skewX(2deg)` with counter-skewed inner label, straightening to `0deg` on hover; `:active` `scale(0.97)`
- card: `.card--feature` (hidden description revealed via hover, `:focus-within`, AND tap/keyboard mechanism), `.card--pricing`, `.card--testimonial` (serif pull quotes, subtle rotational offsets straightening on hover/focus); hard offset shadow + `translateY(-2px)`/skew shift on hover
- other: clean vanilla CSS with `@layer` (`tokens -> base -> layout -> components -> utilities`), no CSS frameworks; reserved mandatory classes: `.text-collage`, `.geometric-frame`, `.page-turn-effect`; optional conditional "look inside" preview overlay if needed

## SECTIONS
- header: sticky, PT Serif brand wordmark, flex anchor nav (mobile hamburger dropdown `--z-dropdown`, `Esc` closes), theme toggle, `border-bottom: 3px solid var(--primary)`
- hero: asymmetric `.text-collage` (overlapping text blocks + image/geometric panels inside `.geometric-frame`), single `<h1>` mixing PT Serif display + PT Sans accents, subcopy, primary + secondary CTAs, ochre/teal/charcoal decorative shapes, scroll cue hinting at page-turn motif
- features: 3 `.card--feature` cards, Material icon in geometric chip, title, hidden description revealed on hover + `:focus-within` + tap/keyboard interaction
- how_it_works: 3 steps, oversized PT Serif numerals `01`/`02`/`03`, geometric connecting rule, alternating asymmetric alignment, staggered scroll entrance animation
- testimonials: 3 `.card--testimonial` serif pull quotes, oversized quotation glyphs, subtle rotational offsets straightening on hover/focus, name + role attributions
- pricing: 3 `.card--pricing` tiers; middle tier featured with `.geometric-frame` and icon+text badge (e.g., "Editor's Choice"); PT Serif prices, Material `check` feature lists, full-state CTA button
- faq: 5-6 authored Q&As (`<details>`/`<summary>` or button+region), rotating Material chevron, `.page-turn-effect` reveal
- cta: full-bleed dark red (`--primary`) geometric block with skewed edge dividers, PT Serif headline, light text, email capture `.input-group`
- footer: multi-column flex (collapsing to 1 col on mobile), secondary links (About, Catalog, Submissions, Events, Contact, Privacy, Terms), labeled Material social icons, copyright, `border-top: 3px solid var(--primary)`

## DO / DONT
- do: counter-skew inner content inside `skewX(2deg)` shells so text stays upright; support hover + `:focus-within` + tap/keyboard on feature reveals; disable page-turn, shimmer, skew transitions, and entrance transforms under `prefers-reduced-motion`
- dont: no CSS frameworks; never apply `skewX(2deg)` to body copy; never place small ochre/teal text on light backgrounds; never set page canvas to `#ffffff` (use `#fefefe`, `#FFFFFF` only inside collage cutouts/shapes); no hover-only content
