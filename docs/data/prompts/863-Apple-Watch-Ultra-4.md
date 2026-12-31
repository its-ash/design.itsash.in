# THEME: Apple Watch Ultra 4 Inspired
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Rugged outdoor hardware stage on Absolute Black `#000000` and Carbon `#111111`, all-caps Polar White display headlines, Battery Green metrics, and deliberate Pale White `#ffffff` card inversions
- brand: Invent original fictional brand, logo mark (text wordmark or Material Symbol), product, and English copy; forbid "Apple", Apple logo, or any Apple product/trademark names or imagery

## TOKENS
- light: Carbon `#111111` default canvas (use `#fefefe` where white/near-white needed; never pure white default page bg); `--color-polar-white:#f5f5f7`; `--color-absolute-black:#000000`; `--color-carbon:#111111`; `--color-white:#ffffff`; `--color-graphite:#1d1d1f`; `--color-steel:#86868b`; `--color-divider-gray:#6e6e73`; `--color-control-charcoal:#333336`; `--color-glyph-silver:#cccccc`; `--color-battery-green:#00d959` (battery/performance metrics only); `--color-link-blue:#0066cc` (unfilled text links only); `--color-purchase-blue:#0071e3` (compact filled Buy/Learn-more pills only); `--color-launch-orange:#ff791b` (future availability); `--color-new-orange:#b64400` (newness); `--color-ember-black:#311400` (colored badge surface); nav labels `rgba(255,255,255,0.8)`; Dark Selector Chips `rgba(66,66,69,0.72)`; Pill Search Input fill `rgba(255,255,255,0.04)`
- dark: `@media (prefers-color-scheme: dark)` and `.dark` class; contrast pairing enforced both themes
- shape: spacing `--spacing-4` .. `--spacing-210`; `--radius-sm:5px`, `--radius-md:10px`, `--radius-lg:28px`, `--radius-pill:980px`, `--radius-chip:36px`; `--shadow-sm/md` defined but unused on `28px` tiles (zero drop shadows on tiles)
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` (substituting `--font-sf-pro-display` / `--font-sf-pro-text`)
- scale: `--text-micro-label`, `--text-global-nav` (`12px/12px` wt400), `--text-button-label`, `--text-body` (`17px/25px`), `--text-body-strong` (`14px/18px` wt600), `--text-product-label` (`17px/21px` wt600), `--text-section-heading`, `--text-metric-heading`, `--text-display-metric`, `--text-hero-display` (`64px/68px` wt600, `-0.576px` tracking, all-caps), `--text-accent-display`; badge `12px/16px` wt600
- icons: Google Material Symbols only; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Purchase Blue `#0071e3` `980px` pill for compact filled Buy/Learn-more buttons only; Link Blue `#0066cc` unfilled text links only
- card: Black `28px`-radius media tiles (no shadow); Pale White `#ffffff` `28px`-radius information tiles (no shadow, Graphite `#1d1d1f` text)
- other: Dark Selector Chips (`rgba(66,66,69,0.72)` fill, `36px` radius); Feature Accordion Rows (`#333336` pills, `36px` radius, `rgba(255,255,255,0.8)` text, circular plus glyph prepended, brighter gray fill when selected); Availability Badge (`#ff791b` or `#b64400` text on `#311400`, `12px/16px` wt600); Pill Search Input (`rgba(255,255,255,0.04)` fill, Polar White text, `1px` `#6e6e73` border, `980px` radius, `24px` left / `45px` right padding)

## SECTIONS
- header: Global Commerce Nav `44px` Carbon `#111111`, `12px/12px` wt400 `rgba(255,255,255,0.8)` labels, `#cccccc` glyphs, `4px` gaps, fictional wordmark/Material Symbol, dark-mode toggle; Product Local Nav `52px` Carbon bar, `17px/21px` wt600 title in `rgba(255,255,255,0.8)`, `12px/12px` links, Polar White active underline
- hero: Absolute Black `#000000` stage, small product lockup, all-caps Polar White `64px/68px` wt600 `-0.576px` headline, floating placeholder/CSS hardware render (no gradients), centered purchase stack with `#0071e3` `980px` Buy pill above Polar White `14px/18px` wt600 pricing + finance line
- features: 3 cards on Carbon `#111111` with left-aligned Polar White display heading + `28px`-radius black media tiles (no shadow); one tile uses B&W athletic photo with overlaid Polar White `17px/25px` copy and `#00d959` metric; Dark Selector Chips (`36px` radius)
- how_it_works: 3 steps on Carbon `#111111` bands, oversized Polar White headings, close-look module with left stack of Dark Selector Chips beside oversized cropped product render
- testimonials: Pale White `#ffffff` `28px`-radius information tiles (deliberate inversion), Graphite `#1d1d1f` text, `#0066cc` text-only reference links, no shadows
- pricing: 3 tiers using White Information Tile style, `#0071e3` pill CTAs, Steel `#86868b` muted feature lists
- faq: Feature Accordion Rows (`#333336` pills, `36px` radius, circular plus glyph, brighter gray selected state)
- cta: Centered purchase affordance on Carbon/Absolute Black, `#0071e3` pill + pricing
- footer: Polar Footer Band `#f5f5f7` with Graphite `#1d1d1f` text, secondary links, `#0066cc` references

## DO / DONT
- do: Keep `44px` global nav with `12px` labels visually smaller than product content; keep `#000000` hero stage flat; reserve `#00d959` for battery/performance metrics and `#0071e3` for compact Buy/Learn-more pills
- dont: No gradients behind hero hardware; no drop shadows on `28px` tiles; no rectangular `4px`/`8px` button corners; no inline SVGs; no real Apple brand/logo/trademarks/imagery
