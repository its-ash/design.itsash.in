# THEME: Avoice
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Technical architectural drafting and software specification aesthetic; crisp white paper canvas, solid ink-black panels, hairline rules, pale blueprint/material/site washes, signal-lime accents, embedded live document-markup previews
- brand: Fictional brand, product, and English copy only; never use "Avoice", its logo, trademarks, or product names

## TOKENS
- light: `--color-paper:#ffffff` (main canvas; `#fefefe` where near-white needed); `--color-drawing-ink:#0a1217` (ink text and dark contrast panels); `--color-drafting-gray:#f1f1f1`; `--color-hairline:#e6e7e8`; `--color-stone:#85898b` (metadata); `--color-graphite:#54595d` (secondary copy); `--color-archive-black:#000000` (CTA/footer band); `--color-signal-lime:#cdfe00` (demo buttons, selected states, announcement strip, graphic framing); `--color-blueprint-wash:#dceaf8`; `--color-material-wash:#f4e3cd`; `--color-site-wash:#ddefe2`; compact product-status/progress only: `--color-review-status:#5b4678`, `--color-input-status:#9a6700`, `--color-complete-status:#1a7f55`, `--color-plan-blue:#24476b`
- dark: Dark overrides under `@media (prefers-color-scheme: dark)` and `.dark` pairing `#0a1217` / `#000000` surfaces with `#ffffff` text and `#cdfe00` signal callouts
- shape: `--radius-sm:8px` (tiles/feature cards), `--radius-md:12px` (embedded document widgets), `--radius-lg:24px` (workflow modules; also `35.2px` major hero/workflow panels, `22.4px` dark product tabs, `16px` media/image containers, `999px` demo buttons/status badges); `--shadow-subtle`, `--shadow-md`, `--shadow-xl` (ordinary white cards shadowless with 1px `#e6e7e8` border); spacing scale `4,5,6,8,9,10,11,12,14,16,20,24,36,40,44,56` px; section gap `24px`, card padding `16px`, element gap `6px`
- motion: `transition:var(--transition-normal)` respecting `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-aspekta` / `--font-base`: Google Font `Inter` (Aspekta substitute, weights 350-700); `--font-ui-monospace`: `Geist Mono` (weights 350, 700)
- scale: `--text-micro-label` (`10px` w650 `1.2px` tracking on `#0a1217` chip); `--text-product-tab` (`11px` uppercase `0.88px` tracking); `--text-utility-link` (`12px` w550 `0.96px` tracking uppercase); `--text-utility-nav` (`13px` w350); `--text-body` (announcement link `13px` w550; primary nav `15px` w400); `--text-trust-heading`; `--text-card-heading` (`24px` w550 `-0.24px` tracking); `--text-hero-display` (`48px` w650 uppercase `45.6px` LH `-1.2px` tracking); `--text-section-display`; `--text-dark-section-display` (`56px` w650 `54.88px` LH `-1.96px` tracking)
- icons: Google Material Symbols/Icons; small monochrome outlined utility marks

## COMPONENT OVERRIDES
- btn: Lime Pill Demo Button (`#cdfe00` fill, `#0a1217` label `14px` w550 `0.35px` tracking, `999px` radius, `24px` horizontal padding, borderless); Secondary Gray Tile Button (`#f1f1f1` fill, `#0a1217` text, 1px `#e6e7e8` border, `8px` radius, `36px` padding all sides)
- card: Platform Feature Card (`#f1f1f1` bg, `8px` radius, `36px` padding, `#0a1217` `24px` w550 `-0.24px` heading, embedded `#ffffff` `12px`-radius `16px`-padded product widget near lower edge); ordinary white cards `1px` `#e6e7e8` border, shadowless
- other: Dark Product Tab bar (transparent `22.4px`-radius tabs, `rgba(255,255,255,0.75)` `11px` uppercase `0.88px`-tracked labels; selected tab `#ffffff` fill with `#0a1217` text)

## SECTIONS
- header: Two-tier `#ffffff` bar divided by 1px `#e6e7e8` rules (utility nav `13px` w350, primary nav `15px` w400, `6px` gaps) below full-width `#cdfe00` Announcement Strip (`#0a1217` text, `10px` w650 label on `#0a1217` dark chip tracked `1.2px`, `13px` report text + w550 link)
- hero: Split Panel with `#0a1217` left panel (`35.2px` radius) and `24px`-radius visual panel; `#ffffff` `48px` w650 uppercase title (`45.6px` LH, `-1.2px` tracking), muted light gray copy, `#cdfe00` `999px` demo button; Trust Logo Tile row below (monochrome marks on `#f1f1f1`, `8px` radius, shadowless)
- features: 3 Platform Feature Cards (`#f1f1f1`, `8px` radius, `36px` padding) with embedded `#ffffff` `12px`-radius document widgets showing specs/status/markup
- how_it_works: 3 steps in pale workflow modules (`#dceaf8`, `#f4e3cd`, `#ddefe2`), `24px`/`35.2px` radius, `#0a1217` titles, `12px` w550 `0.96px` uppercase utility links
- testimonials: Document-preview cards (`#ffffff`, `12px` radius, `16px` padding, 1px `#e6e7e8` dividers, `#85898b` metadata, `#24476b` progress strokes, `#1a7f55` completion marks)
- pricing: 3 tiers with `1px` `#e6e7e8` hairline borders, shadowless, `#cdfe00` highlight accent, Lime Pill Demo Button CTA
- faq: Accordion with `#e6e7e8` dividers, `#0a1217` questions, `#54595d` answers
- cta: `#000000` full-width surface, `#ffffff` `56px` w650 display text (`54.88px` LH, `-1.96px` tracking), `#cdfe00` as sole saturated callout
- footer: `#000000` surface, `#ffffff` text, secondary links, broad rounded dark modules only where product content needs containment
- extra: Product-led visual system pairing atmospheric architectural photography (cropped behind floating white UI) and raw black-on-white plan drawings (sometimes framed by `#cdfe00` side blocks) with interactive Dark Product Tab preview

## DO / DONT
- do: `#ffffff` main canvas, `#0a1217` major contrast sections; reserve `#cdfe00` for Lime Pill Demo Buttons, selected states, announcement emphasis, graphic framing; hero display `48px` w650 `-1.2px` / `45.6px` LH uppercase; dark-section display `56px` w650 `-1.96px` / `54.88px` LH; `12px` w550 `0.96px` uppercase utility links; 1px `#e6e7e8` borders and shadowless white cards; `999px` demo buttons/badges, `12px` document cards, `24px`/`35.2px` feature panels
- dont: no gradients (all major surfaces solid fills); no `#cdfe00` as page bg or body text outside short highlighted signals; do not replace `#0a1217` feature fields with softer charcoal; no `16px` default radius across components (reserve `16px` for media/image containers); no public nav heavier than `15px` w400 or utility nav heavier than `13px` w350; no shadows on standard cards; no semantic status colors (`#5b4678`, `#9a6700`, `#1a7f55`, `#24476b`) outside compact product-status contexts
