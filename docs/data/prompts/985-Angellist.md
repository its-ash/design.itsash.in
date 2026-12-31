# THEME: Angellist
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: light editorial annual on matte Sage Mist paper with Inkwell Teal anchors, monumental Olive-to-Violet gradient display type, Vellum Lavender inline highlights, and full-pill 9999px geometry
- brand: invent fictional brand name, product, and English copy; never use "Angellist", its logo, trademarks, or product names; BEM naming

## TOKENS
- light: dominant page canvas `--color-sage-mist:#ccd5d6` (never `#ffffff` for page bg; `#fefefe` for near-white needs); `--color-inkwell-teal:#001d21`; `--color-vellum-lavender:#bdbbff`; `--color-paper-white:#ffffff` (cards/text on dark); `--color-bone:#f9f9f7`; `--color-driftwood:#eaebea`; `--color-slate-veil:#647577`; `--color-pewter-deep:#43585a`; `--color-gunmetal:#213a3d`; `--color-patina:#002b31`; `--color-frost:#a7b0b1`; `--color-pebble:#859394`; `--color-mist:#b2bfc1`; `--color-olive-violet-wash:linear-gradient(98.78deg, rgb(127,120,51) 6.69%, rgb(137,142,229) 40.89%, rgb(137,142,229) 83.02%, rgb(134,123,54) 100.19%)`; map standard semantic vars
- dark: `@media (prefers-color-scheme: dark)` and `.dark` overrides with seamless variable switching and `localStorage` toggle
- shape: 8px base spacing (`--spacing-8` to `--spacing-224`, `--spacing-gap`); max-width 1280px, section gap 80-96px, card padding 24px, element gap 8px; `9999px` radius on all tags, cards, buttons, and pill links; `2px` radius on text highlight only; no drop shadows (surface tone shifts only); `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: `--font-base` Inter Tight (Google Fonts substitute for angellistDisplay, weight 400 only) and Inter (substitute for angellist, weights 400/500/550); OpenType `"lnum" on, "tnum" on, "ss01" on, "ss02" on, "ss03" on` on both families
- scale: `--text-caption` 13px/1.5/-0.002em to `--text-display-2xl` 288px/0.75/-0.025em; hero display 144-288px (weight 400, lh 0.75-0.80, ls -0.025em, Olive-to-Violet gradient fill, mixed-weight duotone letterforms within a word); section display 60-80px (`#001d21`, lh 1.05-1.10, ls -0.02em); body 18px/1.6/-0.004em (`#001d21` on `#ccd5d6`, max ~50ch, left-aligned only); 16px floor for chrome; weights: 550 labels/buttons, 500 inline emphasis, never 700+
- icons: Google Material Symbols only; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: filled pill (`#001d21` fill, `#ffffff` text, 9999px radius, 4px 12px padding, weight 500 14px, ls -0.004em, no border/shadow); ghost pill (9999px radius, `1px solid #ffffff`, transparent fill, `#ffffff` text); footer anchor pill (`#002b31` Patina bg, `#ffffff` text, 9999px radius, same padding as nav ghost)
- card: feature image card: 3 equal cards, 9999px pill radius, no shadow, full-bleed image or solid `#bdbbff`/`#001d21`, bottom-left `#ffffff` body text 16px weight 400
- other: section badge (9999px radius, `#bdbbff` fill, `#001d21` text, weight 500 13-14px, 4px 10px padding); text highlight (`#bdbbff` rectangle behind 1-2 words, 2px radius, flush behind baseline, `#001d21` text on top, 8:1+ AAA contrast); horizontal band stack (full-bleed 5-7 bands, 50px each, sequence `#ccd5d6`->`#eaebea`->`#a7b0b1`->`#859394`->`#43585a`->`#213a3d`->`#001d21`, no text/dividers)

## SECTIONS
- header: full-width `#001d21`, flat (no shadow), `#ffffff` logo left, 14px/500 links center, ghost pill CTA right
- hero: full-bleed `#001d21`, monumental 260-288px Olive-to-Violet gradient display headline (mixed-weight duotone letterforms), 18px `#f9f9f7` subline, no centered lockup
- extra: horizontal band stack separating major sections; 60/40 two-column editorial split (heading left, 18px/1.6 body right, vertically centered on `#ccd5d6`)
- features: 3 equal 9999px pill image/solid cards
- how_it_works: 3 steps in Sage Mist / 60-40 editorial rhythm
- testimonials: editorial quotes with Inkwell Teal on Sage Mist contrast
- pricing: 3 tiers with 9999px pill buttons and surface tone hierarchy
- faq: expandable rows with high-contrast typography
- cta: display heading (60px+ with optional `#bdbbff` highlight) + filled/ghost pill CTA
- footer: secondary links + `#002b31` Patina anchor pill

## DO / DONT
- do: display type min 60px when meaningful; 9999px radius on all buttons/tags/badges/cards; gradient only on display headlines 60px+; `#bdbbff` highlight only with `#001d21` text (8:1+); weight 550 labels/buttons, 500 inline emphasis; body 18px canonical, 16px floor for chrome; separate sections with horizontal band stack
- dont: no pure white display text on dark (use gradient); no second accent; no 2px/4px radii on interactives (text highlight only); no centered body copy; no drop shadows (tone shifts only); no breaking pill on nav CTA; no gradient below 60px; never weight 700+
