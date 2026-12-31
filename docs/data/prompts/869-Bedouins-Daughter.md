# THEME: Bedouin's Daughter (Nocturnal Zine)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: dark nocturnal zine editorial; near-black void canvas threaded with continuous desert-butter yellow hairlines, typography, and raw 0px photographic tiles
- brand: invent fictional brand name, products, and English copy; never use real "Bedouin's Daughter" brand name, logo, trademarks, or product names

## TOKENS
- light: optional light-theme tokens via CSS variables (`#fefefe` where near-white needed, dark text on light surfaces) while preserving default nocturnal zine palette under `.dark` / `prefers-color-scheme: dark`
- dark: `--color-void: #000000` (default canvas, marquee bar, white-pill text); `--color-charcoal: #080808` (final CTA panel); `--color-ink: #111111` (add-to-bag fill); `--color-white: #ffffff` (body text, 48px display statements, pill outlines/fills); `--color-ash: #999999` (muted FAQ answers/secondary text); `--color-desert-butter: #f5e78d` (continuous editorial thread: wordmark, nav, 1px rules, badges, headings, kickers, tracked links)
- shape: base 4px; `--spacing-4/8/12/16/20/24/32/40/64/100`; section gap 64px; card padding 12px (Product Tile 0px); element gap 12px; radius: cards/links/images 0px, badges 2px, buttons 20px (forbid button radii between 20px and 100px), pills 100px; `--shadow-subtle: inset 0 0 0 1px #ffffff` (white keyline; zero cast shadows, zero gradients); flat tonal shifts + 1px `#f5e78d` hairlines
- motion: `transition: var(--transition-normal)` respecting `prefers-reduced-motion`; 40s linear horizontal announcement marquee loop; tracked link hover transitions `text-decoration-color` only (no filled hover); active `scale(0.97)`; card hover `translateY(-2px)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts; `--font-rom`: Arial/Helvetica sans substitute, weights 400/700; `--font-gaisyr`: Libre Baskerville (Georgia fallback) serif, weights 400/700; `--font-abc-rom-extended`: Arial Narrow/Arial sans, weight 500; `--font-rom-extended`: Arial Narrow/Impact sans, weights 400/700; `--font-gtstandard-m`: Arial/Helvetica sans, weight 400
- scale: `--text-announcement` 500 10px/1.00 `--font-abc-rom-extended`; `--text-button-label` 700 12px/1.00 `--font-rom` uppercase; `--text-body` 400 14px/1.40 `--font-rom`; `--text-utility-link` 400 14px/1.40 `--font-rom` tracking 1.68px; `--text-section-kicker` 700 14px/1.20 `--font-gaisyr`; `--text-editorial-quote` 700 16px/1.20 `--font-gaisyr`; `--text-editorial-heading` 700 20px/1.10 `--font-gaisyr` tracking 1.2px (uppercase labels only); `--text-display` 700 48px/1.20 `--font-rom-extended` (57.6px lh, uppercase, normal tracking)
- icons: Google Material Symbols/Icons only

## COMPONENT OVERRIDES
- btn: White Outline Pill Link (transparent, `#ffffff` text, 1px `#ffffff` border, 100px radius, 12px 24px padding, ROM 12px/700 uppercase); White Filled Pill Link (`#ffffff` fill, `#000000` text+border, 100px radius, 12px 24px padding, ROM 12px/700 uppercase); Add-to-Bag Button (`#111111` fill, `#ffffff` text, 1px `#ffffff` border + `inset 0 0 0 1px #ffffff` keyline, 20px radius, 8px 12px padding); Transparent Yellow Nav Control (transparent, `#f5e78d` text, 1px `#f5e78d` border, 0px radius, 0px padding); Tracked Collection Link (transparent, `#f5e78d`, 0px radius, ROM/Gaisyr 14px/400 19.6px lh uppercase 1.68px tracking, `text-decoration-color` transition on hover only)
- card: Product Tile (transparent, 0px radius, no border/shadow, 0px card padding, `#ffffff` product copy over/beneath raw-edge photo, 12px internal rhythm, separate `#111111` 20px-radius Add-to-Bag button)
- other: New Product Badge (transparent, `#f5e78d` text, 1px `#f5e78d` border, 2px radius, 6px 10px padding, ROM 10px/400 10px lh uppercase 1.2px tracking); Editorial Section Heading (`#f5e78d` Gaisyr 20px/700 22px lh, 1.2px tracking uppercase only)

## SECTIONS
- extra: Announcement Marquee (top full-width `#000000` bar, repeating `#ffffff` uppercase ABC ROM Extended 10px/500 single-line messages, 40s linear loop)
- header: transparent Editorial Utility Navigation overlaying hero image (`#f5e78d` ROM 14px/700 lowercase, 10px 22px padding where padded, 1px solid `#f5e78d` rule overlaying image rather than opaque header) + theme toggle
- hero: full-bleed sun-drenched photographic field; oversized `#f5e78d` butter-yellow wordmark spanning upper composition; overlaid utility nav + 1px `#f5e78d` divider
- features: 3 Product Tiles / editorial cards with raw 0px-radius photography, `#ffffff` metadata, `#f5e78d` badges/accents
- how_it_works: 3 steps with numbered markers, ROM 14px/1.4 body copy, `#f5e78d` Gaisyr 14px/700 kickers
- testimonials: editorial quotes in Gaisyr 16px/700, `#f5e78d` on `#000000`
- pricing: 3 tiers with `#111111` 20px-radius Add-to-Bag buttons, `#ffffff` 100px-radius pill links, feature lists
- faq: accordion with `#f5e78d` questions and `#999999` Ash body answers
- cta: `#080808` Charcoal panel with `#ffffff` ROM Extended 48px/700 (57.6px lh) uppercase display statement and transparent `#ffffff`-outline 100px-radius pill link (12px 24px padding)
- footer: `#000000` Void band with secondary links, ROM utility labels (1.68px tracking), `#f5e78d` 1px hairline dividers

## DO / DONT
- do: use `#f5e78d` Desert Butter for headings, nav, 1px hairlines, badges, and tracked links; keep product tiles 0px radius with 0px padding and zero shadow; reserve White Filled Pill for inverted conversion links; use ROM Extended 48px/700 for 48px display statements
- dont: add gradients or soft drop shadows; replace `#f5e78d` with generic white or neon yellow; round product tiles; turn all actions into white filled pills; use button radii between 20px and 100px; set 48px campaign headings in Gaisyr
