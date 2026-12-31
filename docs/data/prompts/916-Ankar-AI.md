# THEME: Ankar AI
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: editorial-monochrome, shadow-free, whisper-weight serif headings, dark surfaces for visual hierarchy
- brand: fictional brand, product, and English copy only; never use "Ankar", "Ankar AI", or real trademarks

## TOKENS
- light: `--color-obsidian:#000000` (primary text, hairline borders, icon strokes); `--color-paper-white:#fefefe` (canvas, cards, text on dark); `--color-ink:#171717` (filled btn bg, dark cards, hero base); `--color-charcoal:#1f1f1f` (dark feature cards, elevated dark panels); `--color-graphite:#515151` (secondary text, muted labels); `--color-slate:#979797` (helper text, disabled); `--color-ash:#b9b9b9` (soft tint, placeholder bg); `--color-fog:#cfcfcf` (dividers, input borders, ghost fills); `--color-mist:#c5c5c5` (light borders on muted bg); mapped to `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` (`localStorage` persisted); hero stays dark; page canvas switches to dark with light text; maintain contrast pairing
- shape: `--radius-sm:4px`, `--radius-md:4px`, `--radius-lg:4px` (4px all rectangular UI; `100px` only for icon pill containers); `--shadow-sm`/`--shadow-md` defined as none; `--spacing-*` scale `4,5,6,8,10,12,14,16,20,24,26,32,40,48,64,200`px; `--spacing-gap`; max-width `1200px`; section gap `80px`; card pad `20px`; element gap `10px`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts; `Cormorant Garamond` 300 (display serif); `Inter` 400, 500 (body sans, `--font-base`); `JetBrains Mono` 400 (monospace 12px/14px for labels/tags/metadata; `Space Mono` 12px for eyebrow prefix)
- scale: `--text-caption:12px`, `--text-body:14px`, `--text-body-lg:16px`, `--text-subheading:18px`, `--text-heading-sm:24px`, `--text-heading:32px`, `--text-heading-lg:40px`, `--text-display:48px`, `--text-display-xl:64px`; serif 300 lh `0.98-1.06`, tracking `-0.01em` (`-0.24px` at 24px to `-0.64px` at 64px); sans 400 body / 500 nav & emphasis, lh `1.30-1.58`
- icons: Google Material Symbols/Icons only; geometric nav mark, dropdown chevron-down, eyebrow prefix, FAQ plus/minus, carousel chevrons

## COMPONENT OVERRIDES
- btn: 4px corners only; `.btn-primary` `#171717` fill, white text, sans 500 14px, `10px 16px` pad; `.btn-ghost` transparent, 1px border (white on dark); `.btn-danger`
- card: 4px radius, `20px` pad (`24px` on feature cards), no drop shadow; dark feature cards use `#1f1f1f` with subtle radial wash and no border
- other: carousel arrows `32x32px` `#171717` square, white chevron, 4px radius, centered cluster

## SECTIONS
- header: 1200px centered, `16px` vertical pad, no border/shadow, non-sticky above fold; transparent over hero (white text) turning white with dark text on scroll; left logo (sans 500 16px + Material Symbol), center links (sans 400 14px, `24px` gap, chevron-down carets), right ghost CTA "Book a demo" (1px white border, `10px 16px` pad, 4px radius)
- hero: full-bleed `100vw` `#000000` with soft radial light burst (warm white core -> muted orange -> red -> blue -> purple edges -> black corners); centered 1200px col; serif 300 64px white headline (lh `1.00`, tracking `-0.64px`); sans 400 16px `#cfcfcf` subtext; white filled CTA (`#fefefe` bg, `#171717` text, sans 500 14px, `10px 16px` pad, 4px radius)
- features: 4-col desktop grid (`4 -> 2 -> 1`, `20px` gap) on white canvas using 3 cards (+ empty/4th slot); `#1f1f1f` dark surface with radial wash, `24px` pad, 4px radius, white 24px Material Symbol top-center, sans 500 16px white title; 2-line max sans 400 14px `#515151` description below outside card; no border/shadow
- how_it_works: left-aligned header (optional mono 12px eyebrow + icon, serif 300 40px `#171717` lh `1.00` tracking `-0.40px`, sans 400 16px `#515151` max-w `640px`); 3-step flex row with mono step number, sans 500 16px title, sans 400 14px `#515151` body
- testimonials: white cards, 16:9 top image, 4px radius; sans 400 16px `#171717` quote (lh `1.58`); 32px circular avatar, sans 500 14px `#171717` name, mono 12px `#979797` role; dark `#171717` "Learn more" btn; `32x32px` carousel arrow controls below
- pricing: 3 cards in row; middle tier highlighted (`#171717` bg, white text) or `#000000` hairline border; mono 12px tier, serif 300 48px price, sans 14px list; filled CTA primary, ghost others
- faq: CSS-transitioned accordion; sans 500 16px `#171717` Q, sans 400 14px `#515151` A, Material Symbol plus/minus
- cta: dark `#171717`/`#000000` centered; serif 300 48px white headline, sans 16px `#cfcfcf` subtext, white filled btn
- footer: white bg, hairline `#000000` top border; left logo; multi-col links (Product, Company, Resources, Legal) in sans 14px `#515151`; mono 12px `#979797` copyright

## DO / DONT
- do: use `80px` whitespace gaps as section dividers (no lines); left-align body copy in max-width column; use dark surfaces for hierarchy
- dont: no chromatic accents; no bold (600+) serif weights; no display line-height > `1.10`; no drop shadows; no pill-shaped buttons (4px corners only); no system sans fallback for user copy; no centered long-form text
