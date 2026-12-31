# THEME: Precision Lithography Style (EUV Semiconductor Lithography)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Industrial & Mechanical; scientific, precise, "2026+ Microchip Revolution" era; pure-CSS EUV beam visualizations, machine diagrams, machined edges, monospace telemetry; Tailwind CSS (Play CDN) for layout/spacing/responsive utilities only + `style.css` tokens/components; full Light + Dark modes (`localStorage` + `prefers-color-scheme`).
- brand: plausible invented EUV lithography systems company; realistic English technical copy (13.5 nm wavelength, <= 8 nm resolution, 200 WPH throughput).

## TOKENS
- light: `:root`; `--primary: #003366` (Scientific Blue); `--secondary: #00BFFF` (Electric Blue); `--bg-primary: #fefefe` (never pure `#FFFFFF`); `--bg-secondary: #F4F6F9` (cleanroom gray; hero/section gradient `linear-gradient(to bottom, #F8F8F8, #fefefe)`); `--text-primary: #003366`; `--text-secondary: #36454F` (Dark Gray); `--text-success: #0A8A3C` (readable green; reserve `#00FF00` strictly for glow accents/dark mode); `--text-error: #C62828`; `--border-default: #D3D3D3`; `--border-success`; `--border-error`; metallic Silver `#C0C0C0` (accents, dividers, diagram strokes); Orange `#FFA500` (highlight/warning accent only, e.g., featured badge, hot markers, never error/low-contrast text).
- dark: `.dark` and `@media (prefers-color-scheme: dark)`; `--bg-primary: #0A1626` (deep scientific navy); `--bg-secondary: #10233B`; `--text-primary: #EAF2FA`; `--text-secondary: #C0C0C0` (Silver); interactive accents `#00BFFF`; dark primary button `#00BFFF` bg + dark navy text; `--text-success: #00FF00`; `--text-error: #FF6B6B`; `--border-default: #2C4A6B`.
- shape: sharp machined edges `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px` (nothing pill-shaped); `--shadow-sm: 0 2px 5px rgba(0,0,0,0.05)`; `--shadow-md: 0 8px 24px rgba(0,20,45,0.12)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 100`; `--z-modal: 1000`; `--z-toast: 1100`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: ease-in-out`; Electric Blue box-shadow glows, sweeping EUV beam animation, traveling manufacturing track pulse, ticking counters; `prefers-reduced-motion` disables beam sweeps, counters, and scroll reveals.

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Source Sans 3'` (replaces Source Sans Pro) and `--font-mono: 'IBM Plex Mono'` via Google Fonts `<link>` + `preconnect`.
- scale: clean technical Sans copy; `--font-mono` for data readouts, spec labels, coordinates, step numbers (`01`/`02`/`03`), technical annotations, and "RECOMMENDED" badge.
- icons: Google Material Symbols (Outlined variable font): `dark_mode`, `light_mode`, `format_quote`, `check`, `expand_more`, `close`; zero inline SVGs or local icon files.

## COMPONENT OVERRIDES
- btn: `.btn--primary`, `.btn--outline`, `.btn--danger` (distinct in both themes); dark mode primary uses `#00BFFF` fill + dark navy text; 44x44px min touch target; active `scale(0.97)`.
- card: `.card` on `--bg-secondary`, `--border-default`, sharp machined radii; focus-within border `--secondary`; `.card--skeleton` shimmer + `.card--empty` fallback pattern; `.pricing-card--featured` uses Electric Blue border, subtle glow, monospace uppercase "RECOMMENDED" badge (Orange `#FFA500` allowed with accessible pairing).
- other: spec-mandated verbatim classes `.euv-beam-animation` (layered `linear-gradient` beams, Electric Blue core, Silver halo, keyframed sweep/pulse) and `.machine-diagram` (pure-CSS EUV schematic in modal with modular blocks, animated beam lines, pulsing nodes, monospace labels `LIGHT SOURCE`, `OPTICS CHAIN`, `WAFER STAGE`); `.input-group` in Final CTA; `.modal` opened from Hero secondary CTA.

## SECTIONS
- header: sticky, `background: var(--bg-primary)`, `border-bottom: 1px solid var(--border-default)`, `box-shadow: 0 2px 5px rgba(0,0,0,0.05)`; brand logo, nav links (Electric Blue underline hover + focus ring), theme toggle (`dark_mode`/`light_mode`), CTA button, mobile hamburger (`aria-expanded`).
- hero: 2-col desktop flex; Left: headline, subheadline, `.btn--primary` ("Request a System Demo"), `.btn--outline` ("View Process Diagram" opening `.modal`), below copy `--font-mono` readout strip (`WAVELENGTH 13.5 NM · RESOLUTION <= 8 NM · THROUGHPUT 200 WPH`) with animated counters; Right: `.euv-beam-animation`.
- features: 3 `.card` modules (3-col -> 1-col), each with Material Symbol inside bordered "component socket" square, title, description.
- how_it_works: 3 steps in horizontal track (vertical mobile) with CSS-animated beam/pulse along connecting track, `--font-mono` markers (`01`/`02`/`03`), Material Symbol, title, description; progressive `IntersectionObserver` reveal (visible without JS).
- testimonials: 3 quote `.card`s with CSS circle initials avatar (`--primary` bg, light text), `format_quote` icon, quote, name, role, company.
- pricing: 3 tiers; middle `.pricing-card--featured` with Electric Blue border, glow, Orange/monospace "RECOMMENDED" badge, `check` icons; featured CTA `.btn--primary`, others `.btn--outline`.
- faq: native `<details>`/`<summary>` accordion (`justify-content: space-between`, `expand_more` rotating 180deg when open).
- cta: full-width Scientific Blue -> Electric Blue gradient (light) / navy glow (dark) band with headline + email `.input-group` (`.btn--primary` simulated loading -> success/error with `aria-live`).
- footer: 4 secondary link columns (Product, Company, Resources, Legal), repeated brand mark, copyright line.
- extra (modal): Process Diagram `.modal` opened by Hero "View Process Diagram", rendering `.machine-diagram` (`LIGHT SOURCE`, `OPTICS CHAIN`, `WAFER STAGE`), full focus trap, `Esc` + overlay close, scroll lock.

## DO / DONT
- do: enforce sharp machined radii (2/4/8px), pure-CSS `.euv-beam-animation` and `.machine-diagram` (retained verbatim alongside BEM), `IBM Plex Mono` telemetry readouts, and `#0A8A3C` readable success text on light.
- dont: use pill-shaped radii, `#FFFFFF` pure white background, `#00FF00` as text on light backgrounds, `#FFA500` as error color, inline SVGs/images, or hardcoded hex outside `:root`/`.dark`.
