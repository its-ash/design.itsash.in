# THEME: Decopunk
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: polished Art Deco chrome and glamour; brighter, luxurious offshoot of dieselpunk; streamlined machine-age retrofuturism (raygun deco, gold, cream, chrome, geometric, shadow); refs: BioShock's Rapture, The Great Gatsby (2013); era: 2010s-present
- brand: Fantasy & Sci-Fi fictional product (luxury retrofuturist broadcast/experience platform); English copy with Decopunk flavor (chrome cities, raygun broadcasts, future as promised in 1928)

## TOKENS
- light: derived cream/champagne theme: `--bg-primary: #f4ead2`; `--bg-secondary: #efe3c8`; `--bg-tertiary: #e9dcb8`; `--text-primary: #1c1811`; `--text-secondary: #6b5a35`; `--primary: #8a6a24` (darkened gold); `--secondary: #1f7a70` (darkened teal); `--text-error`/`--border-error`: `#b3273e`; near-white `#fefefe` (never `#ffffff`)
- dark: flagship palette: `--bg-primary: #12100a`; `--bg-secondary: #1c1811`; `--bg-tertiary: #262019`; `--text-primary: #f6ecd6`; `--text-secondary: #cbb98f`; `--primary: #e3b23c` (gold); `--secondary: #6fd3c7` (raygun teal); `--chrome: #e9e4d8`; `--border-default: #caa24b`; `--text-success`/`--border-success`: teal family derived from `#6fd3c7`; `--text-error`/`--border-error`: `#e5566d`; signature: `--gold-gradient: linear-gradient(135deg, #f6d787, #caa24b 45%, #8a6a24 100%)`; `--chevron-bg: repeating-linear-gradient(115deg, rgba(202,162,75,0.08) 0 6px, transparent 6px 26px)`; contrast: gold-gradient fills always use `#1c1811` text; `localStorage` key `decopunk-theme`
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px`; `--radius-pill: 999px`; `--shadow-sm`, `--shadow-md`, `--shadow-lg`: deep warm-black (e.g. `0 4px 16px rgba(0,0,0,0.5)`); `--space-*` 4-96px + `--spacing-gap`; metallic gold `border-image` ignores `border-radius` (keep sharp Deco corners or use `background` gradient-frame when rounded)
- motion: `--transition-fast: 0.15s`; `--transition-normal: 0.25s`; `--ease-standard: cubic-bezier(0.2, 0, 0, 1)`; `prefers-reduced-motion` disables transforms, sunburst drift, and shimmer

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Poiret One` (`--font-display`: headlines, numerals, wordmark) and `Josefin Sans` (`--font-base`: body/UI); trailing fallbacks `'Century Gothic'`, `'Futura'`, `'Broadway'` allowed only after loaded Google Fonts
- scale: `--text-*` 0.75rem-4rem; uppercase letter-spaced buttons
- icons: Google Material Symbols (Rounded); `dark_mode`/`light_mode` toggle; `progress_activity` loading spinner; rotating chevron in FAQ

## COMPONENT OVERRIDES
- btn: `.btn` on `--bg-tertiary` with metallic gold `border-image` + `--chevron-bg` tint, uppercase letter-spaced; `.btn--primary` on `--gold-gradient` with `#1c1811` ink; `.btn--secondary` chrome-outline; hover gold ring shadow + `translateY(-1px)`; `:focus-visible` ring in `--secondary` (teal); active `scale(0.97)`; `.is-loading` rotates `progress_activity`
- card: `.card` on `--bg-secondary` + `--chevron-bg`, metallic gold `border-image`, `--shadow-md`; hover `translateY(-2px)` + `--shadow-lg`; `focus-within` border/glow highlight
- other: `.nav`, `.input` (gold `color-mix` focus ring), `.badge` (`--gold-gradient` + `#1c1811` text); CSS `@layer` order `tokens -> base -> layout -> components -> utilities`; strict BEM (`.card--featured`, `.card__title`)

## SECTIONS
- header: sticky `.nav` with surface bg, gold `border-image` bottom edge, `--chevron-bg` tint, Poiret One wordmark, section anchors, theme toggle, primary CTA
- hero: CSS-only sunburst backdrop (`repeating-conic-gradient` rays) over `--chevron-bg`; `.badge` eyebrow; Poiret One headline + Decopunk tagline; subcopy; primary gold CTA + secondary chrome CTA; optional stat strip
- features: 3 `.card`s, each with gold-gradient medallion containing a Material Symbol icon, title, copy
- how_it_works: `<ol>` of 3 steps with oversized Poiret One numerals, Material Symbol icons, CSS connecting rule lines
- testimonials: 3 `<figure>/<blockquote>/<figcaption>` quotes; CSS-only monogram medallion avatars (initials on gold-gradient circle); themed roles; optional Material Symbol star rating
- pricing: 3 tiers; middle `.card--featured` with `.badge`, gold gradient frame, elevated scale/shadow; check icons; CTA runs simulated loading -> toast flow
- faq: 5-6 themed Q&As accordion (`grid-template-rows: 0fr -> 1fr`, rotating Material Symbol chevron)
- cta: bold Poiret One statement + newsletter email `.input` form (loading -> inline validation -> success state + toast)
- footer: surface bg with gold `border-image` top edge; link groups (Product/Company/Resources), Material Symbol social links, copyright

## DO / DONT
- do: build all Deco motifs (sunbursts, chevrons, stepped ziggurats, fan motifs) via pure CSS gradients and pseudo-elements; embrace sharp Deco corners on `border-image` components
- dont: use `#ffffff`, inline SVG, local icon files, external avatar images, or lorem ipsum
