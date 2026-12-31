# THEME: 90s Grunge Rock ("Grunge Rock dos Anos 90")
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 90s Grunge Rock; raw, gritty, anti-design zine aesthetic, xerox copy artifacts, torn paper, duct tape, misaligned collage
- brand: English copy in authentic 90s zine voice (translated from Portuguese source spec); zero lorem ipsum; footer "printed on recycled pixels" style zine note

## TOKENS
- light: default light grunge paper; `--primary: #2E2E2E` (faded black); `--secondary: #B5A642` (dirty yellow); `--accent-red: #8C2727`; `--accent-orange: #A84700`; `--accent-olive: #6B8E23`; `--accent-blue: #3B5998`; `--bg-primary: #E9E1D4` (off-white paper); `--bg-secondary: #D8CFBE`; `--text-primary: #2E2E2E`; `--text-secondary: #7A7A7A`; `--text-success: #6B8E23`; `--text-error: #8C2727`; `--border-default: #2E2E2E`; `--border-error: #8C2727`; `--border-success: #6B8E23`
- dark: mandatory exception to "Full Light / No Dark" spec via `.dark` + `prefers-color-scheme: dark` fallback; photocopied night zine palette: `--bg-primary: #1C1A17`; `--bg-secondary: #262320`; `--text-primary: #E9E1D4`; `--text-secondary: #A39A8A`; preserve `#B5A642` dirty yellow and `#8C2727` muted red accents
- shape: `--radius-sm: 0px`; `--radius-md: 2px`; `--radius-lg: 4px`; `--shadow-sm`/`--shadow-md` hard offset shadows (`4px 4px 0 rgba(46,46,46,0.9)`, no soft blur); `border: 2px dashed var(--border-default)` and `2px solid` stamps; `--spacing-gap: 1.5rem`; `--z-dropdown: 10`; `--z-modal: 100`; `--z-toast: 200`
- motion: `--transition-fast: 0.15s`; `--transition-normal: 0.3s`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `@keyframes text-flicker` (`0.2s steps` opacity jitter) on ONE hero accent word only; disable flicker, rotation jitter, shimmer under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Special Elite', monospace` (replaces `'Courier New', monospace`); `--font-marker: 'Permanent Marker', cursive`; `--font-headline: 'Oswald', sans-serif` via Google Fonts; Tailwind CDN or custom CSS `@layer`/`@apply` mapped to tokens
- scale: chaotic mixed font families per section; `text-decoration: underline wavy` on key words; deliberate `transform: rotate(-2deg)` / `rotate(1.5deg)` on individual cards, headlines, tape labels (keep flex `align-items: center`)
- icons: Google Material Symbols only

## COMPONENT OVERRIDES
- btn: `.btn-primary`, `.btn-secondary`, `.btn-danger` (muted red `#8C2727`, distinct in both themes); `2px solid` border, hard offset shadow growing to `6px 6px 0` on hover, slight rotation on primary CTAs, dashed `--secondary` focus ring
- card: `--bg-secondary`, `2px solid` border, hard offset shadow, torn-edge top strip via jagged `clip-path` polygon, `:focus-within` `--secondary` border
- other: `.texture-grain` pure CSS repeating-gradient noise/grain + `filter: saturate(0.8) contrast(1.3)` on imagery (no external `distressed-texture.png`); `.xerox` (`filter: contrast(1.3) saturate(0.6)`); `.tape` rotated translucent dirty-yellow rectangle with torn ends; jagged `clip-path` torn paper dividers; muted red/burnt orange sticker badges; inputs with dashed focus ring, olive (`#6B8E23`) valid, muted red (`#8C2727`) invalid; optional pricing tier details modal

## SECTIONS
- header: nav + dark mode toggle (`aria-pressed`, `aria-label`)
- hero: huge chaotic headline (one word rotated, one word `text-flicker`), handwritten-note subtext, primary CTA + secondary link, grainy CSS backdrop, `.tape` label
- features: 3 `.card`s each rotated differently, `.tape` label, Material Symbol icon, punchy copy
- how_it_works: 3 steps styled as photocopied setlist scraps connected by dashed line, misaligned (`margin-left`/rotation) on desktop, stacked below 768px
- testimonials: 3 cut-out `.xerox` clipping quotes with handwritten `--font-marker` attribution
- pricing: 3 `.card` tiers; middle tier highlighted with "PICK THIS ONE" `.tape` sticker, distinct price stamps, feature lists, CTAs
- faq: 5-6 Q&As accordion + optional FAQ search
- cta: full-width muted red (`#8C2727`) band, torn `clip-path` edges, bold headline, email input + button
- footer: secondary links in columns, Material Symbols social icons, copyright, zine note ("printed on recycled pixels" style)

## DO / DONT
- do: recreate grain/distressed/torn-paper effects purely in CSS; wire every button, link, and form to visible behavior or a real target
- dont: use soft blur shadows, external `distressed-texture.png`, `'Courier New'`, or inline SVGs; apply `text-flicker` to more than one hero accent word
