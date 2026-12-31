# THEME: Flat Design Produtivo
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Corporate & SaaS; 2026+ Digital Productivity; simple, efficient, modern, vibrant, focused; strict flat UI with zero shadows and zero gradients; solid vibrant colors; click color-feedback micro-interactions; fast, direct transitions; English copy (translate Portuguese source concepts such as "Produtividade Digital" -> "Digital Productivity")
- brand: invented believable task management / productivity SaaS app name, headlines, feature copy, 3 named testimonials with roles, 3 pricing tiers with realistic prices, 5-6 FAQ Q&As, and footer link labels; zero lorem ipsum

## TOKENS
- light: primary experience (light-mode-only source); `--primary: #00BFFF` (Sky Blue); `--secondary: #32CD32` (Lime Green); `--bg-primary: #FFFFFF` (explicit palette exception; reserve `#fefefe` only for near-white surfaces outside palette); `--bg-secondary: #F0F0F0` (Light Gray); `--text-primary: #333333`; `--text-secondary: #6E6E6E`; `--text-success: #2E7D32` (darkened lime for light text; raw `#32CD32` is fill/border-only with `#333333` text); `--text-error: #D32F2F` (single palette extension); `--border-default: #F0F0F0`; `--border-error: #D32F2F`; `--border-success: #32CD32`; accents `--accent-orange: #FF8C00`, `--accent-purple: #9370DB`, `--accent-yellow: #FFD700`, `--bg-dark: #333333`; contrast pairs: fills `#00BFFF`/`#32CD32`/`#FFD700`/`#FF8C00` -> `#333333` text; fill `#333333` -> `#FFFFFF`/`#F0F0F0` text; fill `#9370DB` -> `#FFFFFF` bold/large text only (else decorative icons/shapes); dark bg -> vibrant accents OK as text (>=4.5:1), never `#333333` text on dark
- dark: full dark token set + toggle required via `.dark` and `@media (prefers-color-scheme: dark)`; `--bg-primary: #1E1E1E`; `--bg-secondary: #2A2A2A`; `--text-primary: #F0F0F0`; `--text-secondary: #B0B0B0`; `--border-default: #3A3A3A`; keep vibrant accents at full saturation; zero shadows and zero gradients
- shape: `--radius-sm: 4px`; `--radius-md: 8px`; `--radius-lg: 16px`; `--shadow-sm: none`; `--shadow-md: none` (declared per architecture, resolved to `none`); `--spacing-gap: 1rem`; `--spacing-gap-lg: 2rem`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; max container `1200px`
- motion: `--transition-fast: 0.15s ease-in-out`; `--transition-normal: all 0.2s ease-in-out`; `--ease-standard: ease-in-out` (fast and direct; no bouncy or spring easings)

## TYPOGRAPHY & ICONS
- fonts: `--font-base: "Open Sans", sans-serif` (Google Fonts weights 400, 600, 700, 800)
- scale: fluid `clamp()` scale; headings weight 700/800; generous body line-height
- icons: Google Material Symbols Rounded via official Google Fonts link; `.simple-icon` class for sizing and `font-variation-settings`; theme toggle uses sun/moon glyphs; no raw inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `.flat-button` BEM (`--primary` #00BFFF/#333333, `--secondary` #32CD32/#333333, `--dark` #333333/#FFFFFF, `--ghost` transparent + 2px solid `currentColor` border, `--danger` #D32F2F/#FFFFFF); `--radius-sm`; weight 700; hover `filter: brightness(0.92)` (`--transition-fast`); focus 2px solid outline (`--accent-orange` light, `--primary` dark) + 2px offset; active `scale(0.97)` + signature color-feedback flash (fill swaps to complementary vibrant color during press); loading solid-color CSS ring spinner (`currentColor`) or rotating Material Symbol; success flips lime green + check icon, error flips red + error icon
- card: `.vibrant-card` BEM (`--feature`, `--pricing`, `--testimonial`); white or `--bg-secondary` surfaces with solid flat blocks / 1px `--border-default` rules; hover has zero shadow elevation, instead 4px vibrant top accent bar and/or background tint shift + optional `translateY(-2px)`; flat skeleton uses solid gray opacity pulse (`0.5 <-> 1.0`, no gradient shimmer); empty state places Material Symbol inside flat colored square + guidance text
- other: strict BEM anchored on `.flat-button`, `.vibrant-card`, `.simple-icon` (Tailwind `@layer`/`@apply` or custom CSS mapped to tokens); input focus uses flat 2px solid `--primary` ring (no glow); modal backdrop flat solid `rgba(51,51,51,0.6)` (no blur, no gradient); FAQ accordion CSS-animated via `grid-template-rows` or `max-height` (`--transition-normal`) + 180deg chevron rotation

## SECTIONS
- header: sticky flat white bar, 1px `--border-default` bottom rule; flat colored square/circle logo mark + wordmark; anchors (Features, How It Works, Pricing, FAQ); sun/moon theme toggle; "Get Started" `.flat-button--primary`; mobile Material Symbol hamburger -> flat slide-down panel
- hero: two-column flex; left: flat lime pill eyebrow (`#333` text), bold H1 (e.g. "Turn chaos into checked-off tasks"), subheadline, `.flat-button--primary` + `.flat-button--ghost`, trust row (flat initial avatars + stat); right: pure-CSS flat app mockup (`aria-hidden`) with task cards, flat checkboxes (sky blue, lime, orange), lime progress bar, solid geometric accents (circle, square, quarter-circle); zero photos
- features: `--bg-secondary` bg; 3 `.vibrant-card--feature` cards; `.simple-icon` in flat colored square (sky blue, lime green, orange), bold title, 2-3 lines copy (e.g. Smart Task Organization, Focus Timers, Team Collaboration); hover reveals top accent bar + `translateY(-2px)`
- how_it_works: white bg; horizontal desktop / vertical mobile; 3 steps with numbered flat circles (1 sky blue, 2 lime green, 3 orange, `#333` numerals), Material Symbol, title, short description; flat connector line between steps (vertical or hidden on mobile)
- testimonials: `--bg-secondary` bg; 3 `.vibrant-card--testimonial` cards; flat initial avatar in vibrant circle, five `--accent-yellow` star Material Symbols, quote, name, role
- pricing: white bg; flat monthly/yearly pill toggle (sliding solid knob, `aria-pressed`, `aria-live` price update); 3 `.vibrant-card--pricing` tiers: Starter (Free), Pro (highlighted `#333333` fill, white text, lime "Most Popular" badge, slightly larger, `.flat-button--primary`), Team; lime check Material Symbols; `.flat-button--ghost` on non-featured tiers
- faq: white bg; centered ~800px column; 5-6 accordion items on `--bg-secondary` surfaces with 1px flat separators
- cta: full-width `--primary` (`#00BFFF`) band with `#333333` text; bold headline, subline, inline flex white email input (`#333` text, flat focus ring) + `.flat-button--dark`; submit validates -> loading -> success (button flips lime green + check icon + toast "You're on the list!") or inline red error
- footer: `--bg-dark` (`#333333`) with `#F0F0F0` text; 4 secondary columns (Product, Company, Resources, Legal) hovering to `--primary`; Material Symbol social links; copyright line

## DO / DONT
- do: enforce zero shadows and zero gradients in both modes; follow contrast pairing table strictly; trigger click color-flash feedback and `IntersectionObserver` scroll-reveal (disabled under reduced motion)
- dont: use photographic images, inline SVGs, local icon files, bouncy/spring easings, gradient shimmer skeletons, blurred modal backdrops, or `#333333` text on dark surfaces
