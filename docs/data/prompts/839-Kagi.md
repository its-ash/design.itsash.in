# THEME: Kagi
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: clean privacy-search editorial minimalism; crisp white and graphite surfaces accented with sunlit gold, lavender panels, and violet links
- brand: invent fictional brand, product, and realistic English copy; never use "Kagi", its logo, trademarks, or product names; no lorem-ipsum-only

## TOKENS
- light: `--color-graphite-1000`: `#18181a`; `--color-white`: `#ffffff` (explicit `--bg-primary` canvas token; use `#fefefe` where generic near-white needed); `--color-graphite-800`: `#454549`; `--color-graphite-900`: `#2f2f31`; `--color-graphite-100`: `#e6e6e8`; `--color-graphite-200`: `#cfcfd1`; `--color-graphite-300`: `#b7b7bb`; `--color-graphite-600`: `#707077`; `--color-chrome-lavender`: `#efecff`; `--color-mist`: `#d6e3e8`; `--color-kagi-violet`: `#6c5edc`; `--color-lavender-panel`: `#c9c1ff`; `--color-sunlit-gold`: `#ffb319`; `--color-soft-apricot`: `#ffe1a4`
- dark: true surface inversion (`#18181a`-ish dark canvas with light text, pastel panels `#efecff`/`#c9c1ff`/`#ffb319`/`#ffe1a4`/`#d6e3e8` darkened appropriately, `#6c5edc` violet links adjusted for contrast)
- shape: base `4px` (comfortable density); max-width `1176px`; section gap `64px`; card padding `24px`; element gap `24px`; radii: cards `24px`, links `5px`, pills `48px`, images `12px`, inputs `32px`, buttons `48px`; shadows: `--shadow-xl`: `rgba(0,0,0,0.09) 1px 8px 30px 0px`, `--shadow-lg`: `rgba(0,0,0,0.22) 0px 0px 24px 0px`
- motion: inherit `common.md` (`--transition-fast`, `--transition-normal`, `--ease-standard`)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `DM Sans` (Lufga substitute), `system-ui`, `Arial`
- scale: `--text-button-label` system-ui 400 `14px/1.6`; `--text-footer-label` Arial 400 `14px/1.43`; `--text-nav` Lufga-sub 400 `16px/1.5`; `--text-body` system-ui 400 `16px/1.5`; `--text-body-relaxed` system-ui 400 `16px/1.6`; `--text-ecosystem-eyebrow` Lufga-sub 400 `18px/1.6`; `--text-card-heading` Lufga-sub 600 `24px/1.33`; `--text-inverted-section-heading` Lufga-sub 500 `24px/1.33`; `--text-section-heading` Lufga-sub 600 `46px/1.13`; `--text-display` Lufga-sub 600 `60px/1.13`
- icons: Google Material Symbols (including right-aligned thin white chevron in FAQ); no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Filled Capsule (`#18181a` fill, `#ffffff` text, `48px` radius, `7px 24px` padding, system-ui `14px/400`)
- card: White Utility Tile (`#ffffff`, `1px` `#e6e6e8` border, `24px` radius, `24px` padding, `#18181a` text, `24px` internal gaps); Showcase Cards (`#ffb319` Sunlit Gold or `#c9c1ff` Lavender Panel, `24px` radius, `24px` padding, `#ffffff` `12px`-radius screenshot inset with `--shadow-lg`, Lufga-sub `24px/600` `#18181a` title, `#454549` copy, Filled Capsule Button)
- other: Search Field (`#ffffff`, `#18181a` text, `1px` `#18181a` border, `32px` radius, `11px 21px` padding, `#707077` placeholder, focus retains `#18181a` outline + `--shadow-xl`; inverted variant: `#2f2f31` bg, `#ffffff` text, `1px` `#ffffff` border, `#b7b7bb` placeholder, `#ffffff` focus outline)

## SECTIONS
- header: `16px/1.5` DM Sans nav links, Filled Capsule CTA, theme toggle
- hero: centered stack: Lufga-sub `60px/600` display headline, Lufga-sub `16px/400` supporting copy, wide pill Search Field (`32px` radius) with soft `--shadow-xl`, generous white space
- features: 3 White Utility Tiles (`24px` radius, `1px` `#e6e6e8` border) in responsive grid
- how_it_works: 3 steps with Material icons, `#18181a` headings, `#454549` body
- testimonials: cards with `#454549` quote, `#18181a` name
- pricing: 3 tiers, middle tier highlighted with Chrome Lavender (`#efecff`) surface
- faq: `#18181a` band, centered accordion column; `1px` `#2f2f31` bottom borders, `#ffffff` Lufga-sub `24px/500` questions, right-aligned thin white chevron, `#cfcfd1` answer copy, `24px` gap below question, no separate panel
- cta: centered headline + Filled Capsule Button
- footer: `#18181a` band, text columns (not cards), Arial `14px/400` labels in `#b7b7bb`, links in `#cfcfd1`, `12px` row gaps

## DO / DONT
- do: maintain `24px` card/element rhythm and `1176px` max-width; ensure dark mode inverts surfaces and adjusts violet/pastel contrast
- dont: no separate card panels on FAQ rows or footer link columns; no "Kagi" brand/logo/trademarks/product names; no inline CSS
