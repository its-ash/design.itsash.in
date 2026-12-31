# THEME: Apple iPhone 18 Pro Inspired
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Dark pro-hardware showcase on Obsidian `#000000` with subtle Carbon `#1d1d1f` -> `#000000` fade, oversized Porcelain headlines, and `#fefefe` comparison inversions
- brand: Invent fictional consumer-hardware brand, product name, English copy, and imagery; forbid "Apple", Apple logo, trademarks, "iPhone", or "SF Pro"

## TOKENS
- light: `--color-obsidian:#000000`; `--color-graphite:#0e0e0e`; `--color-carbon:linear-gradient(#1d1d1f, #000000 288px)`; `--color-steel:#333336`; `--color-slate:#6e6e73`; `--color-ash:#86868b`; `--color-porcelain:#f5f5f7`; `--color-white:#fefefe` (use `#fefefe`, never `#ffffff`, for near-white); `--color-accent-blue:#0071e3`; `--color-link-dark:#2997ff`; `--color-link-light:#0066cc`; `--color-copper-new:#b64400`; `--color-optical-yellow:#ffd500`; opened dark nav `#161617`; Product Nav keyline `#282828`; nav labels `rgba(255,255,255,0.8)`, glyphs `#cccccc`; Dark Pricing Capsule `rgba(66,66,69,0.72)`; Device Selector Input `rgba(255,255,255,0.04)`; light-mode canvas must use a muted tone (not pure `#ffffff`)
- dark: `@media (prefers-color-scheme: dark)` and/or `.dark` class; contrast pairing enforced both themes
- shape: spacing `4,6,7,8,10,12,14,16,20,24,28,32,48,90,144,210` px; section gap `24px`; card padding `16px`; element gap `4px`; radius: `--radius-lg:28px` (cards/media/tiles/images), links `10px`, pills `9999px`, inputs `980px`, buttons `170px`, nav `20px`, compact buttons `36px`; `--shadow-subtle: rgb(40,40,40) 0px 0px 0px 1px`, `--shadow-subtle-2: rgb(110,110,115) 0px 0px 0px 1px` (no drop shadows on cards/tiles/frames)
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` (SF Pro substitute) bound to `--font-base`
- scale: `--text-utility-nav` wt400 12px/1.33 (-0.12px); `--text-body` wt400 14px/1.29 (-0.224px); `--text-body-strong` wt600 14px/1.29 (-0.224px); `--text-section-nav` wt500 17px/1.47 (-0.374px); `--text-product-label` wt600 19px/1.21 (0.228px); `--text-feature-stat` wt600 28px/1.00 (0.196px); `--text-hero-product-name` wt600 32px/1.13 (0.128px); `--text-display` wt600 80px/1.05 (-1.2px); `--text-display-xl` wt600 96px/1.04 (-1.44px)
- icons: Google Material Symbols only; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Blue Purchase Pill (`#0071e3` fill, white `12px/400` 16px lh `-0.12px`, `170px` radius, compact `7px 14px` padding); Outlined Explore Pill (transparent, `#f5f5f7` text, `1px` `#6e6e73` outline, `9999px` radius, `12px/400` 16px lh `-0.12px`); min `44x44px` touch targets
- card: Feature Metric Tile (`#000000`, `28px` radius, no shadow, centered crop/icon, `#f5f5f7` `28px/600` 28px lh `0.196px`, `#86868b` text); Pale Comparison Card (`#fefefe` fill, `#1d1d1f` text, `28px` radius, no shadow, `16px` spacing, `#0066cc` links)
- other: Dark Pricing Capsule (`rgba(66,66,69,0.72)` fill, `rgba(255,255,255,0.8)` text, `36px` radius beside Blue Purchase Pill); Highlights Media Frame (`28px` radius, no shadow, `#f5f5f7` messaging, translucent `#333336` pagination pill); Upgrade Comparison Panel (`#1d1d1f`, `28px` radius, `#f5f5f7` `40px+` text, `#86868b` support, multi-column grid of black `28px` tiles); Device Selector Input (`rgba(255,255,255,0.04)`, `1px` `#6e6e73` border, `#f5f5f7`, `980px` radius, `24px` left / `45px` right padding, focus `1px` `#0071e3` outline `1px` offset); New Release Marker (text-only `#b64400`, `12px/600` 16px lh `-0.12px`, no badge container)

## SECTIONS
- header: Global Utility Nav `44px` `#000000` (`12px/400`, `rgba(255,255,255,0.8)`, `#cccccc` glyphs; opened `#161617` `20px` radius) + dark-mode toggle; Upgrade Announcement Strip `#1d1d1f` (`14px/400`, `#f5f5f7`, `20px` lh, `-0.224px`, `#2997ff` links); Product Section Nav `#0e0e0e` (`20px` radius, `1px` `#282828` keyline, `19px/600` `#f5f5f7` name, `17px/500` `25px` lh `-0.374px` links)
- hero: Full-bleed `#000000` Hero Product Stage, photorealistic invented hardware render, `#f5f5f7` product name `32px/600` `36px` lh `0.128px`, display statement `80px/600` `84px` lh `-1.2px`, lower-edge Dark Pricing Capsule + Blue Purchase Pill
- features: 3 cards using Highlights Media Frame + Feature Metric Tiles (`#000000`, `28px` radius)
- how_it_works: 3 steps in Upgrade Comparison Panel (`#1d1d1f`, `28px` radius) + multi-column grid of black `28px` Feature Metric Tiles + Device Selector Input
- testimonials: Pale Comparison Cards (`#fefefe`, `#1d1d1f` text, `#0066cc` links)
- pricing: 3 tiers with Blue Purchase Pill, Outlined Explore Pill, Device Selector Input, text-only New Release Marker `#b64400`
- faq: Accessible accordion
- cta: Final CTA with Blue Purchase Pill + Dark Pricing Capsule
- footer: Secondary links + metadata

## DO / DONT
- do: Use `#fefefe` (never `#ffffff`) for near-white; muted tone for light-mode bg; `44x44px` minimum touch targets
- dont: No `#ffffff`; no pure white light-mode bg; no badge container on New Release Marker `#b64400`; no drop shadows on tiles/frames/cards; no real "Apple"/"iPhone"/"SF Pro" names or trademarks
