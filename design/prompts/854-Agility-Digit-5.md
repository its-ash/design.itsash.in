# THEME: Digit 5 (Agility Style)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: industrial warm-neutral technical dossier and robotics-grade editorial aesthetic (`#f0eeeb` to `#000000`, zero saturated color, crisp monospace eyebrows, weight-400 oversized typography)
- brand: invent fictional brand, product, and English copy; never use "Agility", its logo, trademarks, or real product names

## TOKENS
- light: `--color-warm-white:#f0eeeb` (default page canvas, never pure white); `--color-off-black:#292827`; `--color-true-black:#000000`; `--color-graphite:#393837`; `--color-charcoal:#30302f`; `--color-light-gray:#d6d3ce`; `--color-bright-white:#ffffff` (contained media cards only; `#fefefe` where near-white needed); `--color-middle-gray:#938f89`; `--color-pale-steel:#c2bfba`
- dark: `@media (prefers-color-scheme: dark)` and `.dark` invert warm neutral palette: canvas `#292827`/`#000000`, text `#f0eeeb`, utility cards `#393837`; strictly no saturated colors
- shape: `--radius-sm:2px` (icons); `--radius-md:6px` (buttons, compact controls); `--radius-lg:12px` (cards, media, nav); `--radius-pill:24px` (large destination panels only); `--shadow-sm`/`--shadow-md` neutral/none (surfaces separate via color shifts and backdrop blur); `--spacing-gap:18px`; `--section-gap:55px`; card padding `18px`; spacing scale `5, 6, 8, 10, 11, 12, 13, 15, 18, 30, 50, 55, 88, 100, 143, 150 px`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-base` = `Inter` (substitute for Agility Diatype), `IBM Plex Mono` (substitute for Agility Diatype Mono), fallback `Arial`; OpenType `"ss01", "ss07", "ss09", "ss10", "ss11"`
- scale: `--text-hero-eyebrow`: IBM Plex Mono 700 `12px/12px`, `0.96px` tracking; `--text-technical-label`: IBM Plex Mono 700 `12px/12px`, `0.72px` tracking; `--text-nav`: Inter 400 `14px/14px` (1.25 lh), `-0.14px` tracking; `--text-interface-text`: Inter 400 `19px/1.2`, `-0.19px` tracking; `--text-feature-heading`: Inter 700 `19px/1.2`, `-0.19px` tracking; `--text-card-heading`: Inter 400 `28px/28px` (1.0 lh), `-0.56px` tracking; `--text-section-heading`: Inter 400 `36px/36px` (1.0 lh), `-1.08px` tracking; `--text-hero-heading`: Inter 400 `62px/57.66px` (0.93 lh), `-1.86px` tracking
- icons: Google Material Symbols/Icons only (no inline SVGs/local icon files)

## COMPONENT OVERRIDES
- btn: Warm White Compact Button (`#f0eeeb` fill, `#292827` IBM Plex Mono 700 `12px/12px` `0.72px` tracking, `6px` radius, `13px 15px` padding); Black Outline Button (`rgba(0,0,0,0.8)` fill, `#f0eeeb` text, `1px #f0eeeb` border, `6px` radius, `15px` padding); Graphite Pill Destination Panel (`#393837` fill, `#f0eeeb` text, `1px #f0eeeb` border, `24px` radius, `18px` padding, entire panel clickable, no nested second filled control)
- card: Utility Diagram Card (`#d6d3ce` bg, `12px` radius, no shadow, `18px` bottom padding, `88.3281px` top space for title/diagram, `28px/28px` Inter 400 `-0.56px` heading, compact dark body, thin `#292827` outlined diagram blocks near bottom); White Media Card (`#ffffff` fill, `12px` radius, no shadow, full-bleed imagery clipped to edge); Rounded Editorial Image (`12px` radius, edge-to-edge crop, soft low-contrast on `#f0eeeb`)
- other: Technical Section Eyebrow (uppercase IBM Plex Mono 700 `12px/12px`, `0.72px` tracking, `#292827` on light / `#f0eeeb` on dark, `18px` gap above content); Text-First Introduction Block (small left mono eyebrow + right `36px/36px` Inter 400 `-1.08px` `#292827` copy column directly on `#f0eeeb` with no card borders)

## SECTIONS
- header: floating Translucent Global Navigation (`12px` radius, `#e8e3d8b3` translucent tan fill, `57px` backdrop blur, `#f0eeeb` Inter 400 `14px/14px` `-0.14px` text, `10px` item gaps, `6px`-radius compact controls, theme toggle, mobile accessible hamburger)
- hero: Hero Media Stage: full-bleed placeholder product-film/machine photo over `#000000`/`#292827` with strong dark overlay; `#f0eeeb` mono eyebrow (`12px` 700 `0.96px`), `#f0eeeb` `62px/57.66px` Inter 400 (`-1.86px` tracking) headline, Warm White Compact Button, lower-edge pause indicator
- features: 3 equal Utility Diagram Cards in a row
- how_it_works: 3 steps using Utility Diagram Cards or numbered blocks with Technical Section Eyebrow (and Text-First Introduction Block pattern)
- testimonials: contained `#ffffff` or `#d6d3ce` cards, `12px` radius, no shadow
- pricing: 3 tiers; Graphite Pill Destination Panel treatment for highlighted tier, standard `12px` cards for others
- faq: CSS-driven accordion using existing elements only
- cta: dark `#292827` band, `#f0eeeb` copy, Warm White Compact Button or Graphite Pill
- footer: Dark Resource Footer (`#292827` bg, `#f0eeeb` headings/links, `12px` uppercase mono category markers, no elevation, divided by spacing and thin `#938f89` strokes, secondary links)

## DO / DONT
- do: keep palette strictly neutral (`#f0eeeb` through `#000000`); use Inter 400 on `62px` and `36px` display headlines; reserve `#ffffff` for contained media cards and `#f0eeeb` for light canvas
- dont: no saturated UI colors; no drop shadows on `#ffffff` or `#d6d3ce` cards; no border radii larger than `12px` on media/utility cards or compact buttons (only destination panels use `24px`); no `9999px` pill radius; no `600-700` weight on large display headlines; never place light-section copy on pure white by default
