# THEME: Idle Finance-Inspired Deep-Ocean DeFi Terminal
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: deep-ocean DeFi yield terminal; abyss navy canvas, upper-left radial blue horizon bloom, spectral cyan outlines, pill interactive controls, flat carbon-bordered cards
- brand: invent fictional brand, product, and English copy; never use "Idle Finance", its logo, trademarks, or product names

## TOKENS
- light: NONE for surfaces (light surfaces and white card backgrounds forbidden); `.dark` / `@media (prefers-color-scheme:dark)` + `localStorage` + visible toggle (`aria-pressed`/`aria-label`) wired per architecture rules keeping dark ocean contrast pairing
- dark: `--bg-primary:#17202e` (Abyss Navy); `--bg-secondary:#202a3e` (Tide Card); `--primary:#6ae4ff` (Spectral Cyan); `--secondary` + semantic `--text-primary:#ffffff` (Bone White); `--text-secondary:#cdd0d6` (Fog Gray); `--border-default:#000000` (Carbon Black hairline); `--text-success`, `--text-error`, `--border-error`, `--border-success`; `--color-horizon-glow:radial-gradient(circle,rgb(8,33,143) 40%,rgb(41,138,203) 100%)` (hero bloom only); `--color-yield-gradient:linear-gradient(73.6deg,rgb(52,237,179) 2.11%,rgb(0,209,255))`
- shape: `--radius-sm:4px`; `--radius-md:8px`; `--radius-lg:15px` (cards/tiles); `--radius-pill:80px` (buttons, tabs, chain badges, TVL pills); `--spacing-gap:16px`; max-width 1200px, section gaps 80px, card pad 24px (20-24px), element gap 16px; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; Tailwind `@layer`/`@apply` mapped to vars + BEM

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Open Sans',sans-serif` (weights 400/600/700, primary); `'Source Sans Pro',sans-serif` (weights 400/500/600/700, tabular micro-data only; never mix both fonts on the same line)
- scale: hero headline `100px` Open Sans 700 `#ffffff` `lh ~1.2` `ls -0.0360em` (headlines 56-100px w700 `-0.0360em` tracking); APY `36px` w700; stat block `56-100px` w700; card name `20px` w600; body/nav/tabs/labels `14px`; micro-labels/badges/TVL pills `12px`
- icons: Google Material Symbols/Icons (arrows, chevrons, chain/protocol/status glyphs); no inline SVGs or local files

## COMPONENT OVERRIDES
- btn: Pill Action Filled (`80px` radius, `#ffffff` fill, `#000000` text, 14px Open Sans 600, `12px 20px` pad); Ghost Link (transparent, `8px` radius, `1px solid #6ae4ff`, 14px `#6ae4ff` text + trailing arrow glyph); always pair filled buttons w/ ghost Spectral Cyan links
- card: Yield Card (`#202a3e` bg, `1px solid #000000`, `15px` radius, `20-24px` pad, zero shadow): top row circular protocol icon + 20px Open Sans 600 `#ffffff` name + 12px `#cdd0d6` category; middle 12px muted "Up to" above 36px Open Sans 700 `#ffffff` APY; bottom `80px`-radius TVL pill (12px Source Sans Pro) + circular chain badge (`#6ae4ff` stroke) + chevron; Protocol Logo Tile (`#202a3e` bg, `15px` radius, centered ~24px-high logo, `40-60px` vertical pad, 3-up->2-up grid, no text labels)
- other: Chain Badge (`80px` radius circle/capsule, `#6ae4ff` stroke, transparent or `#202a3e` fill, 12px `#6ae4ff` label); Tab Pill ecosystem filter (1 active: `#ffffff` fill, `#000000` text, `80px` radius, `12px 20px` pad, Open Sans 600; inactive: transparent, `#cdd0d6` text, 14px Open Sans 400); Stat Block (unwrapped centered `56-100px` Open Sans 700 `#ffffff` number + `14px` `#cdd0d6` label)

## SECTIONS
- header: Top Announcement Bar (full-width strip slightly lighter than `#17202e`, centered 14px Open Sans 400 `#cdd0d6`, `#6ae4ff` links underline on hover) + transparent nav (`64-80px` height, no border, left white mark+wordmark, centered 14px Open Sans 400 `#ffffff` links, right pill action button)
- hero: upper-left `--color-horizon-glow` radial bloom over `#17202e`; centered `100px` headline w/ single word in `#6ae4ff`; 3-col Yield Card row below as data dashboard
- features: 3 Yield Card-style cards in a row
- how_it_works: 3 steps w/ icons, headings, descriptions
- testimonials: quote cards w/ attribution
- pricing: 3 tiers w/ feature lists & CTAs
- faq: accordion Q&A
- cta: centered headline + filled pill & ghost cyan link pair
- footer: secondary links, logo, Trust Strip bottom band (`#cdd0d6` 14px labels above 40-60% opacity white partner logos; right-aligned Open Sans 600 `#ffffff` TVL/yield figures)

## DO / DONT
- do: `80px` pill radius on buttons/tabs/chain badges/TVL pills; `#202a3e` cards w/ `1px solid #000000` and zero shadows; reserve `#6ae4ff` for hero highlight word, outlined borders, functional icons, and announcement links; 56-100px Open Sans 700 `-0.0360em` headlines; pair filled buttons w/ ghost cyan links; 80px section gaps
- dont: no new accent hues; no card shadows/glows/blur; never mix Open Sans and Source Sans Pro on one line; no square/4px radii on primary buttons; no dark text on dark canvas; never fill large areas w/ cyan; no light theme surfaces or white card backgrounds
