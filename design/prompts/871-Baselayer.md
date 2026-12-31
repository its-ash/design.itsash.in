# THEME: Baselayer
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: electric ledger in midnight; institutional document opened onto a luminous risk-analysis console
- brand: fictional brand, product, and English copy; never use real brand name, logo, trademarks, or product names

## TOKENS
- light: `--color-ledger-navy: linear-gradient(90deg, #09234f 0%, #384ce3 100%)`; `--color-registry-blue: #384ce3` (`--primary`); `--color-network-teal: #1888a2` (`--secondary`, `--text-success`, `--border-success`); `--color-paper-white: #fefefe` (`--bg-primary`); `--color-ink-black: #000000` (`--text-primary`); `--color-carbon: #121012`; `--color-mint-paper: #eff5f0` (`--bg-secondary`); `--color-sky-paper: #c4f0ff`; `--color-rule-gray: #e5e5e5` (`--border-default`); `--color-steel-rule: #ced3dc`; `--color-quiet-gray: #595959` (`--text-secondary`); `--text-error: #d32f2f`; `--border-error: #d32f2f`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` class (`localStorage` persisted); inverted contrast pairings (light bg pairs with dark text; dark bg pairs with light text) without HTML restructuring
- shape: base 4px; scale `4,8,12,16,20,24,28,32,36,40,48,52,64,80,96,164`; max-width 1312px; section gap 32px; card pad 20px; `--spacing-gap: 12px`; `--radius-sm/md/lg: 4px` (cards 0px; links/buttons/nav 4px); `--shadow-sm/md: none` (depth via 1px borders, opposing surfaces, grid overlays); `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`
- motion: `--transition-fast: 150ms ease`; `--transition-normal: 250ms ease`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Cormorant Garamond', serif` (Season VF sub); `--font-base: 'DM Sans', sans-serif` (Uncut Sans sub); `--font-mono: 'IBM Plex Mono', monospace` (Modern Era Mono sub)
- scale: `--text-eyebrow`: Mono 500 12px/1.15 0px; `--text-nav`: Sans 500 15px/0.8 (12px) 0px; `--text-body`: Sans 400 16px/1.5 0px; `--text-mono-action`: Mono 500 16px/1.15 0px; `--text-body-large`: Sans 400 20px/1.4 -0.18px; `--text-panel-heading`: Sans 500 24px/1.35 -0.24px; `--text-section-heading`: Display 515 48px/1.1 -0.24px; `--text-hero-display`: Display 515 72px/1.02 (73.44px) -0.36px
- icons: Google Material Symbols only; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: 4px radius; hero conversion control uses Ledger Navy fill with Paper White Mono 16px/500 uppercase text
- card: 0px radius, 20px pad, no box shadow, 1px Steel Rule (`#ced3dc`) or Rule Gray (`#e5e5e5`) border; Capability Surface Link styling for large linked panels
- other: Metric Tile (Mint Paper `#eff5f0` or Paper White `#fefefe`, 20px pad, 0px radius, 1px Rule Gray division); Underlined Mono Text Link for FAQ toggles

## SECTIONS
- header: Dark Desktop Header (80px Ledger Navy bar, Paper White logo/nav, 1px reduced-opacity Paper White divider, Sans 15px/500 at 12px lh) + Light Sticky Header (80px Paper White bar, Ink Black nav, Registry Blue logo, 1px Rule Gray bottom rule)
- hero: centered Ledger Navy field with data-grid backdrop (low-contrast Registry Blue cross-grid, thin vertical boundary rules, isolated Paper White plus signs, flat no shadow); Paper White Display 72px/515 headline (73.44px lh, -0.36px track); 20px gap to 4px-radius Ledger Navy conversion button; overlapping Registry Blue verification console at lower edge
- features: 3 cards (API Registry Card Trio): 1 Carbon (`#121012`) card with Paper White text + 2 Paper White cards with Ink Black text; 1px Steel Rule borders, 0px radius, 20px pad, 12px gap
- how_it_works: 3 steps with numbered Mono labels, Sans copy, 1px Rule Gray dividers
- testimonials: Customer Story Mosaic; square/rectangular 0px-radius cells; Paper White quote cells, photographic portrait crops, Mint Paper brand cells, Ink Black logo cells; 1px Rule Gray divisions, 20px copy-cell pad
- pricing: 3 Metric Tile tiers (Mint Paper or Paper White, 20px pad, 0px radius, 1px Rule Gray division); uppercase Mono 12px/500 metric labels, large Display values in Ink Black
- faq: accordion with Underlined Mono Text Link toggles and 1px Rule Gray dividers
- cta: centered Display statement over Ledger Navy with conversion button
- footer: dark nav shell with secondary links, 1px reduced-opacity Paper White divider, Sans 15px/500 nav labels
- extra: Customer Logo Rail: full-width Paper White field, Ink Black partner marks in one horizontal row, 1px Rule Gray lines, no rounded containers

## DO / DONT
- do: keep 0px radius on cards/tiles/mosaic cells and 4px on links/buttons/nav; use 1px borders, opposing surfaces, and grid overlays for depth; in edit mode work strictly within existing DOM/classes and ask before adding markup or JS helpers
- dont: add box shadows; round logo rail or mosaic cells; use inline SVGs or local icons; reference real brand trademarks
