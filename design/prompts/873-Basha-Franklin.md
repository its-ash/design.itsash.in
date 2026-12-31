# THEME: Basha-Franklin
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: stark architectural monograph; warm plaster canvas, razor-sharp 0px geometry, continuous 1px ink grid rules, full-bleed architectural photography, and deep reception-navy endcap
- brand: fictional brand name, product, and English copy; never use "Basha-Franklin", its logo, trademarks, or product names

## TOKENS
- light: `--color-plaster-canvas: #f4ede6` (primary page field); `--color-gallery-white: #fefefe` (masthead and bright planes only; avoid pure white); `--color-ink: #000000` (text, 1px grid rules); `--color-footer-cream: #eddbcc` (footer text/controls/rules); `--color-reception-navy: #001060` (large footer endcap); `--color-terracotta-wash: #e5c0a4` (large warm feature surfaces/decorative fills only); plus standard `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` class (`localStorage` persisted); maintain light-bg/dark-text and dark-bg/light-text contrast pairing
- shape: `--radius-sm/md/lg: 0px` (all buttons, inputs, cards, links, images at 0px); `--shadow-sm/md: none`; `--spacing-gap: 9px` (9px close relationships, 36px nav group separation, 93px major footer groups; 0px pad inside project tiles; 1px Ink grid rules); `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: `--font-base` binding Google Font substitutes `Arial`/`Helvetica` (STKBureau-Sans sub) and `Cormorant Garamond`/`Georgia` (STKBureau-Serif sub)
- scale: eyebrows/compact links: 12px uppercase Sans, 15.6px lh, +0.48px track; editorial nav/lead statements: 29px Serif, 34.2px lh, -0.576px track
- icons: Google Material Symbols only; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: 0px radius, transparent backgrounds, Ink or Footer Cream text; no filled conversion buttons; footer newsletter pairs with transparent 14px arrow button
- card: 0px radius, no shadows, 0px padding inside project tiles; separated by continuous 1px Ink grid rules
- other: footer newsletter field uses transparent navy bg, Footer Cream text, 1px Footer Cream rule, 0px radius/padding

## SECTIONS
- header: thin Gallery White (`#fefefe`) masthead spanning viewport; menu trigger left, centered wordmark, social links right
- hero: full-bleed architectural photography directly below header
- features: 3 cards on Plaster Canvas (`#f4ede6`) portfolio index with continuous 1px Ink rules; asymmetric three-column mosaic with varied tile dimensions, text in grid cells above/beside raw sharp-cornered edge-to-edge rectangular images
- how_it_works: 3 steps flowing seamlessly on Plaster Canvas without alternating color bands
- testimonials: architectural editorial quote blocks on Plaster Canvas (or Terracotta Wash `#e5c0a4` for large warm feature surfaces)
- pricing: 3 tiers framed by 1px Ink grid rules, 0px radius, transparent Ink-text controls
- faq: ruled editorial accordion rows on Plaster Canvas
- cta: Final CTA statement with transparent Ink-text button (no filled conversion button)
- footer: large Reception Navy (`#001060`) endcap with Footer Cream (`#eddbcc`) text/controls, secondary links, 93px major group spacing, and transparent-navy newsletter field

## DO / DONT
- do: use Plaster Canvas `#f4ede6` as primary page field and `#fefefe` only for masthead/bright planes; use architecture photography in edge-to-edge rectangular crops; keep spacious section rhythm and compact 9px/36px/93px grid relationships
- dont: use rounded corners, pills, shadows, gradients, multicolor accents, or filled conversion buttons; alternate color bands before the Reception Navy footer; use pure `#ffffff`; use "Basha-Franklin" or its trademarks
