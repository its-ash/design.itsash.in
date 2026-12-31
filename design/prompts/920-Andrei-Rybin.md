# THEME: Andrei Rybin
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: monochrome atelier notebook aesthetic; near-pure black on white, single weight Inter 400, structural project tile grid, whitespace-driven rhythm
- brand: fictional brand, product, and copy only; never reference real brand, logo, or trademarks

## TOKENS
- light: `--color-paper:#ffffff` (canvas, cards; `#fefefe` where near-white needed); `--color-ink:#000000` (primary text, links, icons, structural borders); `--color-graphite:#858585` (secondary text, muted metadata, soft borders); `--color-stone:#8e8e90` (cool hairline dividers); standard `--bg-*`, `--text-*`, `--border-*` mapped strictly monochrome (neutral success/error, zero chromatic color)
- dark: `@media (prefers-color-scheme: dark)` + `.dark` (`localStorage` persisted); invert Paper/Ink roles (near-black bg, near-white text), adjust Graphite/Stone for contrast, zero chromatic color
- shape: `--radius-sm:8px` (cards); `--radius-md:16px` (icons); `--radius-lg:40px` (`9999px` for pills & circular btns); `--shadow-sm:none`; `--shadow-md:none`; spacing `4,6,8,10,16,28,40,120`px; `--spacing-gap:10px`; max-width `1440px`; section gap `120px`; card pad `16px`; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`
- motion: `--transition-fast:0.15s ease`; `--transition-normal:0.25s ease`; `--ease-standard:ease`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts; `--font-base`: `Inter` weight 400 only (fallback `system-ui, -apple-system, 'Segoe UI', sans-serif`); no bold, no light, no italic
- scale: Caption `12px` lh `1.2`, tracking `-0.0170em`; Subheading/Intro `24px` lh `1.23`, tracking `-0.4px` (intro welcome paragraph only)
- icons: Google Material Symbols/Icons only (`16px` right-arrow inside `32px` circular btn)

## COMPONENT OVERRIDES
- btn: Pill CTA (`9999px` radius, 1px Ink border, white fill); Arrow Nav Button (`32px` circle, white fill, 1px Ink border, centered `16px` right-arrow icon, no shadow/fill state)
- card: Project Tile Card (white paper, `8px` radius, no border/shadow, `16px` pad; top-left Pill Label `40px`/`9999px` radius, 1px Ink border, `6px 8px` pad, Inter 12px Ink; top-right `32px` circular arrow btn; centered Inter 12px Graphite caption `8px` below card, `'X -> Y'` or noun phrase)
- other: 5-col full-width Project Grid (`16px` gutters, `~3:5` portrait slots, no borders/shadows between tiles)

## SECTIONS
- header: full-bleed white text strip (`16px` pad), 4 whitespace-separated text columns (name+role, showreel link, social links, index+about) in Inter 12px Ink tracking `-0.0170em`; no dividers, no hamburgers/sidebars/mega-menus
- hero: full-bleed white 2-col Intro Block (`40px` row gap); left Inter 12px Ink contact email; right Inter 24px Graphite welcome paragraph (lh `1.23`, tracking `-0.4px`, largest type on page)
- features: 3-card responsive row (`8px` radius, `16px` pad, pill label `40px` radius + 1px Ink border, `32px` circular arrow btn, centered Inter 12px Graphite caption below)
- how_it_works: 3 steps in Inter 12px Ink, `10px` element gap, `120px` section gap
- testimonials: quote blocks in Inter 12px Graphite body, Ink attribution, max `1px` rules
- pricing: 3-col responsive grid; pill-label tier names, prices in Inter 12px Ink (reserve `24px` solely for intro paragraph)
- faq: list/accordion in Inter 12px Ink questions & Graphite answers, `1px` Stone borders
- cta: centered text + pill btn (`9999px` radius, 1px Ink border, white fill)
- footer: single whitespace-separated text strip of secondary links in Inter 12px Ink tracking `-0.0170em`, no dividers

## DO / DONT
- do: strict achromatic Ink/Paper/Graphite/Stone; single Inter 400 weight; `120px` section whitespace bands; structural grid truth; `8px` card / `16px` icon / `40px-9999px` pill radii
- dont: no chromatic accent or semantic state color; no bold/light/italic; no shadows, gradients, or fills on tiles/buttons; no centered body text (only tile captions centered beneath cards); no radius `<8px` on cards or `>16px` on icons; no hamburgers/sidebars/mega-menus; no asymmetric or overlapping tiles; no dividers between header/footer columns
