# THEME: Devin
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: electric ink on drafting paper; warm off-white technical canvas, near-black carbon typography, sharp 2px utility buttons, dark graphite bento cards, and a single electric violet-blue accent
- brand: invent fictional software brand, product name, and English copy; never use "Devin", its logo, trademarks, or product names

## TOKENS
- light: `--color-paper:#f7f6f5` (default page bg, nav, footer; never `#ffffff` for page bg, use `#fefefe` only where near-white is needed), `--color-carbon:#141414` (primary text, dark buttons, 1px outlines), `--color-tile-gray:#efefef` (tiles, cards), `--color-mist:#e7e7e7` (inverse text on dark), `--color-graphite:#1f1f1f` (dark bento cards), `--color-steel:#7d7d7d` (eyebrows, muted labels), `--color-white:#ffffff` (text on dark/blue controls), `--color-electric-blue:#2200ff` (`--primary` accent)
- dark: define under `.dark` & `@media (prefers-color-scheme: dark)` preserving light/dark contrast pairing
- shape: 4px spacing base; section gap 36px, card padding 12px, element gap 4px; radius: cards 16px, links/buttons 2px, pills 200px, accented controls 7.2px; no shadows on `#efefef` Tile Gray or `#1f1f1f` Graphite cards
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts Inter (`--font-base`, nbInternationalPro substitute) + IBM Plex Mono (geistMono substitute)
- scale: micro 11px/1.2; nav 14px/1.4; code IBM Plex Mono 15px/1.5; body-strong 15px/1.5 500; body 16px/1.5; body-large 17px/1.5; eyebrow 21px/1.5; heading-small 24px/1.27 500 -0.48px; heading-inverse 26px/1.25 500; display 64px/1.16 500 -2.56px; hero-display 70px/1.0 500 -2.8px
- icons: Google Material Symbols only (no inline SVGs or local icon files); `#2200ff` stroke accent sparingly

## COMPONENT OVERRIDES
- btn: Carbon Compact (`#141414` fill, `#ffffff` text, 2px radius, `6px 12px 5px` padding); Outlined Utility (transparent, 1px `#141414` border, `#141414` text, 2px radius, `6px 8px 5px 12px` padding); Pill Filter (transparent, `#141414` text/border, 200px radius, `6px 8px 5px 12px` padding); Electric Blue Control (`#2200ff` fill, `#ffffff` text, 7.2px radius); Hero Action Pair (Carbon Compact + Outlined Utility, 8px gap, 16px body sizing)
- card: Pale Logo Tile (`#efefef` Tile Gray, 16px radius, no shadow, `4px 0` padding, centered `#7d7d7d` Steel mark); Integration Tile (same, irregular skyline arrangement); Dark Bento Feature Card (`#1f1f1f` Graphite fill, 16px radius, no shadow, 0px outer padding, `#e7e7e7` Mist 26px/1.25 500 headings, inset pale module)
- other: Tailwind CSS / `@layer`/`@apply` mapped to CSS vars

## SECTIONS
- header: `#f7f6f5` Paper nav, Inter 14px/1.4 links, Carbon Compact / Outlined Utility controls, theme toggle
- hero: `#f7f6f5` Paper canvas; Inter 500 70px/1.0 -2.8px `#141414` display headline with sparse `#2200ff` emphasized fragment; Hero Action Pair (8px gap); Pale Logo Tiles / irregular skyline Integration Tiles
- features: 3 Dark Bento Feature Cards (`#1f1f1f`, 16px radius, 0 outer padding, `#e7e7e7` 26px/1.25 500 headings, inset `#efefef` pale module)
- how_it_works: 3 steps with `#7d7d7d` 21px/1.5 eyebrows and IBM Plex Mono 15px/1.5 code blocks
- testimonials: `#efefef` Tile Gray cards (16px radius, no shadow)
- pricing: 3 tiers with sharp 2px buttons and rare 7.2px `#2200ff` Electric Blue CTA
- faq: keyboard-accessible accordion with Pill Filter or sharp 2px controls
- cta: `#2200ff`-accented headline fragment + Hero Action Pair
- footer: `#f7f6f5` Paper bg, secondary links, `#7d7d7d` muted labels, theme toggle

## DO / DONT
- do: use `#2200ff` Electric Blue sparingly for emphasized headline fragments, product links, icon strokes, and rare 7.2px control; display headings weight 500 only with tight negative tracking on 64px/70px
- dont: no bright colors beyond `#2200ff`; no shadows on `#efefef` Tile Gray or `#1f1f1f` Graphite cards; no pure `#ffffff` as light page background
