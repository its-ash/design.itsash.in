# THEME: Repeat
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Flat editorial highlighter-on-paper system; `#ffffff` paper and `#ede7e2` notebook cream paired with `#171717` ink, full-bleed `#f5ff7d` highlight lime sections, solid surface swaps, large `20-25px` rounded corners, and zero gradients
- brand: Fictional brand name, product, and English copy only; never use "Repeat", its logo, trademarks, or product names

## TOKENS
- light: `--color-ink:#171717`; `--color-paper:#ffffff` (`#fefefe` where near-white needed); `--color-notebook-cream:#ede7e2`; `--color-olive-ink:#37352f`; `--color-highlight-lime:#f5ff7d` (full-bleed section bg only); `--color-lavender-wash:#e2d8ff`; `--color-periwinkle-wash:#c3d5fc`; `--bg-primary:var(--color-paper)`; `--bg-secondary:var(--color-notebook-cream)`; `--text-primary:var(--color-ink)`; `--text-secondary:var(--color-olive-ink)`; `--border-default:var(--color-ink)`; plus `--text-success`, `--text-error`, `--border-error`, `--border-success`
- dark: `@media (prefers-color-scheme: dark)` & `.dark` (`localStorage` + toggle); light-on-dark contrast pairing
- shape: `--radius-sm:3px`; `--radius-md:8px`; `--radius-lg:20px` (images/screenshots); `--radius-xl:25px` (cards); `--radius-pill:100px` (CTA pill); `--shadow-sm:rgba(0,0,0,0.01) 0px 4px 8px -2px` (flat system, max shadow); `--spacing-4:4px`, `--spacing-8:8px`, `--spacing-12:12px`, `--spacing-16:16px`, `--spacing-24:24px`, `--spacing-40:40px`, `--spacing-48:48px`, `--spacing-96:96px`; `--spacing-gap:4px`
- motion: `--transition-fast`; `--transition-normal`; `--ease-standard`; `--z-dropdown`; `--z-modal`; `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts Poppins (`400, 500, 600` -> `--font-poppins`) for headings/display; Montserrat (`400, 500, 600` -> `--font-montserrat`) for body, nav, quotes, CTAs
- scale: `--text-caption:13px` (lh `1.5`); `--text-body-sm:15px` (lh `1.6`); `--text-body:17px` (lh `1.5`); `--text-subheading:20px` (lh `1.3`); `--text-heading-sm:24px` (lh `1.2`); `--text-heading:29px` (lh `1.2`); `--text-heading-lg:34px` (lh `1.2`); `--text-display:37px` (lh `1.2`); heading line-height <= `1.30`
- icons: Google Material Symbols/Icons only

## COMPONENT OVERRIDES
- btn: Primary CTA: `100px` pill, `#171717` Ink bg, `#ffffff` Paper text, `15px` Montserrat `600`, ~`12px 20px` pad; sits on white or `#ede7e2` cream only (never directly on `#f5ff7d`); Secondary Text Link: underlined `15px` Montserrat `400` `#171717`, no bg/border, paired below primary CTA card; all actions Ink-filled or Paper-outlined only
- card: Min `20-25px` radius; flat (`rgba(0,0,0,0.01)` max shadow); Brand Product Card (`25px` radius, full-bleed photo on solid teal/pink/cream bg, `20px` image radius via `overflow:hidden`, no border/shadow); Testimonial Stat Card (`25px` radius, `#ffffff`, `1px` `#171717` border, `15px` pad); Logo Grid Tile (`#37352f` Olive Ink square, `25-50px` radius, `1:1` aspect, centered `#ffffff` wordmark ~`17px` Montserrat `600`, 4-up row, no border/shadow)
- other: Section Heading: `29-37px` Poppins `600` uppercase `#171717`, lh `1.20`, left-aligned, optional `#171717` underline divider; Feature Row: 2-col on `#ede7e2` cream (`40px` vertical pad, text + bullet list in `17px` Montserrat left, `20px`-radius screenshot right, headline Poppins `600` uppercase or `24px` sentence-case)

## SECTIONS
- header: Horizontal bar above hero on white/transparent bg; wordmark left, product/blog links center (`15px` Montserrat `500`), `#171717` `100px`-radius pill CTA right (`15px` Montserrat `600`)
- hero: Full-bleed `#f5ff7d` Highlight Lime bg; `37px` Poppins `600` uppercase `#171717` headline (lh `1.20`), `17px` Montserrat `400` `#171717` subhead; centered Hero White CTA Card (`#ffffff`, `25px` radius, `1px` `#171717` border, ~`40px` vertical pad, arrow glyph + CTA) with underlined secondary text link below
- features: 3-up Brand Product Card grid (`25px` radius, solid teal/pink/cream bg, `20px` clipped photo) + 2-col Feature Rows on `#ede7e2` Notebook Cream
- how_it_works: 3 steps with Poppins `600` uppercase headings and `17px` Montserrat copy
- testimonials: Testimonial Stat Cards (`25px` radius white, `1px` `#171717` border, `15px` pad: rounded product image top, `17-20px` Poppins `600` stat, Montserrat `400` quote, attribution) + 4-up Olive Ink Logo Grid Tiles
- pricing: 3 tiers on flat `#ffffff`/`#ede7e2` surfaces with `25px` card radius and Ink-filled/Paper-outlined CTAs
- faq: Accordion Q&A with `#171717` dividers
- cta: Final CTA wrapped in white `25px`-radius card (never bare button on lime)
- footer: `#ffffff` or `#ede7e2` bg; multi-col link grid (`15px` Montserrat `400` `#171717`), secondary links, logo, copyright

## DO / DONT
- do: Restrict `#f5ff7d` to full-bleed section bg; wrap hero CTA in white `25px`-radius card; keep `20-25px` min radius on cards/images; keep heading line-height <= `1.30`; swap solid surfaces (`#ffffff`, `#ede7e2`, `#e2d8ff`, `#c3d5fc`, `#f5ff7d`)
- dont: Never use `#f5ff7d` for text, borders, button fills, or icons; never place primary CTA directly on lime; no colored buttons (blue/green/red); no shadows heavier than `rgba(0,0,0,0.01)`; no third typeface beyond Poppins + Montserrat; no sharp corners on cards/images; no gradients
