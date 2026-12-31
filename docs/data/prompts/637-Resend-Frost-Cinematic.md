# THEME: Resend Frost Cinematic
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: dark-first theatrical pure-black void (`#000000`) with icy blue-tinted crystalline frost borders, editorial serif hero, and developer terminal accents
- brand: email-infrastructure developer product; real English copy (no lorem ipsum)

## TOKENS
- dark: default canvas; `--bg-primary: #000000`; `--text-primary: #f0f0f0`; `--text-secondary: #a1a4a5`; `--text-success: #22ff99`; `--border-default: rgba(214,235,253,0.19)`; `--ring: 0 0 0 1px rgba(176,199,217,0.145)`; accents: `--accent-orange: #ff801f`, `--accent-green: #22ff99`, `--accent-blue: #3b9eff`, plus yellow and red with opacity scale vars; also defines `--primary`, `--secondary`, `--bg-secondary`, `--text-error`, `--border-success`, `--border-error`
- light: `@media (prefers-color-scheme: light)` + `.light` class override pairing light surfaces (`#fefefe` where near-white needed, never `#ffffff`) with dark text tokens
- shape: `--radius-sm`; `--radius-md: 16px` (cards); `--radius-pill: 9999px` (buttons); `--shadow-sm`; `--shadow-md`; `--ring: 0 0 0 1px rgba(176,199,217,0.145)`; `--spacing-gap`; `--z-dropdown`; `--z-modal`; `--z-toast`
- motion: `--transition-fast`; `--transition-normal`; `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts only via `<link>`: `--font-display` serif (`Playfair Display` or Domaine-equivalent); `--font-heading` geometric sans (`Poppins`); `--font-base` (`Inter`); `--font-mono` (`Commit Mono` or `JetBrains Mono`)
- scale: hero display `96px`, weight `400`, `line-height: 1.00`, `letter-spacing: -0.96px`; section headings `56px`, `letter-spacing: -2.8px`; body `Inter`; code `Commit Mono`
- icons: Google Material Symbols only; no inline SVGs, no local icon files

## COMPONENT OVERRIDES
- btn: pill (`--radius-pill: 9999px`), transparent background, frost border (`rgba(214,235,253,0.19)`), ring shadow (`0 0 0 1px rgba(176,199,217,0.145)`)
- card: `--radius-md: 16px`, frost border (`rgba(214,235,253,0.19)`), ring shadow (`0 0 0 1px rgba(176,199,217,0.145)`)
- other: frost-bordered code/terminal snippet in `--font-mono`; "Popular" pill badge on highlighted pricing tier; `.light` theme toggle (`localStorage` + `prefers-color-scheme` fallback)

## SECTIONS
- header: visible light/dark theme toggle button
- hero: `96px` serif headline, subcopy, two pill CTAs, subtle frost-bordered code/terminal snippet in mono font
- features: 3 cards, each with a Google Material Symbol icon in a distinct accent color, title, description
- how_it_works: 3 numbered steps with accent-colored step markers connected by frost-bordered layout
- testimonials: 3 quote cards with frost borders and attribution
- pricing: 3 tiers; middle tier highlighted with distinct accent border and "Popular" pill badge
- faq: accessible accordion (`<details>`/`<summary>` or ARIA custom)
- cta: large serif statement with pill primary button
- footer: secondary links, copyright, small mono-font tagline

## DO / DONT
- do: keep `#000000` void dark canvas; use `#fefefe` for near-white surfaces; apply multi-color accents (`#ff801f`, `#22ff99`, `#3b9eff`, yellow, red) with opacity scales across features, steps, and pricing tiers
- dont: never use `#ffffff`; never use inline SVGs or local icon files; never use placeholder/lorem ipsum copy
