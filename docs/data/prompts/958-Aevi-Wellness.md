# THEME: Aevi Wellness
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Nordic apothecary aesthetic; 95%+ achromatic palette, whisper-weight light typography, 1px hairline borders, dominant full-bleed overlapping product photography, single muted slate-blue accent
- brand: invent fictional wellness brand, products, realistic English copy (no lorem-ipsum-only); never use "Aevi Wellness" or any real brand name, logo, or trademarks

## TOKENS
- light: `--color-powder-blue:#d5e0ea`; `--color-slate-bloom:#a3bfdb`; `--color-warm-ink:#231f20`; `--color-true-black:#000000`; `--color-paper-white:#ffffff`; `--color-mist-gray:#5f6368`; `--bg-primary:#ffffff`; `--bg-secondary:#d5e0ea`; `--text-primary:#231f20`; `--text-secondary:#5f6368`; `--text-success:#231f20`; `--text-error:#231f20`; `--border-default:#231f20`; `--border-soft:#d5e0ea`; `--border-error:#231f20`; `--border-success:#231f20`; `--accent:#a3bfdb`
- dark: `@media (prefers-color-scheme: dark)` and `.dark`: `--bg-primary:#1a1a1a`; `--bg-secondary:#2a2a2a`; `--text-primary:#f5f5f5`; `--border-default:#f5f5f5`; `--border-soft:#3a3a3a`; keep `--accent:#a3bfdb`
- shape: `--radius-sm:2px` (everything except primary pill); `--radius-pill:60px` (primary pill CTA only); `--shadow-sm:none`; `--shadow-md:none` (no shadows/glows/blur); base 4px grid: `--spacing-4:4px`, `--spacing-8:8px`, `--spacing-12:12px`, `--spacing-16:16px`, `--spacing-24:24px`, `--spacing-28:28px`, `--spacing-32:32px`, `--spacing-48:48px`, `--spacing-64:64px`, `--spacing-80:80px`; `--spacing-gap:8px`; max-width ~`1200px` centered (hero/bands full-bleed); section gap `48px`
- motion: `--transition-fast:150ms`; `--transition-normal:250ms`; `--ease-standard:ease`; `--z-dropdown:10`; `--z-modal:20`; `--z-toast:30`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter',sans-serif` (Google Fonts weights 300, 500)
- scale: `--text-caption:10px` (lh 1.29); `--text-body:14px` (lh 1.31); `--text-body-lg:16px` (lh 1.33); `--text-heading-sm:24px` (lh 1.11); `--text-heading:28px` (lh 1.1); `--text-heading-lg:36px` (lh 1.09); `--text-heading-xl:42px` (lh 1.08); `--text-display:54px` (lh 1.08); all headlines weight 300, lh 1.08-1.11
- icons: Google Material Symbols via Google Fonts `<link>`

## COMPONENT OVERRIDES
- btn: Primary Pill `#a3bfdb` bg, white text, Inter 14px 500, `60px` radius, `12px 16px` padding, no shadow; Ghost/Outlined transparent bg, 1px `#d5e0ea` border, `#231f20` text, `2px` radius, `8-12px 16px` padding
- card: `#ffffff` bg, 1px `#231f20` hairline border, `2px` radius, `16px` padding, no shadow; product photography overlaps cards
- other: form input has 1px `#231f20` bottom border only (no top/sides), transparent bg, 14px weight 300 placeholder, focus darkens border to `#000000`; image labels float bottom-left in white type

## SECTIONS
- header: minimal hairline nav over alternating white and `#d5e0ea` canvas
- hero: full-bleed product photography bg, 54px weight 300 headline, `#a3bfdb` primary pill CTA, decorative display-size fictional brand wordmark overlay
- features: 3 editorial cards (white bg, 1px `#231f20` border, `2px` radius) with icon + title + description; editorial layout text-left / image-right; product grids centered-stacked
- how_it_works: 3 steps (number, title, description) connected by 1px `#231f20` hairline dividers
- testimonials: `#d5e0ea` background band, 5-star row in `#231f20`, centered 14px weight 300 quote, 10-12px small-caps attribution
- pricing: 3 tiers in hairline-bordered cards, `#a3bfdb` pill CTA on recommended tier
- faq: CSS-transition accordion with 1px hairline dividers
- cta: `#d5e0ea` band with weight-300 display headline and primary pill button
- footer: minimal secondary links with 1px hairline top border

## DO / DONT
- do: keep palette 95%+ achromatic (chromatic use functional only); separate sections with `#d5e0ea` bands and 1px `#231f20` hairlines; use full-bleed unpadded product photos with bottom-left white floating labels; snap spacing to multiples of 4px
- dont: `#a3bfdb` exclusively for primary action button (never decorative fill, text, or large bg); no second accent color; no shadows, glows, or blur; no radius >`2px` except `60px` primary pill; no headings weight 400+; no vibrant colors on icons/links/hover; no padded product photography; no colored/filled card backgrounds
