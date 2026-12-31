# THEME: Ashton Bespoke
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Quiet-luxury serif editorial; Warm Parchment dominance, 1px Ink Stone hairlines, Burnt Wine anchor, flat borderless photography
- brand: Fictional brand, product, and English copy; never use "Ashton Bespoke", its logo, trademarks, or product names; no lorem-ipsum-only copy

## TOKENS
- light: `--color-warm-parchment: #e0ded8` (dominant canvas `>=60%` of page, section bgs, cards); `--color-ink-stone: #262626` (primary text, `1px` hairlines/borders, nav links); `--color-burnt-wine: #38141b` (footer and max one dark section, sparing); `--color-white: #ffffff` (elevated surfaces, inverted text on dark); mapped `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success` with light/dark contrast pairing
- dark: `@media (prefers-color-scheme: dark)` & `.dark`: seamless variable inversion maintaining contrast pairing
- shape: `--radius-sm: 4px; --radius-md: 4px; --radius-lg: 4px` (max `4px` anywhere; `0px` on cards/photos); `--shadow-sm: none; --shadow-md: none`; `4px` base scale (`--spacing-4` to `--spacing-60`: `4, 8, 12, 16, 20, 24, 32, 40, 48, 60px`); `--spacing-gap: 24px`; `--section-gap: 120px` (rhythm `80-120px` sections, `24-32px` text blocks); full-bleed layout, no max-width container; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: `--font-base`: Cormorant Garamond weight `500` (Google Fonts serif display); `--font-sans`: Inter (Google Fonts Basis Grotesque Pro substitute for all nav/labels/captions); `--font-body-fallback`: `system-ui`, Helvetica, Arial
- scale: `--text-body-sm: 15px` (lh `1.1`, tracking `0.32px`), `--text-subheading: 18px` (lh `1.3`), `--text-heading: 32px` (lh `1.1`, tracking `0.54px`), `--text-heading-lg: 46px` (lh `1.1`, tracking `1.01px`), `--text-display: 60px` (lh `1.1`, tracking `1.86px`); serif display `32-60px` (`24-60px` bounds, tracking `0.017em-0.031em`); body `16px` lh `1.40`, left-aligned only
- icons: Google Material Symbols/Icons only where functionally required; no decorative icons, badges, tags, inline SVGs, or local files

## COMPONENT OVERRIDES
- btn: text-only links, no fills or bg colors; `1px` solid underlines offset `1-3px` from baseline; no color change on hover (brightness/underline weight shift only)
- card: flex layout, `1px solid #262626` border, no shadow, `0px` radius, parchment or white surface
- other: flat `1px` `#262626` hairline dividers; full-bleed or edge-to-edge photos with max `1px` border, `0px` radius, no masking

## SECTIONS
- header: transparent nav over hero; tracked sans wordmark left (`18px`, tracking `0.022em`); four white text links right
- hero: `100vh` dark image/video bg; no overlay chrome, CTA, or eyebrow; single centered `60px` white serif headline (`tracking: 1.86px`, lh `1.10`)
- features: 3 cards (`1px` hairline border, `0px` radius, no shadow) on parchment/white; serif heading + short body paragraph
- how_it_works: 3 numbered editorial chapter marks (small tracked sans label) + serif heading + body text
- testimonials: 2-3 quotes (serif quote text, sans attribution); hairline dividers or parchment surface; no avatars/icons
- pricing: 3 text-only tiers with `1px` hairline borders, no filled buttons; serif tier name, serif display price, sans feature list; emphasize one tier via `1px` border or parchment/white surface shift only
- faq: `<details>`/`<summary>` or semantic accordion with hairline borders; serif question, sans answer, `aria-expanded`
- cta: centered statement block on parchment; serif headline + single underlined text link (no button fill)
- footer: full-bleed `#38141b` Burnt Wine band, white text; small sans label + short serif sign-off; secondary links in white tracked sans; no social icons, no forms

## DO / DONT
- do: keep `>=60%` of page in Warm Parchment `#e0ded8`; maintain `80-120px` section / `24-32px` block gaps; pair Cormorant Garamond display with tracked Inter UI; use `1px` `#262626` hairlines and flat full-bleed photos
- dont: use `#38141b` beyond footer + max one dark section; add shadows, gradients, radii `>4px`, photo masking, button fills/bg colors, hover color changes on links, centered/justified body copy, slab/geometric sans, or decorative badges/tags/icons
