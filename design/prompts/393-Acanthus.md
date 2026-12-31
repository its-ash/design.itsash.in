# THEME: Acanthus
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Classical, decorative, architectural leaf-pattern; Ancient Greece & Rome era; Cultural & Heritage category
- brand: Timeless, craftsmanlike classical-atelier voice in English (e.g., "Acanthus: The Classical Design Atelier"); zero lorem ipsum

## TOKENS
- light: "Parchment Day" (default): `--bg-primary: #F2E8D0` (Parchment); `--bg-secondary: #F5EDD6` (Warm Cream); `--text-primary: #2D3A2D` (Deep Forest); `--text-secondary: #6B5F4E` (Aged Bronze darkened for AA); `--primary: #A08C3A` (Olive Gold); `--secondary: #C67A4B` (Terracotta); `--border-default: #A08C3A`; accents `--accent-stone: #8C8C7A`, `--accent-bronze: #8B7355`, `--accent-sage: #7A8B6A`; feedback `--text-success`/`--border-success: #4E5D42`, `--text-error`/`--border-error: #9C3D2E`; `--emboss: 0 1px 2px rgba(0,0,0,0.1)`. Contrast: Parchment bg pairs only with Deep Forest text; Deep Forest bg pairs only with Parchment text; Olive Gold/Terracotta fills carry Deep Forest text only at large sizes (>=18.66px bold / 24px regular); body-size button labels use Deep Forest fill + Parchment text; adjust lightness +/-10% (preserving hue) if AA fails; near-white max `#fefefe` (never `#ffffff`)
- dark: "Deep Forest Night" (`.dark` + `@media (prefers-color-scheme: dark)`): `--bg-primary: #1F2A1F`; `--bg-secondary: #2D3A2D`; `--text-primary: #F2E8D0`; `--text-secondary: #C9BC9C`; `--primary: #C0A84A`; `--secondary: #D98E63`; `--border-default: #C0A84A`; feedback `--text-success: #9DB38B`, `--text-error: #E08A70` (`--border-success`/`--border-error` lightened); `--emboss: 0 1px 1px rgba(242,232,208,0.12)`; `--shadow-sm`/`--shadow-md` deepen to `rgba(0,0,0,0.4)`
- shape: `--radius-sm: 2px`, `--radius-md: 4px`, `--radius-lg: 8px` (cut-stone edges); `--shadow-sm: 0 2px 8px rgba(0,0,0,0.08)`, `--shadow-md: 0 4px 16px rgba(0,0,0,0.08)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`, `--z-modal: 1100`, `--z-toast: 1200`
- motion: `--transition-fast: 150ms`, `--transition-normal: 350ms`, `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `requestAnimationFrame`-throttled `translate3d` gentle parallax (+/-12px max) on decorative ornaments only, disabled under `prefers-reduced-motion` (transitions opacity-only)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Cinzel` (400/600/700) -> `--font-display: 'Cinzel', serif`; `EB Garamond` (400/500 + italic) -> `--font-base: 'EB Garamond', serif`
- scale: Fluid `clamp()` headings; `--emboss` applied to all Cinzel headings; heading `letter-spacing: 0.04em`; uppercase labels `letter-spacing: 0.08em`
- icons: Google Material Symbols (Rounded) for all functional icons (`dark_mode`/`light_mode`, checks, chevrons, close, social); exception: acanthus scrollwork, ornamental borders, and parchment noise texture allowed as SVG data-URIs referenced solely from CSS (`background-image`, `border-image-source`), never inline `<svg>` in HTML

## COMPONENT OVERRIDES
- btn: `.btn` Cinzel 600 uppercase, `--radius-sm`, 1px `--primary` border; `.btn--primary` Deep Forest fill, Parchment text, Olive Gold hairline; `.btn--secondary` transparent, themed text, gold border; `.btn--danger` distinct in both themes; `.is-loading` border-top CSS spinner; `.is-success`/`.is-error` tinted via `--text-success`/`--text-error` + Material Symbol
- card: `.card` `--bg-secondary`, 1px `--border-default`, `--radius-md`, `--shadow-sm`, hover `translateY(-2px)` + `--shadow-md`, `:focus-within` gold border; `.card--featured` 2px Olive Gold border + engraved "Most Chosen" plaque badge; `.card--skeleton` shimmer; feature cards carry engraved circular medallion holding Material Symbol; testimonial cards have oversized serif quote glyph via CSS `::before` + circular initials attribution medallion
- other: `.ornament-divider` classical column divider (fluted `repeating-linear-gradient` shaft + capital/base border stacks); `.input-group` wraps `<label>`, `<input type="email">`, error `<p>`, submit `.btn` (col mobile, row desktop); optional dialog modal (backdrop `rgba(45,58,45,0.6)`, 350ms transition) + fixed toast at `--z-toast`; FAQ `<button aria-expanded>` with 350ms rotating chevron; clean custom CSS in `@layer base, components, utilities` (no build step)

## SECTIONS
- header: Sticky; embossed Cinzel wordmark, anchor nav (Features, How It Works, Testimonials, Pricing, FAQ), Material Symbol theme toggle, hamburger mobile menu
- hero: Full-height Parchment panel; layered radial vignette + SVG-noise data-URI texture; acanthus scroll frame via CSS `border-image` (fallback `1px solid #A08C3A`); embossed Cinzel headline, Garamond subheadline, primary + secondary CTAs, parallax ornament layers, column-inspired `.ornament-divider` at base
- features: Engraved-plaque heading; 3 `.card` items with Material Symbol medallions, Cinzel titles, Garamond copy (grid 1 -> 3 cols)
- how_it_works: 3 steps with engraved Roman-numeral medallions (`I`, `II`, `III` real text), connecting gold hairline (hidden on mobile), step titles + copy (flex col -> row)
- testimonials: 3 quote cards with `::before` serif quote glyph + circular initials attribution medallions (skeleton state if async)
- pricing: 3 tiers; middle `.card--featured` with "Most Chosen" plaque badge; feature lists with Material Symbol checks; one `.btn` per tier
- faq: 4-6 classical panel accordion items (Warm Cream on Parchment / Deep Forest on Forest), 350ms chevron rotation
- cta: Full-width band framed top/bottom by acanthus border ornaments; Cinzel headline; email `.input-group`; success triggers `.is-success` + toast
- footer: Deep Forest band with Parchment text in light mode (inverted in dark); subtle top `border-image` ornament; link columns (About, Contact, Privacy, Terms) + Material Symbol social icons + small print

## DO / DONT
- do: Enforce Parchment/Deep Forest contrast pairing; keep custom CSS in `@layer` blocks; apply `--emboss` to Cinzel headings; disable parallax under `prefers-reduced-motion`
- dont: Never use pure `#ffffff` (`#fefefe` max); never set body-size text on Olive Gold/Terracotta fills; never place inline `<svg>` in HTML (SVG data-URIs in CSS only)
