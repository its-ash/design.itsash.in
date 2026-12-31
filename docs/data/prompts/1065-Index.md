# THEME: Index (Blueprint Wireframe)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: blueprint wireframe architectural CAD aesthetic; near-black matte flat surfaces, `1px` dashed containment lines, muted periwinkle annotation accent, ultra-bold grotesque display type, zero shadows/glows/blur
- brand: fictional brand; invent brand, product, and copy; forbid "Index", its logo, trademarks, or product names; English copy; Edit Mode rule (if modifying existing markup: add no new HTML tags/DOM nodes or JS for validation/modals/helpers without asking)

## TOKENS
- light: light surfaces use `#fefefe` (never pure `#ffffff` for light bg) with `1px dashed #1c1c1c` borders and dark text
- dark: default theme; `--color-void: #000000`; `--color-carbon: #1c1c1c`; `--color-graphite: #4d4d4d`; `--color-steel: #808080` (descriptions); `--color-ash: #ababab`; `--color-paper: #ffffff` (primary text/borders on dark); `--color-periwinkle-annotation: #7089ba` (sole chromatic accent, annotations/strokes only); contrast pairing enforced
- shape: `--radius-sm`, `--radius-md`, `--radius-lg` (`100px` pills/chips, `20px` CAD illustration squares); `--shadow-sm: none`, `--shadow-md: none`; `--spacing-gap` (`10px` element gap, `24px` card padding, `80px` section gap, `1200px` max-width); `--z-dropdown`, `--z-modal`, `--z-toast`; dashed containment `1px dashed #000000` on Carbon (`1px dashed #1c1c1c` on light), ~4px on / 4px off
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; CSS transitions for accordion/state changes

## TYPOGRAPHY & ICONS
- fonts: `--font-base` Google Font substitute for Raveo Variable (`Inter Variable`, `Manrope`, or grotesque with 900+ weight axis); monospace substitute (`Geist Mono` / `JetBrains Mono` / `IBM Plex Mono` / `Space Mono`); OpenType `"tnum" on, "ss01" on`
- scale: STRICTLY `9 / 12 / 14 / 16 / 24 / 32 / 70` px only (no intermediate sizes); display `70px` weight `1000`, lh `1.10`, tracking `-0.04em`; all headlines `>=32px` weight `1000`; subheadings/labels weight `500`; body weight `400`; eyebrows/version tags/step labels/micro-labels `9px` mono weight `500`, tracking `+0.02em`, uppercase
- icons: Google Material Symbols/Icons only; CAD/wireframe line-art (isometric boxes, gears, pipelines, funnels) in `1px` `#7089ba` strokes on `20px`-radius `#1c1c1c` squares + sparse stippled white particle accents; max 30% of any section; zero photography, screenshots, lifestyle images, or 3D renders

## COMPONENT OVERRIDES
- btn: outlined pills ONLY (`1px` `#ffffff` border on dark, `100px` radius, `8px 18px` padding, `14px` weight 500 `#ffffff`, zero fill); never filled buttons or `#7089ba` button fill
- card: `#1c1c1c` surface, zero shadows/glows/blur, dashed or subtle borders; feature cards have no fill, border, or shadow (separated by even column gap)
- other: Dashed Section Container wraps every content section (`1px dashed #000000` on Carbon, `1px dashed #1c1c1c` on light); Tailwind `@layer`/`@apply` mapped to vars

## SECTIONS
- header: minimal navigation integrated with wireframe dashed containment
- hero: full-bleed `#1c1c1c` with subtle radial gradient fading from `#1c1c1c` center to `#000000` edges; centered stack max-w ~720px; eyebrow chip (`9px` mono `#ffffff`, `1px dashed #ffffff`, `100px` radius, `4px 12px` pad); `70px` weight 1000 `#ffffff` H1; `16px` weight 400 `#808080` subtext max-w ~520px; outlined pill CTA
- features: 3 equal cols inside dashed container; no fill/shadow/border; `32px` `#7089ba` icon top-centered, `16px` weight 500 label, `14px` weight 400 `#808080` left-aligned description
- how_it_works: dashed container; centered `32px` weight 1000 heading; 3 equal cols, `24px` gap; `40px` `#1c1c1c` circle icon container with `#7089ba` stroke icon, `16px` weight 500 label, `14px` weight 400 `#808080` description
- testimonials: dashed container; `#1c1c1c` cards, zero shadow, dashed/subtle border, quote, author, role, optional `#7089ba` accent mark
- pricing: 3 tiers in dashed container; plan name, price, feature list, outlined pill CTA; highlight 1 tier via dashed border or surface lift (no color fill); `#7089ba` for small annotation accents only
- faq: dashed container; semantic button accordion (`aria-expanded`, keyboard support, CSS transitions)
- cta: dashed container; centered headline, short supporting text, outlined pill button
- footer: minimal, secondary links, wordmark, dashed top border/container treatment, no heavy footer blocks

## DO / DONT
- do: keep strictly within achromatic stack + `#7089ba`; wrap every section in `1px` dashed container; obey `9/12/14/16/24/32/70` scale; left-align descriptions/feature panels (center only hero & short CTAs); keep CAD wireframe art `<=30%` per section
- dont: greens, reds, oranges, or accent gradients; weight 400 display headlines; solid `1px` borders where dashed required; drop shadows, glows, or blur on cards/buttons; `#7089ba` as button fill or active-link bg; centered body paragraphs; photos, screenshots, or 3D renders
