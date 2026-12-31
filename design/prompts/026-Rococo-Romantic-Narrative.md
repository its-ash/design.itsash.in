# THEME: Rococo Romantic Narrative (Luxury & Editorial)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 18th-century luxury & editorial romance; dreamy, whimsical, ornate pastels & gold, generous whitespace, chapter-style eyebrows ("Chapter the First - The Art of Correspondence")
- brand: "The Gilded Rose" (Est. 1745) - atelier composing, embellishing, and delivering handcrafted romantic love letters and gift parcels; romantic luxury-editorial English copy ("Where Love Is Written in Gold")

## TOKENS
- light: `--primary: #EBC97A` (gold); `--secondary: #FADADD` (pale pink); `--gold-deep: #D4AF6A`; `--pastel-pink: #FADADD`; `--pastel-blue: #C6E2FF`; `--pastel-mint: #D0F0C0`; `--bg-primary: #FDF6F0` (warm cream, never `#ffffff`); `--bg-secondary: #FEFEFE`; `--text-primary: #6B4C40` (warm cocoa brown); `--text-secondary: #7D6157` (muted brown); `--text-success: #3F7B53`; `--text-error: #B23A48`; `--border-default: #EAD9CD`; `--border-error`, `--border-success`; hero wash `radial-gradient(circle, #FDF6F0 0%, #FADADD 100%)`
- dark: Mandatory "Midnight Salon" override (despite source light-only) via `@media (prefers-color-scheme: dark)` and `.dark` on `<html>`; `--bg-primary: #2B2130` (deep plum); `--bg-secondary: #372B3D`; `--text-primary: #F5EAE0` (cream); `--text-secondary: #CBB9B0`; `--primary: #EBC97A` (gold text permitted ONLY on dark); pastels as low-alpha washes/glows; `localStorage` persistence + header toggle
- shape: `--radius-sm: 4px`; `--radius-md: 12px`; `--radius-lg: 24px`; `--shadow-sm`, `--shadow-md` (warm-tinted from `#6B4C40`); ethereal gold/pink halo glows behind display elements only (never body text); ornate double-border frames; `--spacing-gap: 1.5rem`; `--z-dropdown: 100` (sticky header + mobile nav); `--z-modal: 1000`; `--z-toast: 1100`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; floating ornament loops, shimmer, glow pulse, smooth scroll (all disabled under `prefers-reduced-motion`)

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Great Vibes', cursive`; `--font-heading: 'Cormorant Garamond', serif` (400-700 + italics); `--font-base: 'Jost', sans-serif`; Tailwind CDN or clean custom CSS (`@layer`/`@apply`, zero build steps) mapped strictly to CSS vars
- scale: `Great Vibes` display ONLY (brand wordmark, hero headline `clamp(3rem, ..., 6rem)`, small ornamental accents - NEVER body, labels, buttons, or long text); `Cormorant Garamond` section headings, card titles, prices, italic pull quotes; `Jost` body, nav, letter-spaced uppercase buttons, forms; optional editorial drop cap on hero paragraph
- icons: Google Material Symbols Rounded; signature glyphs: `light_mode`, `dark_mode`, `star` (with `FILL` font-variation + `aria-label="Rated 5 out of 5 stars"`), `check`, `expand_more`, `progress`, `error`

## COMPONENT OVERRIDES
- btn: `.btn--primary` gold fill + `--text-primary` brown text; `.btn--ghost` gold hairline border + theme text; `.btn--danger` defined & distinct in both themes; Jost letter-spaced uppercase label; focus 2px `--gold-deep` outline + 2px offset
- card: `.card` `--radius-lg`, `--border-default`, `--shadow-sm`; hover `translateY(-2px)`; focus-within gold border; `.card--loading` shimmer; `.card--empty`; `.card--featured` gold border, glow, elevation
- other: `.input-group` focus gold ring, valid `check` + `--border-success`, invalid `error` + `--border-error`; FAQ accordion (`.faq__trigger` / `.faq__panel`, `expand_more` 180deg, `grid-template-rows: 0fr -> 1fr`, Esc closes open item, Arrow keys move between triggers); NO modals or popups anywhere on this page

## SECTIONS
- header: sticky translucent cream `backdrop-blur` + gold hairline bottom border; Great Vibes wordmark, anchor links, gold `.btn--primary` "Reserve Your Letter" (-> Final CTA), dark-mode toggle; mobile hamburger disclosure (`--z-dropdown`, Esc closes)
- hero: ~90vh; `radial-gradient(circle, #FDF6F0 0%, #FADADD 100%)` watercolor wash + ethereal glow; ornate frame; chapter eyebrow ("An Atelier of Romantic Correspondence · Est. 1745"); Great Vibes `h1` `clamp()` (~3rem-6rem); Cormorant subheadline; optional drop-cap hero paragraph; primary gold CTA + ghost secondary CTA; scroll cue; subtle floating cherub/rose ornaments (remote placeholder `picsum` with descriptive `alt` + replacement comment, OR pure-CSS ornamental medallions/petal `border-radius` + gradient rings)
- features: 3 flex cards (`flex: 1` -> column on mobile); gold-ringed Material Symbol medallion, Cormorant title, Jost body; rotating pastel accents: `#FADADD` pink / `#C6E2FF` sky blue / `#D0F0C0` mint
- how_it_works: `<ol>` 3 steps (Compose, Embellish, Deliver); Roman numerals I, II, III inside gold medallions; golden-ribbon connector (horizontal desktop / vertical mobile)
- testimonials: 3 quote cards; oversized gold quotation glyph; italic Cormorant pull quote; 5 filled `star` icons (`aria-label="Rated 5 out of 5 stars"`); reviewer name & role; CSS initials medallion avatar (no external avatar images)
- pricing: 3 tiers: "The Love Letter", "The Grand Declaration" (featured: gold border, glow, elevation, "Most Beloved" text badge), "The Royal Commission"; `check` feature lists; featured solid gold CTA / others outline
- faq: 5-6 items (delivery, customization, wax seals, letter privacy, returns) accordion (only disclosure widget, no modals)
- cta: full-width watercolor panel with ethereal glow & ornamental frame; Great Vibes headline; email-capture `.input-group` (simulated async validation, loading spinner, inline `aria-live="polite"` feedback, no `alert()`)
- footer: brand + short blurb + social presence as text links (no faked SVG brand logos); 3 link columns (Atelier, Assistance, Legal); copyright bar

## DO / DONT
- do: reserve `#EBC97A` gold for borders, ornaments, medallions, and button fills with brown text in light mode (allow gold text ONLY on dark); include chapter-style eyebrows; keep all content visible without JS
- dont: introduce ANY modal or popup (accordion only); use `#EBC97A` gold as text on light backgrounds; use `Great Vibes` for body/buttons/labels; use `alert()`, inline SVGs, local images, or fake SVG social logos
