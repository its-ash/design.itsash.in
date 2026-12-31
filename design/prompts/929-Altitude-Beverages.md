# THEME: Altitude Beverages
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: monochrome editorial beverage packaging; 800-weight mega display vs 200-weight editorial serif contrast, zero UI shadows or chrome color, full-bleed dark-to-light gradient reset band, color strictly confined to saturated product photography
- brand: invent fictional beverage brand, product names, and English copy; never use "Altitude Beverages", its logo, trademarks, or product names

## TOKENS
- light: `--bg-primary:#fafafa` (Canvas White; `#fefefe` only where near-white needed, never `#ffffff` page bg); `--bg-secondary:#d9d9d9` (Warm Ash pill/card surface); `--border-default:#cdcdce` (Mid Gray); `--text-primary:#07060b` (Ink Black); `--text-secondary:#000000` (Pure Black); micro-contrast `--color-glacial-mist:#ddfcff`; dark gradient section base `--color-dark-gradient:#0c0c14` (full-bleed `#06050a` to `#f5f6f1`)
- dark: dark tokens under `.dark` and `@media (prefers-color-scheme: dark)` preserving high-contrast monochrome pairing
- shape: base `4px`; scale 4,8,12,16,20,24,28,36,48,56,64 px; max-width 1440px (content centered ~1200px), section gap 36-80px, card pad 16-24px, element gap 8-16px; radius `100px` (nav pill, buttons, circular icon btns), `44px` (product cards, floating cards, inputs); **zero shadows anywhere** (depth via `#fafafa`->`#d9d9d9` surface steps and gradients only)
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `HelveticaNowDisplay` (substitute `Inter Tight`, `Archivo Black`, or `Manrope` ExtraBold 800); `EditorialNew` (substitute `PP Editorial New`, `Cormorant Garamond` Light, or `Playfair Display` 200); `DepartureMono` (substitute `JetBrains Mono`, `IBM Plex Mono`, or `Space Mono` 400); `ui-sans-serif` fallback (16px/400 lh 1.50); bind `--font-base` via Google Fonts
- scale: `--text-caption:11px` (lh 1.79, ls -0.78px / -0.071em uppercase); `--text-body:16px` (lh 1.5, ls -1.14px); `--text-subheading:18px` (lh 1.43, ls -0.9px); `--text-heading-sm:40px` (lh 1.06, ls -1px); `--text-heading:60px` (lh 1.06, ls -1.5px); `--text-display:160px` (HelveticaNowDisplay 800, lh 0.90, ls -0.05em / -8px); EditorialNew 200 at 40-60px (lh 1.06, ls -0.025em, never <14px); HelveticaNowDisplay never used for body
- icons: minimal monogram marks and Google Material Symbols only; no UI illustrations or decorative UI icons

## COMPONENT OVERRIDES
- btn: Pill Text Button `100px` radius, `#fafafa` bg, 1px `#cdcdce` border, `17px 20px` pad, DepartureMono 11-12px uppercase `-0.071em` ls `#07060b`; Circular Icon Button `40-44px` circle (`100px` radius), `#d9d9d9` bg, minimal monogram
- card: Product Feature Card `44px` radius, full-bleed saturated product photography (orange/warm red/amber gradient wraps, floating garnishes), overlapping bottom-right Floating Product Card (`44px` radius, `#d9d9d9` or photo fill, EditorialNew product name + DepartureMono 11px uppercase category); no shadows
- other: Monospace Label Tag DepartureMono 11-12px uppercase `-0.071em` `#07060b` (no bg/border); Hairline Divider 1px `#cdcdce` (rare; prefer whitespace)

## SECTIONS
- header: top-left wordmark (HelveticaNowDisplay 18px/500); floating centered Pill Nav Bar (`100px` radius, `#d9d9d9` bg, no blur/border, 4 DepartureMono 11-12px uppercase links `SHOP, ABOUT, FIND US, CART (0)` `#07060b`); top-right 40px `#d9d9d9` circular monogram button + theme toggle
- hero: `#fafafa` canvas; 1-2 line 160px HelveticaNowDisplay 800 headline -> 1 sentence EditorialNew 200 subtext -> 1 Pill Text Button
- features: 3 Product Feature Cards (`44px` radius, full-bleed product photography + overlapping Floating Product Cards); no sidebars or dense grids
- how_it_works: 3 steps with monospace label tag, EditorialNew heading, short body copy
- testimonials: EditorialNew 200 pull-quotes with DepartureMono author attribution
- pricing: 3 tiers with pill buttons, monospace labels, hairline dividers
- faq: keyboard-accessible accordion with hairline dividers
- cta: massive display headline + single pill button on `#fafafa`
- footer: minimal monochrome secondary links in DepartureMono, no heavy chrome
- extra: Dark Gradient Section full-width atmospheric tonal reset (`linear-gradient` `#06050a` to `#f5f6f1` top-to-bottom) with faint centered fictional watermark wordmark and no other UI

## DO / DONT
- do: 160px HelveticaNowDisplay 800 vs 40-60px EditorialNew 200 contrast; monochrome `#fafafa`/`#d9d9d9`/`#07060b`/`#cdcdce` UI chrome; 100px pill nav/buttons and 44px cards/inputs; DepartureMono uppercase 11-12px `-0.071em` for all nav/buttons/meta; saturated photography as sole color source; 36-80px section gaps
- dont: any shadow on any component; card radius <44px or button radius <100px; HelveticaNowDisplay for body (<60px); color on buttons/badges/interactive chrome; chromatic band breaking light/dark alternation; headline line-height >1.06; UI illustrations or decorative icons
