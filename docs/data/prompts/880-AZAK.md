# THEME: AZAK
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: dark, technical, dossier-like expedition-vehicle aesthetic; full-bleed vertical narrative, sparse dominant field photography & muted 3D renders, flat shadowless layers separated by surface changes and 1px hairline rules, strict 0px corners everywhere
- brand: invent fictional brand name, product name, and English copy; forbid "AZAK", logo, trademarks, or real product names; use placeholder URLs (`https://placehold.co/...`) for all photography and renders

## TOKENS
- light: `--color-ultra-light-azak-grey: #f8f7f3` (Level 2 pale product stage, editorial light canvas, reversed text, nav text, feature-tile text, fine underlines; use `#fefefe` instead of `#ffffff` where white/near-white needed); `--color-dark-azak-black: #121211` (dark text on pale product stage); semantic `--primary`, `--secondary`, `--bg-*`, `--text-*`, `--border-*` contrast-paired
- dark: `@media (prefers-color-scheme: dark)` and `.dark` mandatory; `--color-dark-azak-black: #121211` (Level 0 primary page field, dark section surface, hero veil, footer base); `--color-terrain-slate: #3a4a49` (Level 1 contained product-render backdrop); `--color-ultra-light-azak-grey: #f8f7f3` (light text & 1px rules on dark); `--color-medium-azak-grey: #85837e` (secondary copy, inactive feature labels, metadata, legal text on `#121211` only)
- shape: base 6px; scale `--spacing-6: 6px`, `--spacing-18: 18px`, `--spacing-36: 36px`, `--spacing-72: 72px`, `--spacing-144: 144px`; section gap 144px (72px tighter dark-section spacing), card padding 18px, element gap 4px (`--spacing-gap`); radii `--radius-sm: 0px`, `--radius-md: 0px`, `--radius-lg: 0px` (0px corners on all buttons, tiles, image frames, tags, nav controls); `--shadow-sm`, `--shadow-md` flat elevation (no box shadows); `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: `--font-ft-aktual` (FT Aktual via Google Fonts substitute / `Arial, Helvetica Neue, sans-serif` fallback, weights 300, 400, 500) bound to `--font-base`
- scale: `--text-microcopy`: 400 / 10px / 1.3; `--text-caption`: 400 / 14px / 1.3; `--text-body`: 400 / 16px / 1.4 (22.4px); `--text-feature-tile`: 400 / 16px / 1.2; `--text-body-strong`: 500 / 16px / 1.4; `--text-product-support`: 300 / 20px / 3.33; `--text-section-intro`: 300 / 30px / 1.1; `--text-display`: 300 / 45px / 1.0 (45px); `--text-product-code`: 300 / 68px / 1.0 (68px)
- icons: visible interface iconography effectively absent; where needed (quote marks, loading/modal/social) use Google Material Symbols/Icons only; forbid raw inline SVGs and local icon files

## COMPONENT OVERRIDES
- btn: 0px radius; Underlined Exploration Link (`#f8f7f3` text on `#121211`, no fill, 0px radius, 1px `#f8f7f3` bottom rule, 3px vertical gap between text and underline)
- card: 0px radius, flat/no shadows; Feature Selector Tile (transparent bg, 0px radius, 18px L/R/T padding, 0px bottom padding, 1px `#f8f7f3` top border, active `#f8f7f3`, inactive `#85837e`, Feature Tile Copy Stack: 16px weight 400 title + 8px gap + supporting line, left-aligned, no icon containers or colored fills)
- other: Product Series Marker (oversized `#121211` weight 300 68px/68px product identifier + 20px weight 300 status text on sparse `#f8f7f3` surface)

## SECTIONS
- header: persistent transparent top bar over dark hero (`#121211` field), `#f8f7f3` wordmark, 16px/22.4px weight 400 unboxed nav links with 18px horizontal spacing & 4-17px local gaps; theme toggle
- hero: full-bleed darkened expedition/vehicle photo beneath `#121211` veil; lower-left `#f8f7f3` 45px/45px weight 300 headline + nearby Underlined Exploration Link (not filled)
- features: Black Editorial Feature Section (`#121211` full-width, `#f8f7f3` 45px/45px weight 300 heading upper-left, 16px/22.4px weight 400 copy upper-right, intentionally empty center field) + 3 Feature Selector Tiles (layout also accommodates 6-col bottom selector row)
- how_it_works: 3-step horizontal row on `#121211`; `#85837e` microcopy step number, `#f8f7f3` 16px/400 title, `#85837e` 16px/400 description; separated by 1px `#f8f7f3` rules or generous spacing; no cards/shadows
- testimonials: on `#121211`; `#f8f7f3` weight 300 20px or 30px quote, `#85837e` 16px/400 attribution; no cards, no rounded avatars
- pricing: on `#f8f7f3` pale stage; 3 columns separated by 1px `#121211` vertical rules (no cards/shadows); `#121211` 16px/500 tier name, `#121211` 45px/300 price, `#85837e` 16px/400 features, Underlined Exploration Link CTA; recommended tier marked with 1px `#121211` top rule or subtle emphasis (no filled badges)
- faq: on `#121211`; `#f8f7f3` 16px/400 questions, `#85837e` 16px/400 answers; `<details>`/`<summary>` or minimal toggle; 1px low-opacity `#f8f7f3` or `#85837e` hairline dividers; no cards
- cta: full-width `#121211` band, 144px vertical padding; `#f8f7f3` 45px/300 statement left, Underlined Exploration Link right
- footer: Minimal Legal Footer on `#121211`, 68px top / 30px bottom padding; `#85837e` legal/secondary links, `#f8f7f3` only for priority nav; no social icons beyond Material Symbols if needed
- extra: Split Product Introduction (equal halves: `#3a4a49` render field left + `#f8f7f3` generous empty text field right with `#121211` 30px/300 statement, `#85837e` supporting phrase, and Product Series Marker 68px/300 code)

## DO / DONT
- do: `#121211` dominant field & `#f8f7f3` for text, pale product stages, and hairline rules; FT Aktual 300 at 45px/45px for principal statements & 16px/22.4px 400 for nav/copy; 0px radius on all controls/tiles/frames/tags; Feature Selector Tiles with 18px L/R/T padding, 0px B padding, 1px `#f8f7f3` top border; 144px major vertical section padding & 72px dark-section spacing; `#85837e` only for secondary content on `#121211`
- dont: no saturated accents, gradients, or colored button fills; no bold display headings (keep weight 300); no rounding beyond 0px anywhere; don't turn Underlined Exploration Link into filled `#f8f7f3` button; no raised cards or shadowed panels; don't use `#85837e` for primary headings/nav or small text on `#f8f7f3`; don't fill open center of dark editorial sections with extra cards, stats, or ornamental graphics
