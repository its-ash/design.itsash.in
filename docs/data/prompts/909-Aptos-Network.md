# THEME: Aptos Network
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: flat editorial serif print-grid; muted earthy pastels (`<=40%` saturation) in full-bleed bands with `1px` inset hairline partitions and woven hard-edge `44px` striped geometry
- brand: invent fictional brand, product, and English copy; never use "Aptos", its logo, trademarks, or product names

## TOKENS
- light: `--color-ink:#0f0e0b` (text on light); `--color-bone:#f9f9f0` (canvas/card surface, text on dark; use `#fefefe` only where near-white needed); `--color-ash:#6d6c67`; `--color-charcoal:#21201c` (pill CTA fill, dark stamp); `--color-graphite:#555450`; `--color-mist:#84837d`; `--color-deep-earth:#3d3b34`; `--color-soft-sand:#ccc5a3` (tonal break/hairline/stripe); `--color-warm-stone:#9d937c` (body band); `--color-sage:#d5fad3` (hero/CTA full-bleed); `--color-powder-blue:#badbee` (code band/hairline/stripe)
- dark: `.dark` and `@media (prefers-color-scheme:dark)`; pair `--color-bone` light text on dark surfaces seamlessly
- shape: `--radius-pill:9999px` (buttons, nav pill, tags only); `--radius-none:0px` (cards, code panels, inputs, images); `--shadow-subtle`, `--shadow-subtle-2`, `--shadow-subtle-3` as `inset 0 0 0 1px {color}` hairlines rotating Ink, Soft Sand, Powder Blue (zero drop shadows); spacing `--spacing-5/10/15/20/30/40/45/50/60/90/150/180`; inner content max-width `1280px`; full-bleed `100vw` sections; section gap `90-150px`; card padding `30px`; element gap `15-30px`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-base`: `'Source Serif 4'` or `'Newsreader'` (variable serif, Season Serif substitute; fractional weights `335, 340, 358, 363, 400, 420, 444`; no standard `300/400/700` outside set; `font-feature-settings:"calt"` on all text); `--font-mono`: `'JetBrains Mono'` or `'IBM Plex Mono'` (code panels only)
- scale: `--text-body-sm`, `--text-body` (`16px` `400`, tracking `0`), `--text-subheading` (`20-24px`, tracking `-0.010em`), `--text-heading` (`55px`, tracking `-0.020em`), `--text-heading-lg`, `--text-display-sm`, `--text-display` (`120px` weight `335`, tracking `-3.6px` / `-0.030em`, lh `1.0`); `9px` tracking `+0.010em`
- icons: Google Material Symbols/Icons only; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Pill CTA Charcoal `#21201c` fill, Bone `#f9f9f0` text, weight `420`, `16px`, `10px 20px` padding, `9999px` radius, uppercase, no border/shadow; Ghost link no bg/border, Ink `#0f0e0b`, `400`, `16px`, underline hover only, `5px` y-padding
- card: `0px` radius, Bone `#f9f9f0` surface, `30px` padding, `inset 0 0 0 1px` hairline borders, no drop shadow
- other: Inputs `0px` radius; Striped panels `44px` alternating vertical bands via hard-edge `linear-gradient` sharp stops (Ink + Powder Blue or Ink + Soft Sand), `1px` hairline separation, wave/curve mask with dual orientations creating weaving effect

## SECTIONS
- header: nav-pill links (`9999px` radius)
- hero: Sage `#d5fad3` full-bleed (`150px` y-padding); `55/45` split: left `120px` weight `335` Ink headline (`-3.6px` tracking, lh `1.0`, max 2 lines) + filled pill CTA below; right curved striped panel (`44px` Ink + Powder Blue bands, zero text)
- features: Warm Stone or Soft Sand full-bleed band (`90-150px` y-padding), `55/45` left text / right striped or code panel decoration, 3 Bone cards (`0px` radius, inset hairlines)
- how_it_works: full-bleed band with 3 numbered steps and inset hairline dividers
- testimonials: full-bleed band with `0px`-radius hairline-bordered quote blocks
- pricing: full-bleed band with 3 `0px`-radius hairline tier cards + filled Charcoal pill CTA on primary tier
- faq: full-bleed band with CSS-driven expand/collapse accordion and hairline dividers
- cta: Sage `#d5fad3` or Charcoal `#21201c` Stamp full-bleed band with display headline + filled pill CTA
- footer: Bone `#f9f9f0` canvas, inset hairline top border, nav-pill secondary links

## DO / DONT
- do: enforce sole serif typeface (`calt` enabled, fractional weights `335/340/358/363/400/420/444`); rotate full-bleed bands Sage -> Warm Stone -> Powder Blue -> Soft Sand (`90-150px` y-padding); split sections `~55/45` left-aligned text / right decoration; use `inset 0 0 0 1px` hairlines and `9999px` pills vs `0px` everything else
- dont: no sans-serif body/display; no drop shadows; no saturation `>40%` or bright colors; no smooth gradients (hard-edge sharp stops only); no rounded corners on cards, code panels, inputs, or images; never constrain section backgrounds to `1280px`
