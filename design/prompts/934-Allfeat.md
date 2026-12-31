# THEME: Allfeat
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Dark futuristic music-infrastructure aesthetic; resting charcoal stage with 1px inset borders, warm cream type, radial teal stage washes, hard-edged 3D isometric graphics
- brand: fictional music-infrastructure brand, product, copy, testimonials; never use "Allfeat", its logo, trademarks, or product names

## TOKENS
- light: none (no light backgrounds exist in this theme)
- dark: default and only resting state (still wire theme toggle infrastructure); `--color-charcoal-stage:#151515` (`--bg-primary`/`--bg-secondary`, card fill matches canvas); `--color-warm-cream:#fffbeb` (`--text-primary`, never `#ffffff`); `--color-card-edge:#383835` (`--border-default`, inset 1px border); `--color-mute-cream:#b8b8b8` (`--text-secondary`); `--color-ash-gray:#a6a6a6`; `--color-bronze-veil:#504f4a`; `--color-signal-teal:#00b18c` (`--primary`/`--text-success`/`--border-success`, sole chromatic CTA fill); `--color-ember-coral:#ff4a5f` (`--secondary`/`--text-error`/`--border-error`, eyebrows, gradients, headline emphasis only)
- shape: `--radius-sm:12px`; `--radius-md:12px` (cards, images); `--radius-lg:900px` (buttons, badges, nav capsules); `--shadow-subtle:rgb(56,56,53) 0px 0px 0px 1px inset`; `--shadow-subtle-2:rgba(255,251,235,0.25) 0px 0px 0px 2px inset`; no drop shadows; max-width 1200px centered on full-bleed `#151515`; section gap 80px; card padding 24px; `--spacing-gap:16px`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard` respecting `prefers-reduced-motion`; card hover `translateY(-2px)`

## TYPOGRAPHY & ICONS
- fonts: Google Font TASA Orbiter (weights 400, 500, 600) bound to `--font-base` (Inter/Manrope fallback); single-typeface rule
- scale: `--text-caption:13px` (lh 1.1, ls 0.2px/+0.02em); `--text-body:16px` (lh 1.2); `--text-body-lg:18px` (lh 1.2); `--text-subheading:20px` (lh 1.2); `--text-heading-sm:24px` (lh 1.1); `--text-heading-lg:40px` (lh 1); `--text-display:56px` (lh 0.95, ls -1.12px/-0.02em); body floor 13px; display floor weight 600 (400-500 only for muted secondary clauses)
- icons: Google Material Symbols/Icons (monoline geometric marks in `#b8b8b8`); no inline SVGs

## COMPONENT OVERRIDES
- btn: 900px pill radius; primary `#00b18c` fill, `#fffbeb` 14px 500 text, 16px horizontal padding, 2px inset `rgba(255,251,235,0.25)` ring; ghost pill for secondary; `.btn-danger` uses `#ff4a5f` outline (never filled)
- card: 12px radius, `#151515` fill, 1px inset `#383835` border, 24px padding, no drop shadow; featured card uses Coral Edge Trace (`linear-gradient(90deg, #151515 0%, #ff4a5f 50%, #151515 100%)` 1px border)
- other: gradients: Teal Stage Wash (radial centered `#00b18c` 20-35% opacity to transparent over ~70%vh behind heroes/major openings, never on containers/text); Coral Edge Trace (1px highlight border, low frequency); Diagonal Ember (`linear-gradient(185deg, #fffbeb 0px, #ff4a5f 40%, #151515 77%)` sparingly in lower 30% of page); 3D isometric graphics in teal/coral/cream/charcoal with hard edges (no gradients on objects); BEM naming

## SECTIONS
- header: no full-width nav bar; fixed top-left wordmark + top-right floating nav capsule (900px radius, `#151515` fill, 1px `#383835` border, padding 9px 16px) with 14px `#fffbeb` 500 links, thin dividers, caret glyph, and "Get started" Signal Teal pill button
- hero: full-viewport Teal Stage Wash on `#151515`; centered 56px `#fffbeb` triangular/constellation glyph, 56px 600 `#fffbeb` headline (lh 0.95, ls -1.12px) with 400 `#504f4a` secondary clause, Signal Teal "Discover how" pill button; orbiting circular community nodes (80-100px discs, `#151515` fill, 1px `#383835` border) holding partner logos in `#b8b8b8`
- features: 3 inset-border cards (2-up/3-up responsive); 12px-radius top image bleeding to edges, `#00b18c` or `#ff4a5f` eyebrow, heading, `#b8b8b8` body; one card with Coral Edge Trace
- how_it_works: centered eyebrow + display headline, 3 numbered steps (2-up/3-up)
- testimonials: 2-3 cards with quote, author name, role, circular B&W portrait avatar
- pricing: 3 tier cards; middle/featured tier uses Coral Edge Trace; teal filled CTA on recommended, ghost pill on others
- faq: CSS-animated accordion with Material Icons chevrons
- cta: centered display headline + single Signal Teal pill button on Teal Stage Wash (or Diagonal Ember backdrop in lower 30%)
- footer: compact, dark, text-only secondary links, nav capsule style where applicable

## DO / DONT
- do: use `#00b18c` as sole chromatic CTA fill; set 900px radius on buttons/badges/capsules and 12px on cards/images; keep display type at -0.02em ls and 0.95-1.00 lh; use 1px inset `#383835` border as sole card depth; reserve `#ff4a5f` for eyebrows, gradients, headline emphasis, and danger outlines; keep English copy
- dont: never add new accent colors; never use 8px/16px radius on cards/images; never use pure `#ffffff` text (always `#fffbeb`); never apply drop shadows; never break single-typeface rule; never set display headlines below weight 600; never fill buttons with `#ff4a5f`
