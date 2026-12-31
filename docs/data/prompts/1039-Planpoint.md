# THEME: Planpoint (Bichromatic Signal Blue)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: crisp light bichromatic SaaS (`#fefefe` white + `#1d1d1f` ink + `#0f68ea` single Signal Blue CTA + `#ffcb00` novelty badge punctuation <=1% area); spacious density, giant pill radii, zero gradients
- brand: fictional brand/product in English; never reference "Planpoint", its logo, trademarks, or product names; realistic copy

## TOKENS
- light: `--color-ink:#1d1d1f` (primary text/icon strokes/dark btns, never pure black); `--color-white:#fefefe` (page bg/cards/dark-btn text/inputs; always `#fefefe` for near-white); `--color-mist:#f0f2f4` (subtle elevation/inactive btns/secondary cards/logo pills); `--color-fog:#e5e6e8` (hairline borders/dividers); `--color-carbon:#000000` (nav borders/max-contrast accents); `--color-slate:#333333` (muted helper text/secondary img borders); `--color-midnight:#00051a` (action fill/selected nav); `--color-signal-blue:#0f68ea` (primary CTA fill/outline, active nav, hero video frame); `--color-link-blue:#007aff` (hyperlinks/icon strokes); `--color-highlight:#ffcb00` (yellow novelty/status badge fill only); `--color-deep-navy:#000a3b` (rare dark surface for featured cards/hero blocks)
- dark: complete `.dark` + `@media (prefers-color-scheme: dark)` inverting surfaces/text while preserving bichromatic-plus-yellow palette and contrast pairing
- shape: base 4px, spacious density; max-width 1200px centered, section gap 80px, card pad 24px, `--spacing-gap:14px`; spacing `4,8,12,16,20,28,40,64,72,108,140,240`; `--radius-sm:18px` (inputs/logo pills); `--radius-md:28.8px` (cards); `--radius-lg:46.8px`; `--radius-pill:100px` (buttons/badges); `--shadow-sm`/`--shadow-md`: `rgba(0,0,0,0.06) 0px 8px 48px 0px`
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter',system-ui,-apple-system,Segoe UI,Roboto,sans-serif`; weights 400,500,600,700; OpenType `"cv11", "ss01"`
- scale: `--text-caption:14px` (ls -0.98px); `--text-body-sm:16px` (ls -1.07px); `--text-body:18px` (ls -1.17px); `--text-subheading:22px` (ls -1.32px); `--text-heading-sm:29px` (ls -1.28px); `--text-heading:43px` (ls -1.55px); `--text-heading-lg:50px` (ls -1.65px); `--text-display:72px` (ls -2.23px); `--text-display-xl:144px` (ls -3.89px); lh: body 1.50-1.60, headings 1.10-1.30, display 0.90-1.00
- icons: Google Material Symbols exclusively; blue diamond glyph in nav logo; language flag, right-arrow, chevron icons

## COMPONENT OVERRIDES
- btn: Primary Pill (`#0f68ea`, `#fefefe`, 16px Inter 600, 100px radius, 20px 22px pad, 6% soft shadow); Dark Pill (`#1d1d1f`, `#fefefe`, 100px radius, 20px 22px pad); Outline Pill (transparent, `1px solid #1d1d1f` or `#fefefe`, 100px radius, 22px pad)
- card: `#fefefe` or Mist `#f0f2f4` bg, 28.8px radius, 24px pad, optional 1px Mist/Fog border, single 6% shadow when elevated
- other: Input (`#fefefe` fill, `1px solid #e5e6e8`, 18px radius, 16px `#333333` placeholder, focus border `#0f68ea`); New Badge (`#ffcb00` fill, `#1d1d1f` 14px Inter 500, 100px radius, 2px 10px pad, <=1% screen area)

## SECTIONS
- header: fixed top `#fefefe` bar, 64-80px tall; left blue diamond glyph + fictional wordmark in Ink; center-left 16px Inter 500 nav links in Ink; right language flag, "Support", "Login" links + dark pill CTA "Free trial" with right-arrow
- hero: `#fefefe` canvas; centered 72px Inter 700 Ink headline (-2.23px tracking); 18px Ink/muted subhead; below, full-width breakout 16:9 video embed inside solid `#0f68ea` frame with white play button
- features: 3 cards (`#fefefe`/Mist, 28.8px radius, 24px pad, optional border, soft shadow) with Material Symbol, title, desc
- how_it_works: 3 steps with Signal Blue or Ink numbered circle, title, desc
- testimonials: `#fefefe`/Mist 28.8px-radius cards with quote, author, role, avatar placeholder
- pricing: 3 tiers in cards; middle tier highlighted via Signal Blue border or Mist `#f0f2f4` elevated bg
- faq: accordion with chevron icon
- cta: centered headline + subhead + primary pill button on `#fefefe` canvas, 80px+ vertical padding
- footer: `#fefefe`/Mist bg, Ink text; fictional wordmark, secondary link columns, copyright
- extra: Trust Headline (80px vertical pad, centered 43px Inter 600 Ink, -1.55px tracking, lh 1.15, 2-line trust copy adapted to fictional brand) + Logo Cloud (3-row grids of 6-7 cols, Mist `#f0f2f4` 18px-radius 14px-pad pill containers holding centered native-color logos)

## DO / DONT
- do: use `#fefefe` for near-white surfaces; strict 100px pill buttons (>=50px radius); Inter 400-700 with `"cv11","ss01"` and tight negative tracking; `#ffcb00` yellow badge <=1% screen area; single 6% shadow (`0 8px 48px rgba(0,0,0,0.06)`)
- dont: zero gradients anywhere; decorative shadows beyond the 6% shadow; additional accent hues; square/low-radius buttons (<50px); display type <600 wt or >72px without reason
