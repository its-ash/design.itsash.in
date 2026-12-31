# THEME: Apple España (Dark Cinematic)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: three-act cinematic hardware showcase; alternating pure-black feature stages and paper-white detail bands; flat contrast-only depth, photography-dominant, zero gradients or shadows
- brand: fictional brand, fictional product, and English copy only; never use real brand name, logo, trademarks, or product names

## TOKENS
- light: detail bands `--bg-primary`/`--color-paper-white` `#ffffff` (explicitly allowed here; `#fefefe` where non-section near-white needed); `--text-primary`: `--color-obsidian` `#1d1d1f`; `--text-secondary`: `--color-platinum` `#86868b` (all light-band paragraph copy); `--color-link-blue` `#0066cc`
- dark: default/dark stages `--bg-primary`: `--color-pure-black` `#000000`; `--bg-secondary`: `--color-obsidian` `#1d1d1f`; `--color-carbon` `#111111` (only subtle `#000000`->`#111111` transition); `--text-primary`: `--color-frost-white` `#f5f5f7`; `--text-secondary`: `--color-platinum` `#86868b`; `--secondary`: `--color-graphite` `#333336`; `--border-default`: `--color-smoke` `#424245`; `--color-silver-mist` `#cccccc`; shared accents `--primary`/`--color-apple-blue` `#0071e3` (only filled chromatic CTA on `#000000`), `--color-halo-blue` `#2997ff`, `--color-signal-orange` `#f56900` (17px eyebrows only), `--color-iris-violet` `#8668ff` (category labels only), `--color-reef-teal` `#00a1b3` (category labels only), `--text-success`/`--border-success` `#34c759`, `--text-error`/`--border-error` `#ff3b30`
- shape: `--radius-sm` `10px`, `--radius-md` `28px` (all photo cards & content containers), `32px` (allowed), `--radius-lg` `36px` (standard buttons), `980px` (pill nav & chips); `--shadow-sm`/`--shadow-md` `none`; max-width `1440px` centered; section gaps `88-120px`; card padding `28px`; `--spacing-gap` `12px` (`10-12px` element gap); `--spacing-4`..`--spacing-160` (`4px` base); `--z-dropdown` `100`, `--z-modal` `200`, `--z-toast` `300`
- motion: `--transition-fast` `150ms`, `--transition-normal` `300ms`, `--ease-standard` `cubic-bezier(0.4, 0, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: Google Font `Inter` (`400, 600, 700`) via `--font-sf-pro-display`/`--font-sf-pro-text` (`'Inter', system-ui, sans-serif`) bound to `--font-base`
- scale: `--text-caption` `10px`, `--text-body` `14px`, `--text-heading-sm` `19px`, `--text-heading` `24px`, `--text-heading-lg` `32px`, `--text-display` `56px` (600-700, ls `-0.84px`), `--text-hero` `80px` (600-700, ls `-0.24px`); display lh `1.05-1.14`, body lh `1.43-1.83`; `"numr"` font-feature for tabular numerals in pricing/specs
- icons: Google Material Symbols/Icons (outlined single-weight strokes); monochrome `#f5f5f7` on dark, `#1d1d1f` on light; fictional brand glyph left of nav & in hero eyebrow

## COMPONENT OVERRIDES
- btn: Primary CTA filled `#0071e3` pill (`36px` radius), max 1 filled chromatic button per viewport; Ghost Price Label (borderless text); Secondary/Link buttons; Danger button
- card: `28px` radius, `28px` padding, full-bleed photography, zero box-shadow, elevation via `#000000`/`#111111`/`#1d1d1f` contrast only
- other: pill nav & chip elements `980px` radius

## SECTIONS
- header: Promo Banner (slim `#1d1d1f` bar above nav, centered `12px` text, inline `#0066cc` link) + Top Nav (`#000000` bg, `980px` pill radius, sticky, fictional glyph left, centered `12px` items, search & bag icons right, backdrop blur + semi-transparent on scroll, theme toggle)
- hero: full-bleed `#000000`, `1440px` centered; product image `50-60vh`; bottom-left `80px/700` `#f5f5f7` headline, eyebrow with logo glyph, price + CTA cluster
- features: 3 dark feature stages; stacked `28px` rounded photo cards with overlaid white text, `88-120px` vertical gaps; single-subject, never grids
- how_it_works: 3 steps on `#ffffff` detail band; two-column image+copy, `#f56900` category eyebrow (`17px/600`), `56px` headline, `#86868b` body
- testimonials: light section, single-subject or two-column, no card grids
- pricing: 3 tiers on light section; BEM tier cards; distinct CTA per tier (max 1 filled chromatic button per viewport); `"numr"` numerals
- faq: keyboard-accessible animated accordion
- cta: dark stage, large headline + single filled `#0071e3` button
- footer: `#1d1d1f` bg, multi-column link lists, legal text in `#86868b`

## DO / DONT
- do: enforce `dark hero -> dark feature stages -> light detail band` cadence; restrict radii to `10px, 28px, 32px, 36px, 980px`; use `"numr"` for pricing/specs; lead with full-bleed photography
- dont: no box-shadows or CSS elevation; no >1 filled chromatic button per viewport; no card grids, masonry, or multi-column text blocks; no orange/violet/teal on paragraphs, backgrounds, or large surfaces (category labels only); no `#ffffff` for body paragraphs on white sections; no gradients, textures, illustrations, or abstract graphics
