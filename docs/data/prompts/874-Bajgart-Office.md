# THEME: Bajgart Office
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: editorial gallery-wall aesthetic; vast white canvas where whisper-weight serif statements and raw portfolio crops carry more visual mass than chrome; achromatic UI except one restrained green availability signal
- brand: fictional brand name, product, and English copy; never use "Bajgart", "Bajgart Office", or any real trademark

## TOKENS
- light: `--color-gallery-white: #ffffff` (`--bg-primary`; gallery canvas stays `#ffffff`, use `#fefefe` for any near-white surface); `--color-ink: #000000` (`--primary`, `--text-primary`); `--color-paper-gray: #f6f6f6` (`--secondary`, `--bg-secondary`); `--color-quiet-gray: #878787` (`--text-secondary`); `--color-availability-green: #189e48` (`--text-success`, `--border-success`); `--text-error: #c0392b`; `--border-error: #c0392b`; `--border-default: #e5e5e5`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` class (`localStorage` persisted); `--bg-primary: #0a0a0a`; `--bg-secondary: #1a1a1a`; `--text-primary: #f5f5f5`; `--text-secondary: #a0a0a0`; `--primary: #ffffff` (buttons invert to white fill with dark text); `--color-availability-green: #189e48` (unchanged)
- shape: spacing `--spacing-8: 8px`, `--spacing-16: 16px`, `--spacing-24: 24px`, `--spacing-32: 32px`, `--spacing-40: 40px`, `--spacing-56: 56px`, `--spacing-64: 64px`, `--spacing-gap: 8px` (section gap 64px, card pad 16px, element gap 8px); radius `--radius-sm: 12px`, `--radius-md: 20px`, `--radius-lg: 50px`, `--radius-pill: 9999px`, `--radius-image: 80px`, `--radius-button-large: 60px`, `--radius-card: 0px`; `--shadow-sm/md: none`; `--z-dropdown: 100`, `--z-modal: 1000`, `--z-toast: 2000`
- motion: `--transition-fast: 150ms ease`; `--transition-normal: 250ms ease`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: `--font-display`, `--font-display-italic`: `'Cormorant Garamond', serif` (300, 300 Italic; Rhymes Text sub); `--font-base`: `'DM Sans', sans-serif` (400, 500, 700; Saans sub); `--font-micro`: `'Inter', sans-serif` (400; Satoshi sub)
- scale: `--text-micro-metadata`: Inter 400 12px/1.2 0px; `--text-label`: DM Sans 400 14px/1.21 0px; `--text-label-medium`: DM Sans 500 14px/1.29 0px; `--text-body`: DM Sans 400 16px/1.5 (24px) 0px; `--text-body-strong`: DM Sans 700 16px/1.5 0px; `--text-display`: Cormorant 300 56px/1.05 (59px) -3.36px; `--text-display-italic`: Cormorant Italic 300 56px/1.05 -3.36px; `--text-hero-sans-emphasis`: DM Sans 400 70px/1.03 -1.4px; `--text-hero-display`: Cormorant 300 72px/1.0 (72px) -4.32px; `--text-hero-display-italic`: Cormorant Italic 300 72px/1.0 (72px) -5.04px
- icons: Google Material Symbols only; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Compact Black Pill (`#000000` fill, `#ffffff` text, 50px radius, 8px 16px pad); Standard Black Pill (`#000000` fill, `#ffffff` text, 60px radius, 12px 16px pad); Soft Navigation Pill (`#f6f6f6` bg, `#000000` 14px Sans, 50px radius, 8px 16px pad, 8px gap)
- card: unboxed on white, 0px radius, no shadows, 16px pad; Case Study Crop: raw edge-to-edge screenshots, 0px radius, no shadow, unequal widths extending beyond central text alignment
- other: Availability Indicator (small circular `#189e48` dot + 14px Sans Regular copy on white); Industry Filter Tag (`#f6f6f6` pill, `#000000` 12px Sans, 50px radius, 8px 16px pad, tiny colored dot before label, 8px gap); Editorial Manifesto Block (centered 56px/59px Cormorant Light -3.36px track + one Light Italic phrase + 16px/24px Sans copy)

## SECTIONS
- header: Persistent Split Header on white with no visible divider; left: Soft Navigation Pills (8px gap); center: two-line serif wordmark lockup; right: Availability Green dot + capacity text, then Compact Black Pill Button
- hero: left-aligned on Gallery White; 72px/72px Cormorant Light 300 headline (-4.32px track) with one spliced Light Italic 300 phrase (72px/72px, -5.04px track), 16px/24px Ink Sans copy, Industry Filter Tags, Standard Black Pill Button; below: edge-to-edge horizontal case-study collage of unequal-width 0px-radius crops
- features: 3 unboxed cards on white, 0px radius, no shadows, flex hover lift
- how_it_works: 3 clean numbered steps with Sans copy
- testimonials: Founder Testimonial Column: 3 unboxed columns on white; 16px/24px Sans quote, circular cropped avatar (80px or 12px crop), `#000000` name, `#878787` role/company
- pricing: 3 achromatic tiers, unboxed or minimal pill-based, black CTA pills
- faq: FAQ Split Section: left column compact text + Standard Black Pill Button (60px radius); right column plain `#000000` 16px Sans questions separated by generous white space with minimal circular plus affordance on white; no bordered cards
- cta: centered Editorial Manifesto Block with Standard Black Pill Button
- footer: secondary links, muted `#878787` text, no boxes
- extra: Client Proof Row: centered 14px Sans supporting sentence above widely spaced muted `#878787`/grayscale client wordmarks

## DO / DONT
- do: keep UI strictly achromatic except `#189e48` availability dot/capacity text; keep testimonial/FAQ/proof modules unboxed on white; ask before inserting HTML if a style requires new markup
- dont: use gradients, colored page backgrounds, tinted panels, or rounded white cards; add drop shadows to portfolio crops, pills, or content modules; use `#189e48` for filled buttons, generic success, section backgrounds, or decorative blocks; treat project-artwork colors as global accents; use "Bajgart", "Bajgart Office", or real trademarks
