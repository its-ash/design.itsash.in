# THEME: AYOCIN
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Warm architectural editorial minimalism; sunlit porcelain and espresso surfaces, atmospheric stone gradients, oversized monospace metrics, zero drop shadows, hairline 1px rules
- brand: Fictional brand, product, and English copy only; never use "AYOCIN", its logo, trademarks, or product names

## TOKENS
- light: `--color-porcelain-cream:#fcf6ec` (Level 0 default canvas; `#fefefe` only where near-white needed); `--color-espresso-ink:#2e2521` (primary text, Level 4 dark surface); `--color-parchment-border:#d3ccc3`; `--color-stone-haze:#cec1b2`; `--color-ivory-sand:#f4e8d7` (Level 2); `--color-daylight-wash:#fdf0c7` (Level 1 band); `--color-peach-wash:#fdc6b3` (Level 3 band); `--color-sunlit-stone-gradient:linear-gradient(266.47deg, #c4b3a3 41.41%, #9f8e7a 97.58%)`; Espresso Content Card `#2c2722`; Translucent Feature Card `rgba(178,162,139,0.1)`; Tab border `rgba(252,246,236,0.1)`; Cream Underline rule `rgba(252,247,237,0.1)`; light bg + dark text / dark bg + light text pairing
- dark: Dark overrides under `@media (prefers-color-scheme: dark)` and `.dark` inverting surfaces to `#2e2521` / `#2c2722` with `#fcf6ec` text and low-opacity cream rules
- shape: radius cards `10px`, pills `9999px`, inputs/tabs `0px`, buttons `20px`, circular controls `100%`, decorative capsules `500px`; shadow none on cards/buttons/panels; elevation via tonal fields, translucent overlays, blur (`8px`/`16px` overlays; `70-80px` atmospheric light), 1px rules; `--spacing-*`: `5,8,9,10,12,14,15,18,20,30,35,40,50,60,100,120` px; section gap `30px`, card padding `20px`, element gap `20px`
- motion: `transition:var(--transition-normal)` respecting `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:Manrope` (weights 400, 500; Systemia substitute); Mono `Azeret Mono` (weight 500); Google Fonts only
- scale: `--text-caption:12px/1.4/400`; `--text-body:14px/1.4/400`; `--text-nav:14px/1.2(16.8px)/500`; `--text-button:14px/1(14px)/500`; `--text-heading:36px/1(36px)/500` (normal tracking, compact, no bold); `--text-display:60px/1/500`; `--text-metric-display:170px/0.9(153px)/-13.6px/500` Azeret Mono (punctuation in Manrope `170px/153px/500`); `--text-masthead-display:240px/0.8/500`
- icons: Google Material Symbols; arrow icon in right pocket of order pills; icon-only circular carousel controls

## COMPONENT OVERRIDES
- btn: Espresso Order Pill (`#2e2521` fill, `#fcf6ec` text, 1px `#fcf6ec` border, `14px/14px` w500, `20px` radius, padding `10px 60px 10px 20px`, right-pocket arrow); Porcelain Order Pill (`#fcf6ec` fill, `#2e2521` text, 1px `#2e2521` border, same sizing/arrow); Ivory Circular Carousel Control (`#f4e8d7` fill, `#2e2521` icon/border, `100%` radius, 0 padding); Transparent Feature Tab (transparent bg, `#fcf6ec` `14px/19.6px` w400, 1px `rgba(252,246,236,0.1)` border, `0px` radius, padding `10px 20px`)
- card: `10px` radius, shadowless; Translucent Feature Card (`rgba(178,162,139,0.1)` fill, 0 outer padding, `20px` content inset); Porcelain Content Card (`#fcf6ec` fill, `10px` padding); Espresso Content Card (`#2c2722` fill, 0 outer padding, `#fcf6ec` text)
- other: Espresso Underline Input (light surfaces: transparent fill, `#2e2521` text, 1px `#2e2521` underline/border, `0px` radius, 0 padding); Cream Underline Input (dark surfaces: transparent fill, `#fcf6ec` `14px/19.6px` text, 1px `rgba(252,247,237,0.1)` rule, `0px` radius, vertical padding `10px`, muted cream placeholder)

## SECTIONS
- header: Transparent Hero Header integrated with hero image, `#fcf6ec` `14px/16.8px` w500 text, thin low-opacity cream separator rules
- hero: Full-bleed `#cec1b2` Stone Haze product hero with `70-80px` architectural shadow blur, centered tall illuminated product render, transparent `#fcf6ec` nav, Espresso Order Pill, `240px` masthead display title spanning composition
- features: Dark `#2e2521` panel, `#fcf6ec` `36px/36px` w500 heading, 3-item transparent feature-tab row, 3 shadowless feature cards
- how_it_works: 3 steps with numbered Monospaced Metric Display (`170px` Azeret Mono) or step indicators
- testimonials: Contained cards on warm surfaces
- pricing: 3 tiers using Porcelain (`#fcf6ec`) and Espresso (`#2c2722`) content cards
- faq: Accordion or list with underline input styling
- cta: Dark block with Cream Underline Input signup and Porcelain Order Pill
- footer: Minimal footer with secondary links

## DO / DONT
- do: `#fcf6ec` default canvas, `#2e2521` default text; `14px` w500 nav/labels, `14px/19.6px` w400 longer control labels; `36px/36px` w500 feature headings; reserve `170px`/`240px` for isolated editorial statements; `20px`-radius filled conversion buttons (`10px 60px 10px 20px`); `10px` shadowless cards; `0px` inputs/tabs; `20px` small-group gaps, `30px` section spacing; place `#fdf0c7` and `#fdc6b3` in broad background bands only
- dont: no `#000000` primary (use `#2e2521`); no blue/green/red/high-chroma accents; no drop shadows on cards/buttons/panels; no rounding inputs/tabs beyond `0px`; no `9999px` pills for content cards; no display weight above 500; no `--color-sunlit-stone-gradient` on every section (limit to atmospheric image/product backgrounds)
