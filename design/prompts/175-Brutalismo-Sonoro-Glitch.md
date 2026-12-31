# THEME: Brutalismo Sonoro Glitch
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Edgy, raw, underground electronic/sound festival ("SIGNAL // OVERDRIVE", "NO MAINSTREAM. NO MERCY."); dark brutalism, 0px corners, dashed/solid neon borders, RGB-split chromatic aberration, stepped glitch loops, intentional low-res pixel aesthetic
- brand: Fictional underground sound festival with English copy (festival name, date/location in hero); dark mode is default and primary; Tailwind CSS or custom CSS `@layer`/`@apply` mapped to tokens; single consistent naming convention (BEM or `.btn`, `.card`, `.glitch-image`, `.pixel-font`, `.text-overlay`)

## TOKENS
- dark: default & primary mode; `--bg-primary: #1A1A1A` (dark gray base canvas; reserve `#000000` for overlays/backdrops and surface fills); `--bg-secondary: #000000`; `--primary: #FF00FF` (magenta); `--secondary: #00FFFF` (cyan); `--text-primary: #FFFFFF`; `--text-secondary: #32CD32` (lime green); `--text-success: #32CD32`; `--text-error: #FF00FF`; `--border-default: #00FFFF`; `--border-error: #FF00FF`; `--border-success: #32CD32`; `--accent-yellow: #FFFF00`; `--accent-purple: #BF00FF`
- light: mandatory alternative (`@media (prefers-color-scheme: light)` + `.light` class); `--bg-primary: #fefefe` (never `#ffffff`) paired with `#000000` text; keep magenta/cyan accents and tune glitch `text-shadow` intensity for legibility
- shape: `--radius-sm: 0`; `--radius-md: 0`; `--radius-lg: 0`; `--shadow-sm` & `--shadow-md` hard offset shadows with no blur (e.g., `6px 6px 0 var(--primary)`); `--spacing-gap` (define in `:root`); `--z-dropdown`, `--z-modal`, `--z-toast` (define in `:root`)
- motion: `--transition-fast: 120ms`; `--transition-normal: 250ms`; `--ease-standard: steps(3, end)`; `@keyframes glitch-effect` (`0.5s infinite alternate`) applying layered magenta/cyan `text-shadow` offsets and `clip-path`/`transform` jitter on `.glitch` (disabled under `prefers-reduced-motion`)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts via `<link>`: `"Press Start 2P"` bound to `--font-display` (pixelated headings); `"Archivo Black"` or `"Oswald"` bound to `--font-base` (condensed body)
- scale: `clamp()` scaling on pixel headings for mobile; `text-shadow: 2px 2px var(--primary)` chromatic aberration on key headings; `.pixel-font` utility
- icons: Google Material Symbols/Icons only (including rotating `"sync"` loading spinner); zero inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: solid `#000000` fill, `2px dashed var(--secondary)` border, `4px 4px 0 var(--primary)` hard shadow, uppercase pixel font; hover grows shadow (`6px 6px 0`), translates `(-2px, -2px)`, flickers to magenta bg + cyan text; focus 3px solid cyan outline; active `scale(0.97)` + shadow collapse `0 0 0`; success/error brief glitch flicker; `.btn-danger` magenta bg + white text
- card: `--bg-secondary` (`#000000`) fill, `2px dashed var(--secondary)` or solid `var(--primary)` border, hard offset shadow; hover `translateY(-2px)` + RGB-split glitch shake (`text-shadow`/`box-shadow` in magenta+cyan); focus-within solid magenta border; stepped harsh flicker skeleton
- other: `.glitch-image` with `image-rendering: pixelated` + intentional CSS low-res pixelation; `.text-overlay` positions condensed uppercase text over images with magenta/cyan offset shadows; `.modal` uses 90% black backdrop + stepped `clip-path` glitch-slice entrance (not fade); inputs use transparent/black fill, `2px solid #FFFFFF` border, pixel font labels

## SECTIONS
- header: nav + visible theme toggle (`aria-pressed`/`aria-label`)
- hero: `.glitch` headline (`@keyframes glitch-effect`), festival name, date/location, primary CTA, `.glitch-image` / `.text-overlay` visual treatment
- features: 3 brutalist cards with dashed/solid neon borders, hard shadows, glitch hover
- how_it_works: 3 steps (flex row -> col; stacked step lists may justify `align-items: stretch` in CSS comments)
- testimonials: 3 brutalist quote cards
- pricing: 3 tiers; highlight the middle tier
- faq: `<details>`/`<summary>` or ARIA accordion
- cta: high-impact brutalist CTA + input form
- footer: secondary links + copyright

## DO / DONT
- do: default to `#1A1A1A` canvas (reserving `#000000` for overlays/surfaces); pair dark bgs with `#FFFFFF`/`#FFFF00` text and light `#fefefe` with `#000000`; use `steps(3, end)`, harsh stepped skeletons, and intentional `image-rendering: pixelated`
- dont: rounded corners, blurred shadows, pure `#FFFFFF` light background, or active glitch/shake animations under `prefers-reduced-motion`
