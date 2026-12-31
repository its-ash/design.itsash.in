# THEME: Bécane
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: stark Swiss-industrial flat editorial; full-bleed canvas, 0px geometry, 0.5px hairlines, generous negative space, single red accent surface
- brand: invent fictional brand name, product, and English copy; never use real "Bécane" name, logo, trademarks, or product names

## TOKENS
- light: bg-primary `#f6f6f6` (never pure white; `#fefefe` only where near-white needed); bg-secondary/surface `#ffffff`; border-default/divider `#e6e6e6`; text-primary `#0a0a0a`; text-secondary/muted `#b2b2b2`; accent surface `#ff0000` (single accent surface per viewport, never a button/CTA)
- dark: define matching inverted tokens under `@media (prefers-color-scheme: dark)` and `.dark` preserving light-on-dark contrast pairing
- shape: spacing tokens `7, 8, 9, 10, 20, 100px`; radius `0px` on all cards, buttons, images, and interactive elements; shadows `none` (0.5px solid `#e6e6e6` hairline borders instead); max-width `none` (full-bleed); section gap `100px`; card padding `10px`; element gap `8-10px`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; smooth transitions on state changes respecting `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts geometric sans-serif (`Eurostile`, `Helvetica Neue`, `Arial` fallback) bound to `--font-base`
- scale: label `8px` uppercase (`0.04em` tracking, line-height `1.1-1.2`); display wordmark `30px` bold uppercase (`0.04em` tracking, line-height `1.0`); body copy strictly `12px-30px`
- icons: Google Material Symbols/Icons only; no raw inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: ghost buttons only; transparent fill, `0px` radius, no hover background fill change, no chromatic CTA
- card: `0px` radius, `0.5px solid #e6e6e6` hairline borders, `10px` padding, no box-shadows
- other: imagery `0px` radius, no `clip-path`, no card chrome, edge-to-edge where applicable

## SECTIONS
- header: clean minimal top bar with theme toggle (`aria-pressed`, `aria-label`, `localStorage` + `prefers-color-scheme`)
- hero: left-aligned on `#f6f6f6` canvas; `8px` uppercase meta line above oversized `30px` bold uppercase wordmark; no underlines or accent bars
- features: 3 cards with `0px` radius, `0.5px` hairline borders, no shadows
- how_it_works: 3 steps
- testimonials: quotes with attribution
- pricing: 3 tiers with feature lists
- faq: accessible accordion
- cta: single strong call (ghost button, never `#ff0000` fill)
- footer: secondary links; stacked `8px` uppercase labels; email link receives identical styling to policy links (no hierarchy)

## DO / DONT
- do: enforce `0px` radius globally; separate sections by `100px` and `0.5px` `#e6e6e6` hairlines; reserve `#ff0000` for one non-CTA accent surface per viewport; keep body copy `12-30px`
- dont: no box-shadows anywhere; no chromatic CTA or hover bg fill on buttons; no underlines or accent bars in hero; no `clip-path` or frame chrome on images; no typographic hierarchy among footer links
