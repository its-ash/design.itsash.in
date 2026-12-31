# THEME: Bejamas-Inspired Editorial
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: pale Paper Gray editorial canvas interrupted by immersive Carbon Ink panels with blurred acid-green light streaks and a single Voltage Lime conversion color; minimal, high-contrast
- brand: invent fictional brand name, product, and English copy; never use "Bejamas", its logo, trademarks, or product names; sparse dominant dark abstract macro photography of blurred lime-green ribbons/glassy highlights in dark panels; contained product-focused photography or bold brand graphics in work cards; monochrome icons/marks

## TOKENS
- light: `--color-paper-gray: #f3f3f4` (default page canvas); `--color-carbon-ink: #131314` (primary text, dark panel base, lime button text); `--color-cloud-white: #ffffff` (dark-panel text, metric chips); `--color-divider-ash: #e0dfdf` (1px structural rules, card visual fields); `--color-muted-graphite: #66646d`; `--color-disabled-steel: #838384`; `--color-voltage-lime: #befc65` (sole conversion accent); `#fefefe` where near-white needed (no pure white default canvas); translucent dark `rgba(19,19,20,0.5)` with `rgba(255,255,255,0.25)` border; elevate via color fields, 1px rules, and radius changes rather than shadows
- dark: `@media (prefers-color-scheme: dark)` and `.dark` invert light/dark surfaces while preserving contrast pairings across `#f3f3f4`, `#131314`, `#ffffff`, and `#befc65`
- shape: base 4px; spacing scale 4/8/16/20/24/32/40/48/64/80/96/128px; `--spacing-gap` / section gap 32px; card padding 20px; element gap 20px; `--radius-sm/md/lg` with hero/dark panels 32px, cards/links/images 17.6px, buttons 9999px, compact header buttons 8px; `--shadow-md: 0px 10px 15px -3px rgba(0,0,0,0.1), 0px 4px 6px -4px rgba(0,0,0,0.1)` only on rare floating controls; `--z-dropdown/modal/toast`
- motion: `--transition-fast/normal`; `--ease-standard`; card hover `translateY(-2px)`; active `scale(0.97)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts only; `--font-base`: Inter (Neue Montreal substitute), weights 400/500/600
- scale: `--text-skip-link` 14px/600; `--text-metadata` 14px/400 (footer indexing 14px/20px, metric chip 14px/20px/600); `--text-body` 16px/500 (metadata/support 16px/24px); `--text-navigation` 18px/400 (18px/28px); `--text-button` 20px/500 (20px/28px, compact header 18px/28px, card title 20px/32px); `--text-footer-nav` 20px/500 (20px/32px); `--text-lead` 24px/500; `--text-section-heading` 30px/500; `--text-testimonial` 30px/500 (30px/45px); `--text-problem-heading` 32px/500 (32px/37.76px, -0.64px tracking); `--text-editorial-display` 56px/500 (56px/66.08px, -1.40px tracking); `--text-hero-display` 72px/400 (72px/86.4px, -2.52px tracking)
- icons: Google Material Symbols only; monochrome

## COMPONENT OVERRIDES
- btn: Lime Pill Conversion (`#befc65` fill, `#131314` text, 20px/28px weight 500, 9999px radius, 0px 24px padding); Compact Header Lime (`#befc65` fill, `#131314` text, 18px/28px, 8px 16px padding, 8px radius); Dark Outline Pill (transparent fill, `#ffffff` text, 1px solid `#f3f3f4` border, 9999px radius, 10px 20px padding, 18px/28px weight 400); Translucent Dark Pill (`rgba(19,19,20,0.5)` fill, `#ffffff` text, 1px solid `rgba(255,255,255,0.25)` border, 9999px radius, 0px 24px padding)
- card: Featured Project Card (17.6px radius, zero shadow, Divider Ash `#e0dfdf` or 17.6px rounded photography, title 20px/32px weight 500, metadata 16px/24px weight 500 in `#131314`); Dark Testimonial Card (`#131314` fill, 17.6px radius, zero shadow, 128px 90px padding, near-white 30px/45px weight 500 quote)
- other: Project Metric Chip (`#ffffff` fill, `#131314` text, 9999px radius, 8px 16px padding, 14px/20px weight 600, stack with 6px gap); Editorial Problem Split (asymmetric 2 columns separated by 1px `#e0dfdf` rule, `#131314` headings at 32px/37.76px -0.64px and 56px/66.08px -1.40px weight 500)

## SECTIONS
- header: unboxed overlay bar over dark hero and pale sections; no card fill/shadow; compact wordmark left, sparse horizontal 18px/28px weight 400 nav (`#ffffff` over dark imagery, `#131314` over `#f3f3f4`), compact 8px-radius lime button, theme toggle
- hero: contained `#131314` immersive panel (32px radius) with blurred acid-green macro photography; left-aligned `#ffffff` 72px/86.4px weight 400 (-2.52px) display; muted 16px/24px weight 500 supporting labels at reduced white opacity; Lime Pill CTA; trust mark row (16px/24px translucent `#ffffff` lead-in + monochrome `#ffffff` customer marks, 20px gaps, no cards)
- features: 3 cards on `#f3f3f4` Paper Gray; asymmetric featured-project grid (larger left tile + narrower right tile) with 17.6px rounded media, metric chips, 1px `#e0dfdf` rules, and Editorial Problem Split
- how_it_works: 3 steps on `#f3f3f4` separated by 1px Divider Ash rules
- testimonials: Dark Testimonial Card (`#131314`, 17.6px radius, 128px 90px padding, near-white 30px/45px weight 500 quote)
- pricing: 3 tiers on `#f3f3f4` with Lime Pill CTAs and Divider Ash rules
- faq: accordion with 1px `#e0dfdf` dividers
- cta: dark rounded `#131314` panel (32px radius) with right-aligned explanatory block + paired Dark Outline and Translucent Dark / Lime pill buttons
- footer: `#f3f3f4` Paper Gray with 1px `#e0dfdf` rules (no raised panels); grouped link columns (`#131314` 20px/32px weight 500 group labels, 14px/20px weight 400 indexing text)

## DO / DONT
- do: keep `#f3f3f4` Paper Gray as uninterrupted editorial ground; reserve `#befc65` Voltage Lime for filled conversion buttons and selected controls; set hero display 72px/86.4px weight 400 -2.52px and editorial statements 56px/66.08px weight 500 -1.40px; round project cards/media 17.6px and hero/dark panels 32px; use 1px `#e0dfdf` rules; keep filled conversion pills 9999px with 24px horizontal padding
- dont: use `#befc65` as page background, card fill, or gradient; replace dark hero with flat lime/white; add heavy card shadows; set major headlines at weight 600/700; use square project imagery; add saturated blue/red/purple/orange accents; wrap every section in white cards
