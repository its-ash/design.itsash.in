# THEME: a16z speedrun Style
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 90%+ achromatic tech-accelerator editorial; cool grays, warm sand washes, white cards, and one signature left-to-right mint-to-violet gradient reserved exclusively for a single focal element per view
- brand: invent fictional brand, product, and English copy; forbid real reference brand name, logo, trademarks, or product names

## TOKENS
- light: `--color-cloud-gray:#e5e7eb` (page canvas, not pure white); `--color-paper-white:#ffffff` (cards; use `#fefefe` where near-white needed); `--color-obsidian:#000000` (text, nav, footer, obsidian buttons only, never large content section fills); `--color-sand-beige:#e2dfd8`; `--color-graphite:#5e5d5c`; `--color-speedrun-gradient:linear-gradient(90deg, #00c6c6 0%, #00b5f4 20%, #00a1ff 40%, #398cff 50%, #757aff 60%, #906dff 75%, #a162ff 100%)`; ambient violet radial bloom (`#a162ff` -> transparent); map to `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: equivalent tokens under `.dark` & `@media (prefers-color-scheme: dark)` w/ contrast pairing + `localStorage` + toggle
- shape: `--radius-sm:8px` (buttons only); `--radius-md/lg:12px` (cards/images only, no 3rd radius); `--shadow-sm/md:none` (hairline borders only); max-width `1200px` centered (hero full-bleed); section gap `40px`; 3-col desktop grid (`12px` col-gap, `40px` row-gap); card pad `12px` (`24px` features); element gap `12px`
- motion: `--spacing-gap`, `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter'` (substitute for messinaSans, w600/700/900; never `<600`; zero positive tracking); `--font-condensed:'Inter Tight'` (substitute for messinaSansCondensed, w600 uppercase eyebrows)
- scale: `--text-caption:12px` (condensed uppercase `+0.04em` to `+0.06em`); `--text-body:16px` (`-0.01em`); `--text-subheading:20px`; `--text-heading-sm:32px`; `--text-heading:48px`; `--text-heading-lg:64px` (`-0.05em` or tighter); `--text-display:72px`; `--text-hero:243px` (`-0.074em` tracking)
- icons: Google Material Symbols/Icons only

## COMPONENT OVERRIDES
- btn: `8px` radius; gradient primary CTA (`90deg` `--color-speedrun-gradient`, `56px` horizontal pad); secondary obsidian buttons (`#000000`)
- card: `#ffffff` surface, `12px` radius, `12px` pad (`24px` features), hairline borders, zero shadows
- other: signature gradient allowed on max 1 element per view (primary CTA or logo wordmark)

## SECTIONS
- header: obsidian/achromatic nav w/ optional single-element gradient wordmark + theme toggle
- hero: full-bleed desaturated/near-monochrome dark photography; ambient `#a162ff` -> transparent radial bloom behind hero text only (`0%` horizontal, `0-8%` vertical); left-aligned stack: condensed gradient eyebrow (`+0.06em`), white `48-72px` w900 display headline (`-0.05em`+), gradient `APPLY NOW` button (`56px` h-pad)
- features: `#e5e7eb` canvas; 3 white cards (`12px` radius, `24px` pad, top image `12px` radius, condensed category label, heading, body)
- how_it_works: 3 steps on `#e5e7eb` / `#e2dfd8` achromatic flat layout (`40px` section gap)
- testimonials: flat hairline-bordered white cards (`12px` radius)
- pricing: 3-tier white cards (`12px` radius, hairline borders, single gradient CTA on primary tier)
- faq: flat hairline-bordered accordion rows
- cta: final conversion block w/ single `90deg` gradient CTA
- footer: `#000000` / achromatic footer w/ secondary links

## DO / DONT
- do: stay 90%+ achromatic; use `90deg` left-to-right gradient on max 1 element per view; `12px` radius for cards/images and `8px` for buttons only; desaturate dark hero photography; place `#a162ff` bloom behind hero text (`0%` x, `0-8%` y) only; use w600-900 Inter w/ `-0.05em`+ tracking at `64px+`
- dont: no drop-shadows; no `#000000` large filled areas in content sections (text, nav, footer, obsidian buttons only); never use gradient as background/panel/section wash; no Inter `<600` weight or positive tracking on `--font-base`; no 3rd border-radius; no mixing color temperatures
