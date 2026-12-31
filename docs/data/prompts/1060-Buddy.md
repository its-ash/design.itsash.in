# THEME: Buddy Engineering Blueprint
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Engineering-blueprint paper canvas (`#fcfcfd`) with subtle graph grid, sharp IBM Plex typography, Lime Spark CTAs, rainbow radial top-arc feature cards, brushstroke headline underlines, and high-contrast Obsidian testimonial band.
- brand: Fictional brand, product, and English copy only; never use real brand name "Buddy", its logo, trademarks, or product names.

## TOKENS
- light: Primary canvas `--color-paper-white:#fcfcfd` (use `#fefefe` fallback, never `#ffffff` bg); `--color-mist-gray:#ebeef7` (borders/grid); `--color-slate-edge:#d5d9e8`; `--color-silver-wash:#d6d6d7`; `--color-pewter:#6b6d72` (eyebrows); `--color-graphite:#474950`; `--color-midnight-ink:#1d2130` (nav/logos); `--color-carbon:#151720` (body text); `--color-obsidian:#0a0d16` (display/headings & dark band); `--color-lime-spark:#bfff5a` (sole primary CTA); `--color-cobalt-signal:#1a67fd` (links/brand mark/active nav); `--color-forest-depth:#0b3d28`; `--color-mint-tint:#d8fbed`; radial tokens (`radial-gradient(100% 100% at 50% 0px, ...)`): `--color-amber-glow` (`#ffd888`->`#ffc650`), `--color-orchid-glaze` (`#ffb5f1`->`#ff9dec`), `--color-citron-wave` (`#ecf174`->`#e5ed38`), `--color-mint-pulse` (`#5df7b6`->`#19f79a`), `--color-cyan-beam` (`#7ae3ff`->`#46d8ff`).
- dark: Complete `.dark` & `@media (prefers-color-scheme: dark)` token overrides preserving dark-bg/light-text contrast; dark testimonial band `#0a0d16` with `#fcfcfd` text.
- shape: Cards `24px`, pills `9999px`, buttons `56px`, nav links `44px`, small cards `14px`, images `8px` (zero square or 4px corners); spacing 8px base (`8,16,24,32,40,48,72,96,120`), max-width 1200px, section gap 80px, card padding 24px, element gap 16px; shadows: 5-stop translucent `#1d2130` stack (`--shadow-subtle`..`--shadow-subtle-15`) for product screenshots, 8% hue-tinted glow at 10px & 24px stops on feature/testimonial cards, lime CTA inset top highlight `rgba(255,255,255,0.72)` + inset bottom `rgba(29,33,48,0.12)`.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`.

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'IBM Plex Sans','Inter','Source Sans 3','Manrope',sans-serif` (400 body, 500 nav/labels, 600 buttons/subheadings, 700 display; `font-feature-settings:"liga" 0`); `--font-mono:'IBM Plex Mono','JetBrains Mono',monospace` (500, eyebrows).
- scale: Eyebrow/caption 12px mono/500, lh 2, +2px tracking, uppercase `#6b6d72`; subheading 18px lh 1.45; heading-sm 22px lh 1.43 `-0.26px` tracking; heading 48px lh 1 `-1.0px` tracking; display 80px/700 lh 0.9 `-3.6px` tracking.
- icons: Google Material Symbols/Icons; 24px line-art `#1d2130` on feature cards; no raw inline SVGs or local icon files.

## COMPONENT OVERRIDES
- btn: Lime CTA (`56px` radius, `#bfff5a` fill, `#0a0d16` text, 16px/500, `16px 32px` padding, inset top/bottom shadows, optional 8% `#bfff5a` hover glow); Outlined Action (`56px` radius, 1px `#fcfcfd`/currentColor border, inverts on dark); Ghost Nav Link (`44px` wrapper, `#1d2130` default, `#1a67fd` active).
- card: Fanned Feature Card (`24px` radius, `#fcfcfd`, curved distinct-hue gradient top-arc stroke, 24px `#1d2130` icon top, 16px/500 `#1d2130` label below, 8% hue glow); Product Screenshot Card (`8px` radius, borderless, 5-stop `#1d2130` shadow); Testimonial Card (`radial-gradient(#ffd888 -> #ffc650)`, `24px` radius, `#0a0d16` text, 14px/600 attribution + lighter role, 8% amber glow).
- other: Pill Tab Strip (`9999px` `#fcfcfd` container, 1px `#ebeef7` border, soft shadow; `44px` pill tabs, active `#151720` bg / `#fcfcfd` text); Customer Logo Strip (`40px` col-gap, `#1d2130` light / `#fcfcfd` dark, no borders/bg); Inline Feature Link (`#1a67fd`, underline on hover); Brushstroke Underline (2-3px tall, 40-80% word width, 2-4px below baseline, linear-gradient cyan->green->yellow->pink).

## SECTIONS
- header: Logo left, center ghost nav links (Changelog, Docs, Pricing, Contact), Lime CTA + theme toggle right; floating pill tab strip below feature screenshots for section anchors.
- hero: Full-width `#fcfcfd` with 24-32px cell `rgba(235,238,247,0.6)` 1px grid overlay fading at edges; centered eyebrow, 80px display headline with brushstroke underline on 1-2 keywords, subheading, Lime CTA + Outlined Action, fanned feature cards below.
- features: 3 fanned feature cards (distinct hue top-arc strokes, icon + label) on grid-paper canvas + product screenshot card.
- how_it_works: 3 steps with numbered indicators, headings, descriptions.
- testimonials: Dark `#0a0d16` band with amber radial-gradient testimonial card, attribution, and monochrome customer logo wall.
- pricing: 3 tiers with feature lists, CTA buttons (Lime primary on recommended tier).
- faq: Accessible accordion with expand/collapse.
- cta: Centered headline + Lime CTA on grid-paper canvas.
- footer: Brand logo, secondary links, copyright.

## DO / DONT
- do: Negative tracking proportional to size (`-3.6px` @80px, `-1px` @48px, `-0.26px` @22px) with `"liga" 0`; IBM Plex Mono uppercase eyebrows; 5-stop shadow on product screenshots; `#fcfcfd` grid canvas fading at edges; `#0a0d16` only on testimonial/banner bands.
- dont: Never pair `#bfff5a` with another saturated button fill on the same screen or use lime for large fills; no extra saturated hues beyond rainbow tokens; no square or 4px corners; no `#000000` text; no multiple shadow base colors on one element; no centered body paragraphs (left-align body text); no radial gradients on text/icons/borders; no "Buddy" brand/logo/trademarks.
