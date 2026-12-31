# THEME: Lambe-Lambe Brasileiro
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Brazilian folk-urban street poster aesthetic; torn-poster/collage paper, dense informational layouts, overlapping graphic bands, woodcut-style impact
- brand: English copy in activist street-poster voice (short, punchy, uppercase headlines)

## TOKENS
- light: light mode ONLY (omit `@media (prefers-color-scheme: dark)`, `.dark`, `localStorage`, and theme toggle): `--primary: #FF0000` (vibrant red); `--accent-yellow: #FFD700`; `--accent-green: #006400`; `--accent-orange: #FF6600`; `--accent-blue: #0066CC`; `--accent-pink: #FF1493`; `--ink: #000000`; `--paper: #F5E9D3` (warm paper tone); near-white `#fefefe` (never `#ffffff`); contrast: light bg pairs with `#000000`, dark/saturated bg pairs with `#FFD700` or `#fefefe`
- dark: omitted per explicit Light-mode-only exception
- shape: `--radius-sm: 0`; `--radius-md: 2px`; `--radius-lg: 4px` (sharp-edged); `--shadow-sm: 2px 2px 0px #000`; `--shadow-md: 4px 4px 0px #000` (hard offset shadows only, zero blur, no spread glow); 3-4px solid `#000` borders; `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast: 0.15s`; `--transition-normal: 0.3s`; `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Anton` (display headlines), `Oswald` 500-700 (subheads/body emphasis), `Roboto` (`--font-base`)
- scale: fluid `clamp()`; headlines `font-weight: 700-900`, `text-transform: uppercase`, poster letter-spacing, `text-shadow: 2px 2px 0px rgba(0,0,0,0.3)`; small caps labels, numbered lists, stacked typographic hierarchy
- icons: Google Material Symbols only; large symbols rendered in woodcut style (heavy weight, black fill, high contrast) inside framed blocks as illustration substitutes

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-primary`, `.btn-secondary`, `.btn-danger` (red fill, 3px `#000` border, hard shadow); uppercase Oswald/Anton text; hover grows shadow (`6px 6px 0px #000`) + `translate(-2px, -2px)`; focus 3px outline ring in `--accent-yellow`; active `scale(0.97)`
- card: `--bg-secondary` paper tone, 3-4px `#000` border, hard shadow, max `--radius-lg`; hover `translateY(-2px)` + enlarged hard shadow; `focus-within` thickens/shifts border
- other: layered CSS backgrounds simulating torn-poster/collage paper (subtle `repeating-linear-gradient` noise, overlapping color blocks with `rotate(-1deg)` on decorative elements); rotated yellow banner ribbon behind section titles; `.input-group` with yellow focus ring, green valid border + check icon, red invalid border + error icon/text

## SECTIONS
- header: street-poster nav links and CTA (no dark mode toggle)
- hero: dense street-poster composition with overlapping rotated yellow banner ribbons, woodcut-style Material Symbol block graphic, 3-4px `#000` borders
- features: 3 cards with 3-4px `#000` borders, hard offset shadows, framed woodcut-style Material Symbols
- how_it_works: 3 numbered steps (stacked step cards may use `align-items: stretch` with CSS comment)
- testimonials: 3 framed quote cards with 3-4px `#000` borders and hard offset shadows
- pricing: 3 tiers with 3-4px `#000` borders and hard offset shadows
- faq: accordion with animated `max-height`/transform, `aria-expanded`, rotating Material Symbol chevron
- cta: Final CTA with optional email `.input-group`
- footer: secondary links in flex columns

## DO / DONT
- do: use hard offset shadows only (`2px 2px 0px #000`, `4px 4px 0px #000`, `6px 6px 0px #000`); pair yellow only with black; omit dark mode CSS/JS/toggle
- dont: use blur/spread glow shadows, `#ffffff`, yellow text on white, inline SVG, local icons, dark mode toggle, or lorem ipsum
