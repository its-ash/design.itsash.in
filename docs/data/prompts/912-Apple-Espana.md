# THEME: Apple España (Light-First Editorial)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: crisp light-first hardware editorial on `#f5f5f7` canvas with `#ffffff` photo cards, left-aligned `980px` column display headlines with multi-chromatic verb tints, 1px hairline separation, zero shadows
- brand: fictional brand, product name, tagline, and English copy only (convert Spanish-market patterns like `Desde 269 €` to English); never use Apple, Apple Watch, logos, or trademarks

## TOKENS
- light: `--bg-primary`/`--color-pure-canvas` `#f5f5f7`; `--bg-secondary`/`--color-paper-white` `#ffffff` (cards/hero canvas; `#fefefe` for non-card near-white); `--text-primary`/`--color-obsidian` `#1d1d1f`; `--text-secondary`/`--color-slate` `#474747`; `--color-iron-gray` `#707070`; `--color-charcoal` `#333336`; `--secondary`/`--color-mist` `#e2e2e5`; `--border-default`/`--color-fog` `#d6d6d6`; `--color-void` `#000000` (nav logo only); `--primary`/`--color-signal-blue` `#0071e3`; `--color-deep-link-blue` `#0066cc` (1px underlined links & verb tint); `--text-success`/`--border-success`/`--color-pulse-green` `#03aa49`; `--color-deep-green` `#03873a`; `--color-ultraviolet` `#8668ff`; `--text-error`/`--border-error`/`--color-ember-orange` `#ed6300`; `--color-lagoon-teal` `#00a1b3`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` on `<html>`; invert canvas to `#1d1d1f`, cards to `#2a2a2d`, text to `#f5f5f7`; keep chromatic accents (`#0071e3`, `#03aa49`, `#8668ff`, `#ed6300`, `#00a1b3`) identical; sun/moon Material Symbol toggle
- shape: `--radius-sm` `10px`, `--radius-md` `28px` (cards), `32px` (allowed), `--radius-lg` `36px`, `--radius-pill` `980px` (buttons, nav utility pills, FAQ pills); `--shadow-sm`/`--shadow-md` `none`; max-width `1440px`, content column `~980px` left-aligned (never centered); section gaps `80-120px`; card padding `28px`; `--spacing-gap` `8px` (`8-12px` element gap); spacing scale `4,8,9,10,13,14,15,18,20,24,28,32,40,80,89,160` px; `--z-dropdown` `100`, `--z-modal` `1000`, `--z-toast` `2000`
- motion: `--transition-fast` `150ms ease`, `--transition-normal` `250ms ease`, `--ease-standard` `cubic-bezier(0.4, 0, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: Google Font `Inter` via `--font-base` (`'Inter', system-ui, sans-serif`); display weight `600` (never >`600`), body `400`, links/buttons `600`
- scale: `--text-caption` `12px` (lh `1.33`, ls `-0.036px`), `--text-body-sm` `14px` (lh `1.43`, ls `-0.14px`), `--text-body` `17px` (lh `1.47`, ls `-0.272px`; singular `14-20px` bound), `--text-subheading` `21px` (lh `1.33`, ls `0.231px`), `--text-heading-sm` `28px` (lh `1.14`, ls `-0.252px`), `--text-heading` `39px` (lh `1.07`, ls `-0.351px`), `--text-heading-lg` `64px` (lh `1.06`, ls `-0.96px`), `--text-display` `96px` (lh `1.04`, ls `-1.824px`)
- icons: Google Material Symbols (`rounded` variant) for search, bag, plus, accordion chevrons, check marks, sun/moon toggle

## COMPONENT OVERRIDES
- btn: Primary Action `980px` pill, `#0071e3` fill, `#ffffff` `17px/600` ls `-0.022em`, padding `11px 20px`, no border/shadow; Neutral Pill identical geometry with `#e2e2e5` fill, `#333336` text
- card: `#ffffff`, `28px` radius, `28px` padding, 1px hairline `#1d1d1f` (subtle/often absent), hover `translateY(-2px)`
- other: Pill Disclosure Item (`980px` radius, transparent, 1px `#d6d6d6` border, `+` left, `14px/400` label); links `#0066cc` with 1px underline

## SECTIONS
- header: Utility Bar (`#f5f5f7` full-width band above nav, single-line `12px/400` centered text, inline `#0066cc` link) + Sticky Top Nav (`#ffffff` fill, 1px bottom `#d6d6d6`, `#000000` logo left, `12px/400` `#1d1d1f` nav links, right search/bag `980px` pills on `#f5f5f7`, theme toggle)
- hero: `#ffffff` canvas; centered product photo (up to `1200px`); below: kicker (brand glyph + product name, `12px/600` uppercase tight tracking `#1d1d1f`), left-aligned `64-96px/600` headline in `980px` column with 1-2 verbs tinted (`#03aa49`, `#0066cc`, `#8668ff`, `#ed6300`, or `#00a1b3`); Price + Action Stack (`14px/400` price left + Primary Action Button, `8px` gap)
- features: 3 large `#ffffff` cards (`28px` radius) on `#f5f5f7`; full-bleed photo; `17px/400` `#1d1d1f` caption anchored right edge in narrow column
- how_it_works: 3 steps; full-bleed band alternating `#ffffff`/`#f5f5f7`; `44px/600` tabular numeral, `28px/600` title, `17px/400` body
- testimonials: 3 cards on `#f5f5f7`; `21px/400` quote, `14px/600` author; zero shadows
- pricing: 3 tiers; `28px` radius cards, 1px hairlines; featured tier `#0071e3` pill CTA, others `#e2e2e5` neutral pill
- faq: Pill Disclosure Items (`980px` radius, 1px `#d6d6d6` border, `+` left, `14px/400`), CSS `max-height` transition with `aria-expanded`
- cta: full-bleed band, left-aligned display headline with tinted verb + Primary Action Button
- footer: `#f5f5f7`, 4-column link grid, `12px/400` labels, hairline top border, secondary links only

## DO / DONT
- do: left-align headlines and price+CTA clusters inside `980px` column; restrict radii to `10, 28, 32, 36, 980px`; use hairlines & surface contrast only
- dont: no box-shadows, glows, or gradients on text/buttons/cards; no centering display type or price+CTA cluster; no using green/violet/orange/teal as backgrounds, buttons, or large fills (word tints only); no display weight >`600`; no body copy outside `14-20px` (keep singular `17px`); no browser-default blue links; if a visual requires extra markup, ask before adding HTML
