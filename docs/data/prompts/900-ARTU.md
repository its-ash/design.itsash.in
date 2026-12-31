# THEME: ARTU
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Stark Swiss-gallery neo-brutalist minimalism; single-weight Inter 400 hierarchy, 0px radii, 1px black hairlines, terminal-lime footer band
- brand: Fictional brand, products, and English copy; never use "ARTU", its logo, trademarks, or product names; no lorem-ipsum-only copy

## TOKENS
- light: `--color-canvas-white: #ffffff` (base canvas; `#fefefe` where near-white needed); `--color-ink-black: #000000` (text, `1px` borders, nav, arrows); `--color-terminal-lime: #d7ff66` (exclusively footer band and max one terminal surface); `--color-signal-red: #ff1313` (exclusively `1px` decorative strokes; never body/CTAs/headings); mapped `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success` with contrast pairing
- dark: `@media (prefers-color-scheme: dark)` & `.dark`: invert canvas/ink pairing (dark bg, light text); keep `#d7ff66` footer band and `#ff1313` decorative strokes with valid contrast
- shape: `--radius-sm: 0px; --radius-md: 0px; --radius-lg: 0px` (`0px` everywhere: buttons, cards, images, tags); `--shadow-sm: none; --shadow-md: none`; `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: `--font-base` / `--font-helveticaneuepro`: Inter (Google Fonts HelveticaNeuePro substitute); single weight `400` ONLY (no bold, no light, no italic); hierarchy via size, case, and tracking only
- scale: `18 / 20 / 24 / 32px`; lh `1.00-1.20`; tracking `0.014em` body to `0.024em` display; logo lowercase; all nav and footer text uppercase with positive tracking (`0.022em` nav)
- icons: Google Material Symbols/Icons only; `18px` black carousel arrows (`← →`); no inline SVGs or local files

## COMPONENT OVERRIDES
- btn: `0px` radius, weight `400` only, flat/hairline aesthetic
- card: `0px` radius, subtle `1px` black hairline border, no shadows
- other: single-column gallery scroll; `1px solid #000000` hairline section dividers; no sticky header, sidebar, or modal unless explicitly required by a section interaction

## SECTIONS
- header: non-sticky, no bg fill, no border; `17px` padding-top, `32px` item gap, `11px` row gap; left lowercase logo (`400`, `18-20px`, `#000000`); center comma-separated uppercase nav (`PRODUCTS, STORES, ABOUT, NEWS, CONTACTS`, `400`, tracking `0.022em`); far-right uppercase `EN, CART (0), MENU`
- hero: full-bleed `0px` image, `1px` black hairline bottom, no overlay/caption/button; `18px` black carousel arrows (`← →`) bottom-right on white margin
- features: 3 flat `0px` cards in hairline-separated gallery aesthetic; weight `400` type only
- how_it_works: 3 steps in flat, hairline-separated, single-weight `400` whitespace layout
- testimonials: flat, hairline-separated, single-weight `400` editorial layout
- pricing: 3 `0px` tiers, hairline borders, single-weight `400` type
- faq: flat, hairline-separated Q&A in single-weight `400` type
- cta: flat, hairline-separated statement and CTA in single-weight `400` type
- footer: optional uppercase link row above (`400` `18px` comma-separated, `29-37px` margin-bottom between rows) + closing full-width `#d7ff66` Terminal Lime band (`24-32px` tall, no text)
- extra: editorial image grid: asymmetric, mixed scales, white gutters `<=32px`, no captions

## DO / DONT
- do: enforce single font family and weight `400`; uppercase nav/footer with positive tracking; reserve `#d7ff66` for footer band (and max one terminal surface); separate sections with `1px` black hairlines; keep `0px` radius everywhere and full-bleed photography
- dont: add a second weight, bold, italic, serif, or display face; use `#ff1313` for body, CTAs, or headings; add shadows, gradients, glass, or rounded corners; spread lime across page; use sticky header, sidebar, or unnecessary modal; use mixed-case nav items
