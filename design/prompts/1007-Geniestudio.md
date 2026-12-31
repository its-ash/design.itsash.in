# THEME: Geniestudio
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Soft-clay playful SaaS showroom; pale `#ebf5ff` sky canvas shifting to `#fafdff` bone-white shadowless cards, mid-weight `500` typography, pastel washes, and isolated 3D toy-like clay illustrations floating in canvas.
- brand: Invent fictional brand, product, and English copy; never use "Geniestudio", its logo, trademarks, or product names; strict BEM naming convention throughout.

## TOKENS
- light: `--color-sky-tint`: `#ebf5ff` (page canvas `--bg-primary`, never pure white); `--color-bone-white`: `#fafdff` (cards `--bg-secondary`); `--color-paper-white`: `#ffffff` (elevated overlays/modals only); `--color-mist-gray`: `#f6f7f8`; `--color-ink`: `#0a0d12` (`--text-primary`, never `#000000` body); `--color-charcoal`: `#181d27` (filled CTA bg); `--color-graphite`: `#535862` (`--text-secondary`); `--color-fog`: `#93979f`; `--color-slate-shadow`: `#3b3d41`; `--color-iris-blue`: `linear-gradient(rgb(71,157,255) 11.43%, rgb(0,105,224) 78.2%)` (`3px` accent borders only; `#0069e0` accent border/inline highlight text); `--color-sky-blue`: `#0099ff`; `--color-lavender-wash`: `#f1e6ff`; `--color-mint-wash`: `#d3f6e3`; `--color-powder-blue`: `#cce7ff`; `--color-solar-gradient`: `linear-gradient(rgb(255,249,224) 0%, rgb(255,236,163) 100%)` (plus `#fff2be` tile); `--color-violet-gradient`: `linear-gradient(rgb(244,235,255) 0%, rgb(228,204,255) 100%)`; `--color-aqua-gradient`: `linear-gradient(rgb(229,246,255) 0%, rgb(194,233,255) 100%)`; `--color-peach-gradient`: `linear-gradient(rgb(255,242,235) 0%, rgb(255,209,184) 100%)`; map `--primary`, `--secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`.
- dark: `@media (prefers-color-scheme: dark)` + `.dark`; seamless bg/text variable switch maintaining contrast pairing.
- shape: max-width `1200px` centered; section gap `80-120px`; element gap `24-40px`; spacing `--spacing-8` through `--spacing-160` (`8px` base scale), `--spacing-gap`; radius `--radius-sm: 16px`, `--radius-md: 24px`, `--radius-lg: 32px` (all content cards), `--radius-pill: 9999px` (all pills/tags); `--shadow-sm`, `--shadow-md`, `--shadow-lg: rgba(4,69,144,0.08) 0px 14px 20px 4px`, `--shadow-subtle: rgba(10,13,18,0.8) 0px 1px 2px 0px, 0 0 0 1px #0a0d12` (content cards carry zero box-shadow).
- motion: continuous marquee scroll using custom `linear()` timing function; FAQ accordion `grid-template-rows` transition `0.65s ease`; scroll reveals `cubic-bezier(0.16, 1, 0.3, 1)`; durations `0.3-0.65s`; `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts: `Inter` bound to `--font-base`, `--font-aeonik` (wt `500` only for display/headings), and `--font-geist` (wt `500`/`600` for body/UI).
- scale: `--text-caption: 10px`, `--text-body-sm: 14px`, `--text-body: 16px`, `--text-body-lg: 18px`, `--text-subheading: 20px`, `--text-heading-sm: 24px`, `--text-heading: 32px`, `--text-heading-lg: 48px` (tracking `-0.96px`), `--text-display: 72px`, `--text-hero: 148px` (tracking `-2.96px`); heading tracking `-0.02em`, body tracking `-0.01em`.
- icons: Google Material Symbols/Icons only; no inline SVGs or local icons.

## COMPONENT OVERRIDES
- btn: Primary CTA (`#181d27` bg, `#ffffff` text, `32px` or `9999px` radius, `12px 32px` pad, Geist `16px` wt 500, tracking `-0.01em`, `--shadow-subtle` ring); Secondary CTA (`#181d27` fill, `16px` radius, `8px 16px` pad, Geist `14px` wt 500); `.btn-danger` distinct in both themes.
- card: Feature Card (`#fafdff` bg, `32px` radius, `40px` pad, no border, no shadow); Pastel Category Tile (solid `#f1e6ff`, `#d3f6e3`, `#cce7ff`, `#fff2be`, `32px` radius, `40px` pad, no border); Testimonial Card (`#fafdff`, `32px` radius, `40px` pad, pull-quote Geist `18px` `#535862`, divider, avatar + name Geist `16px` wt 500 `#0a0d12` + role Geist `14px` `#93979f` + brand logo right).
- other: 3D Clay Illustrations (soft rounded pastel lavender/mint/peach/powder-blue objects with 1 vivid iris-blue accent per scene, floating isolated on canvas with no card/bg/shadow plate; styled colored rounded divs or `placehold.co` URLs).

## SECTIONS
- header: Single-row nav; logo left, 2 text links center, 1 filled CTA right + theme toggle.
- hero: Centered text+illustration stack (no left/right split); `148px` Aeonik wt 500 `#0a0d12` headline (`-2.96px` tracking), floating 3D clay illustration below on transparent bg, 1 dark filled CTA (`#181d27`, `32px` radius, `12px 32px` pad), ghost nav link row above.
- features: 3-column grid of Feature Cards (`#fafdff`, `32px` radius, `40px` pad, no border/shadow), `48px` wt 500 `#0a0d12` title (`-0.96px` tracking), `18px` `#535862` body.
- how_it_works: 3 steps with numbered indicator, heading, description in centered editorial stack.
- testimonials: Continuous full-bleed horizontal marquee bleeding off viewport edges with Testimonial Cards.
- pricing: 3 tiers with price, feature list, CTA button; middle tier visually emphasized.
- faq: Accordion rows (`#fafdff`, `32px` radius, `40px` pad); Q `18-20px` wt 500 `#0a0d12`, A `16px` `#93979f`; `grid-template-rows` `0.65s ease` transition.
- cta: Wide centered CTA block with headline and dark filled button.
- footer: Wide centered CTA block + 4-column link grid + secondary links.

## DO / DONT
- do: Cap display/heading weight at `500`; use `32px` radius on all content cards and `9999px` on interactive pills/tags; achieve depth via `#ebf5ff` canvas to `#fafdff` card surface shift; use `#181d27` for all filled buttons and `#0069e0` only for `3px` accent borders or inline highlight text; apply negative tracking (`-0.02em` headings, `-0.01em` body).
- dont: No bold weights (`600+`) for display headlines; no sharp corners (min `16px`, default `32px`, pill `9999px`); no `#0069e0` saturated blue button fills; no box-shadows on content cards; no `#000000` body text (use `#0a0d12`); no >2 pastel washes per section; no display type <48px or display sizes for body; no photography, product screenshots, or abstract patterns.
