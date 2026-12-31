# THEME: Ember & Amethyst Premium
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Vibrant & Bold Luxury (2020s Expressive Premium); fiery warmth fused with regal depth; dark chocolate/purple alternating with warm cream
- brand: English marketing copy across all sections; no lorem-ipsum-only placeholders

## TOKENS
- light: base bg `--cream: #F5F9CE` (near-white `#fefefe` when needed, never `#ffffff`); text `#450E16` / `#432E6F`; alternating dark sections `#450E16` or `linear-gradient(135deg, #450E16, #432E6F)` with `#F5F9CE` text; `--primary: #FFA102` (Vivid Orange, action); `--secondary: #432E6F` (Her Highness Purple, structure); `--accent-red: #DD5533` (Frozen Tomato Red, emphasis); `--crimson: #BC2D29` (Ginshu Crimson); `--chocolate: #450E16` (Rum Chocolate); `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: natural theme home; base bg `linear-gradient(135deg, #450E16, #432E6F)` with `#F5F9CE` text; alternates with `#F5F9CE` cream sections and `#450E16` / `#432E6F` text; verify orange-on-chocolate and cream-on-purple contrast
- shape: `--radius-sm: 6px`; `--radius-md: 8px`; `--radius-lg: 16px`; `--shadow-sm`, `--shadow-md`, `--shadow-dramatic: 0 8px 24px rgba(69,14,22,0.35)` (deepens on hover); `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast: 0.2s`; `--transition-normal: 0.4s`; `--ease-standard: ease-out`; `transition: all 0.4s ease-out` on state changes; vibrant hover shifts (orange to `#DD5533`, purple to `#BC2D29`); CSS-only hero entrance respecting `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-display: 'Cormorant Garamond', serif` (headlines, `letter-spacing: 0.02em` to `0.05em`); `--font-body: 'Source Sans 3', sans-serif`
- scale: large tracked Cormorant Garamond hero headline; serif card, step, pricing, testimonial quote, and FAQ question typography; Source Sans 3 body copy
- icons: Google Material Symbols exclusively (no inline SVGs or local icon files); hamburger, sun/moon toggle, feature badges, steps, 5-star ratings, pricing checkmarks, FAQ chevrons, social links, modal close, input status

## COMPONENT OVERRIDES
- btn: `.btn-primary` `--primary` (`#FFA102`) bg + warm ambient glow `box-shadow: 0 0 24px rgba(255,161,2,0.45)` intensifying on hover; hover shifts orange to `#DD5533`; `.btn-outline` transparent + themed border; `.btn-danger` `#BC2D29` (Ginshu Crimson) in both modes; active `transform: scale(0.97)`; loading state on Final CTA and pricing CTAs
- card: `.card` uses `--bg-secondary` + `--shadow-dramatic`; hover `translateY(-2px)` + deepened shadow + vibrant border color shift; feature icon sits in gradient-tinted badge
- other: pure CSS `clip-path` geometric accents (angled section dividers, decorative polygons, angled hero/CTA edges via pseudo-elements); optional newsletter capture and "Get Started" modal (`--z-modal`)

## SECTIONS
- header: sticky row; Cormorant Garamond wordmark, nav links (mobile hamburger Material Symbol), sun/moon theme toggle; backdrop blur + elevated shadow on scroll
- hero: full-viewport centered column over orange-to-purple diagonal gradient overlay + `clip-path` angled edge; large tracked serif headline, subheadline, glowing `.btn-primary` + `.btn-outline`; CSS-only entrance
- features: 3 `.card` items (row to column); Material Symbol in gradient-tinted badge, serif title, body copy
- how_it_works: 3 numbered steps (`01`/`02`/`03`) connected by CSS pseudo-element geometric accent lines; Material Symbol, serif title, short description; alternating section bg
- testimonials: 3 `.card` items (row to column); serif quote, author name, role, 5-star Material Symbols rating
- pricing: 3 tiers (row to column); middle tier elevated (larger scale or `--shadow-dramatic`), "Most Popular" badge (`--accent-red`), glowing `.btn-primary`; side tiers use `.btn-outline`; Material Symbol checkmarks
- faq: accordion (`<details>`/`<summary>` or `aria-expanded`); serif question + Material Symbol chevron rotating `180deg` over `400ms ease-out`
- cta: full-width centered column with diagonal orange-to-purple gradient overlay + `clip-path` angled edge; serif headline, subheadline, large glowing `.btn-primary`
- footer: multi-column flex (stacked on mobile); brand block, Product/Company/Legal link groups, social Material Symbol links, copyright

## DO / DONT
- do: alternate dark Rum Chocolate/Purple gradient sections with Yoghurt Cream `#F5F9CE` sections; preserve warm `#FFA102` CTA glow and `400ms ease-out` color shifts
- dont: use `#ffffff` pure white in light mode (use `#F5F9CE` or `#fefefe`); use inline SVGs or local icon files; omit `clip-path` angled section/hero accents
