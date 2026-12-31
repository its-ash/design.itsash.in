# THEME: RAW / HONEST
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: brutalist type foundry; raw, unapologetic, exposed grid lines, hard 2px+ borders, oversized uppercase typography as primary design element
- brand: "RAW / HONEST"; bold, unapologetic English foundry voice; no lorem ipsum

## TOKENS
- light: `--bg-primary:#F4F1EA` (never pure white; `#fefefe` only if near-white needed); `--bg-secondary:#111111` (paired with `#F4F1EA` text); `--primary:#D8FF3E` (acid yellow accent); `--secondary:#111111`; `--text-primary:#111111`; tokens `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: `@media (prefers-color-scheme: dark)` and `.dark`: `--bg-primary:#111111`; `--bg-secondary:#1a1a1a`; `--text-primary:#F4F1EA`; `--text-secondary:#D8FF3E`; `--primary:#D8FF3E`
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`; `--shadow-sm`, `--shadow-md` (hard offset shadows, zero blur, e.g. `4px 4px 0 #111111`); hard 2px+ `#111111` borders; exposed grid lines; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; keyframe horizontal marquee scroll for hero type specimens; subtle entrance animations; honor `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` only: `Space Grotesk` (or `Archivo` / `Inter`) bound to `--font-base`; monospace accents for labels and metadata
- scale: oversized, tight-tracked, uppercase display headings (`<h1>` to `<h4>`)
- icons: Google Material Symbols only; zero inline SVGs, zero local icon files

## COMPONENT OVERRIDES
- btn: hard `#111111` border, `--shadow-md` offset shadow; hover shifts shadow (e.g. `2px 2px 0` to `6px 6px 0`) and/or switches bg to `--primary`; active `transform: scale(0.97)`; `.btn-danger` distinct in light and dark
- card: `--bg-secondary` surface, hard 2px+ borders, offset shadows; hover `translateY(-2px)` + shadow growth
- other: `<details>`/`<summary>` FAQ accordion with CSS open/close transition and visible summary hover; newsletter signup form in footer or final CTA

## SECTIONS
- header: `<header>`/`<nav>` with visible theme toggle (`aria-pressed`, `aria-label`, `localStorage` persistence)
- hero: full-viewport grid; massive `"RAW / HONEST"` headline; acid-yellow (`#D8FF3E`) highlight block; horizontal keyframe marquee scrolling type specimen words; primary CTA button
- features: 3-column grid (1-col mobile); 3 cards with Google Material Symbol icon, bold title, description
- how_it_works: 3-step grid with oversized numerals (`01`, `02`, `03`) and connecting borders
- testimonials: 2-3 quote blocks with attribution in brutalist bordered cards
- pricing: 3-tier grid; middle tier highlighted with `--primary` (`#D8FF3E`) background and `"MOST RAW"` badge; each tier has price, feature list, CTA button
- faq: native `<details>`/`<summary>` accordion with CSS open/close transitions
- cta: full-width inverted final CTA (`--bg-secondary:#111111`, light `#F4F1EA` text) with single dominant button (and optional newsletter signup)
- footer: multi-column grid with secondary links, social links via Google Material Symbols, newsletter signup (if not in final CTA), copyright

## DO / DONT
- do: map Tailwind `@layer`/`@apply` or custom CSS to CSS variables and one consistent BEM or utility naming system; enforce hard 2px+ borders, zero-blur offset shadows, exposed grid lines, monospace metadata, uppercase display type
- dont: pure `#FFFFFF` light background; soft blurred shadows; inline SVGs or local icon files; mixed naming conventions; unrequested placeholders or lorem ipsum
