# THEME: AXEL ARIGATO
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Sparse Scandinavian gallery minimalism; stark white/near-black editorial grid, 0px geometry, butter-yellow service bands, transparent spacing-defined controls
- brand: Fictional brand, products, and English copy only; never use "AXEL ARIGATO", its logo, trademarks, or product names

## TOKENS
- light: `--color-gallery-white:#ffffff` (`--bg-primary` gallery canvas; `#fefefe` for secondary near-white); `--color-studio-gray:#f3f3f3` (`--bg-secondary`, search input fill); `--color-ink-black:#000000` (`--primary`); `--color-near-black:#090909` (`--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-error`, `--border-success`); `--color-rule-gray:#e9e9e9` (`--border-default`); `--color-inactive-gray:#aaaaaa`; `--color-butter-ticket:#faedbc` (`--secondary`, footer and service bands, paired with black text); search input border `#6b7280`
- dark: Dark overrides under `@media (prefers-color-scheme: dark)` and `.dark` pairing dark surfaces with light text; keep black text on `#faedbc` butter-ticket bands
- shape: `--radius-sm/md/lg:0px` (all cards/images/buttons/inputs `0px`; `9999px` restricted to floating chat launcher only); `--shadow-sm/md:none` (zero shadows on headers/images/cards/inputs/footer); 1px solid `#e9e9e9` structural dividers and image-grid boundaries; `--spacing-gap:16px` (increments `4,8,12,20,24,32,40` px); multi-column campaign grid gap `20px`; footer group gap `32px`, list separation `40px`
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:ease`; `--z-dropdown:100`; `--z-modal:1000`; `--z-toast:2000`

## TYPOGRAPHY & ICONS
- fonts: `--font-base` / `--font-helveticanowvar`: Google Font `Inter` (weights 400, 500 mapped to 470/520) with `Helvetica Neue, Arial, sans-serif` fallback
- scale: Navigation, utility links, discovery labels `13px`, weight 520 (Inter 500), `0px` tracking; search input `13px`/520, line-height `24.05px`; interface text max `13px`
- icons: Google Material Symbols/Icons; floating chat launcher uses black monochrome chat icon

## COMPONENT OVERRIDES
- btn: Transparent, `0px` radius, no filled black/colored/gradient buttons for public navigation; spacing defines hit areas
- card: `0px` radius, no rounded cards, no shadows, 1px `#e9e9e9` rules and `#f3f3f3` studio gray image surfaces
- other: Search input (`#f3f3f3` bg, `#090909` text, 1px solid `#6b7280` border, padding `8px 12px 8px 16px`, `0px` radius, `13px`/520, `24.05px` line-height); floating chat launcher (`#ffffff` surface, black monochrome chat icon, `9999px` radius, no banner)

## SECTIONS
- header: Minimal gallery header on `#ffffff` with 1px `#e9e9e9` divider and optional `#faedbc` Butter Ticket delivery announcement strip above
- hero: Full-bleed square-cornered editorial image module on `#ffffff`, location/campaign label above, `13px` w520 discovery link beneath
- features: 3 cards (`0px` radius, shadowless, `#f3f3f3` image surfaces)
- how_it_works: 3 editorial steps
- testimonials: Clean ruled editorial quotes
- pricing: 3 tiers (`0px` radius, shadowless)
- faq: Ruled FAQ list
- cta: Final CTA with transparent spaced discovery link
- footer: `#faedbc` Butter Ticket band with black text, secondary links, `32px` group gaps, `40px` list separation, no cards or elevation

## DO / DONT
- do: `#ffffff` default gallery canvas, `#faedbc` reserved for footer/service bands; `13px` w520 `0px` tracking for nav/utility/discovery labels; transparent `0px` controls; 1px `#e9e9e9` dividers and grid boundaries; square-cornered editorial images with `20px` multi-column gaps; `9999px` radius for floating chat launcher only
- dont: no 4/8/12px rounded cards; no filled black/colored/gradient buttons for public nav; no `#aaaaaa` body copy; no UI type larger than `13px`; no box shadows on headers/images/inputs/footer; no vivid accents besides `#faedbc`; no rounded image masks, soft overlays, or gradients over photography
