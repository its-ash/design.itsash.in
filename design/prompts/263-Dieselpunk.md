# THEME: Dieselpunk
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: interwar/WWII industrial machine-age retrofuturism; Art Deco + military-industrial forms, muted metals, propaganda-poster palette, streamlined engines, zeppelins, riveted steel, dramatic shadow; refs: BioShock, Sky Captain and the World of Tomorrow
- brand: fictional product with English copy in Dieselpunk propaganda-poster voice (imperative, industrial, confident, e.g. "Forge Ahead", "Built to Outlast", "Standard Issue")

## TOKENS
- light: derived aged propaganda-poster paper under `.light` and `@media (prefers-color-scheme: light)`: `--bg-primary` `#ece3cf` cream family; `--bg-secondary`/`--bg-tertiary` lighter paper tints; `--text-primary: #23201a`; `--text-secondary: #5f5541`; `--border-default: #5c5138`; `--primary: #b5461f` (darken to ~`#9c3a18` as text on light bg); `--secondary` darkened to ~`#6e7c45` for light-mode text; near-white `#fefefe` (never `#ffffff`)
- dark: default/flagship in `:root` and `.dark`: `--bg-primary: #23201a`; `--bg-secondary: #2e2a22`; `--bg-tertiary: #3a352b`; `--text-primary: #ece3cf`; `--text-secondary: #b8ab8c`; `--primary: #b5461f` (rust); `--secondary: #8a9a5b` (olive); `--border-default: #6b5f45`; `--rivet: #4a4436`; `--text-success`/`--border-success` derived from olive, `--text-error`/`--border-error` derived from rust; signature tokens: `--rivet-dot` (corner rivet `radial-gradient`) and `--hazard-stripe` (diagonal rust/olive `repeating-linear-gradient`)
- shape: `--radius-sm: 2px`; `--radius-md: 3px`; `--radius-lg: 4px` (sharp industrial, never rounded); `--radius-pill: 999px` (badges only); `--shadow-sm: 0 1px 3px rgba(0,0,0,0.5)`; `--shadow-md: 0 4px 10px rgba(0,0,0,0.55)`; `--shadow-lg: 0 10px 24px rgba(0,0,0,0.6)`; `--space-1` to `--space-24` + `--spacing-gap`; `--z-dropdown: 100`, `--z-modal: 1000`, `--z-toast: 1100`
- motion: `--transition-fast: 0.15s`; `--transition-normal: 0.3s`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `prefers-reduced-motion: reduce` disables all transitions and transforms

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Oswald` 400-700 (`--font-base`, fallback `'Arial Narrow', sans-serif`), `Bebas Neue` 400 (`--font-display`, fallback `'Oswald', sans-serif`), `--font-mono: 'Courier New', ui-monospace, monospace` (technical/stencil labels, stats, prices)
- scale: fluid `clamp()` display sizing; Bebas Neue uppercase with generous letter-spacing for headlines
- icons: Google Material Symbols (`light_mode`/`dark_mode` toggle, check icons, stars, chevron)

## COMPONENT OVERRIDES
- btn: `.btn--primary` keeps hazard-stripe bottom border (`border-image: var(--hazard-stripe) 1`); hover `filter: brightness(1.12)` + shadow shift; `:focus-visible` ring in `--secondary` (olive); active `scale(0.97)`; `.btn--danger` rust-red family
- card: `.card` with riveted 4-corner dots (`--rivet-dot`), 2px border, `--shadow-md`; hover `translateY(-2px)` + shadow shift on interactive cards only; `.skeleton` shimmer class
- other: `.nav` riveted panel; `.input-group` with `color-mix` focus ring on `--primary`; `.badge` pill; BEM naming (`.pricing-card--featured`, `.faq__panel`, `.footer__column`)

## SECTIONS
- header: sticky riveted `.nav` with Bebas Neue wordmark, section links, theme toggle, primary CTA
- hero: `.badge` kicker, oversized Bebas Neue `h1` (`clamp()`), `--text-secondary` subcopy, `.btn--primary` hazard-stripe + secondary `.btn`, CSS-only decorative motif (zeppelin silhouette or Art Deco sunburst via gradients/`clip-path`), optional mono stats strip
- features: 3 riveted `.card`s in flex row, Material Symbol icon, display-font title, body copy
- how_it_works: 3 steps with oversized Art Deco numerals (`01`, `02`, `03`) in display font, connected by dashed CSS pipeline line
- testimonials: 3 cards with quote, CSS initials circle avatar, `--text-secondary` name/role, Material Symbol stars with `aria-label`
- pricing: 3 tiers; middle `.pricing-card--featured` with hazard-stripe top edge and `.badge` ("Standard Issue"), display-font price, Material Symbol check list, `.btn--primary` on featured tier
- faq: 5-6 accordion items (`grid-template-rows: 0fr -> 1fr`, rotating Material Symbol chevron)
- cta: full-width riveted panel, display headline, inline email `.input-group` demonstrating default -> loading -> success/error with `aria-live`
- footer: flex columns (Product, Company, Resources, Legal), Material Symbol social links, mono copyright, back-to-top link

## DO / DONT
- do: build all decorative motifs (zeppelin silhouettes, Art Deco sunburst rays, rivets, hazard stripes, pipes) with pure CSS gradients, borders, or `clip-path`; keep radii sharp (2-4px except badges)
- dont: use inline SVG, local icon files, `#ffffff`, rounded cards, or lorem ipsum
