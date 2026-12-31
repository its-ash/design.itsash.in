# THEME: Paper
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: warm flat achromatic editorial canvas with tactile studio-paper surfaces; monochrome action language; blue reserved for brand mark, vectors, and code
- brand: fictional productivity/design tool, realistic English copy; NEVER use "Paper", "Paper app", or any real brand name, logo, trademarks, or product names

## TOKENS
- light: `--color-bone-canvas:#efefe4` (page bg, never pure white); `--color-paper-white:#fcfcf9` (card/panel surfaces); `--color-bright-card:#ffffff` (highest elevation, product chrome, code panels; `#fefefe` near-white); `--color-mist:#f3f3f4` (alt band, inset surface); `--color-ash-gray:#e3e3e3` (denser cards); `--color-stone:#d7d7d6` (hairlines, grid overlay); `--color-smoke:#c1c1c0` (secondary borders, dividers, traffic dots); `--color-pewter:#a8a8a8` (icon strokes, status fallback); `--color-graphite:#909090` (secondary text, lighter headline tone, eyebrow, code comments); `--color-slate:#83837e` (subdued headings, captions, second headline tone, logo cloud); `--color-iron:#666666` (body/helper/metadata, status fallback); `--color-lava:#434341` (near-black emphasis); `--color-carbon:#222222` (nav chrome); `--color-ink:#181818` (primary text, nav active, filled btn bg); `--color-studio-blue:#5d8cd7` (brand mark, decor vectors, code accents only); `--color-wash-blue:#81adec` (soft accents, nav underlines)
- dark: functional `.dark`/`@media (prefers-color-scheme: dark)` overrides preserving contrast pairing
- shape: base 4px compact; scale 4,8,12,16,24,32,36,40,44,60,64,120,172px; max-width 1200px; section gap 96px; card pad 32px; element gap 8px; radius: buttons/tags 4px (tags pill 9999px in token list, enforce 4px per Do/Don't), cards 8px, largeCards 12px, heroPanels 20px, imageFrames 24px (12-24px product frames, never mix on same surface); `--shadow-sm`:`rgba(0,0,0,0.08) 0px 8px 8px -4px, rgba(0,0,0,0.08) 0px 2px 4px -2px, rgba(0,0,0,0.08) 0px 1px 1px -1px, rgba(0,0,0,0.08) 0px 0px 0px 1px`; `--shadow-md`:`rgba(0,0,0,0.12) 0px 4px 10px 0px, rgba(0,0,0,0.12) 0px 2px 4px -1px, rgba(0,0,0,0.12) 0px 0px 4px -1px`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: Display Matter (subst Manrope; weights 360/400/480/500/550; sizes 14/18/48/64px; OpenType `"calt" on, "ss01" on`); UI/body Inter (400/500/600; 12/14/16/18/24/36px; tracking -0.30px@12px, -0.14px@14px, -0.16px@16px, -0.18px@18px, 0.10px@24px; `"calt" on`); Mono JetBrains Mono (400; 11/12px; `"calt" on`)
- scale: caption 11px/1.33/0.17px; body 14px/1.56/-0.14px; body-lg 18px/1.75/-0.18px (Matter 18px 400 `#666666` max ~56ch); subheading 24px/1.3/0.1px; heading-sm 36px/1.2/-0.36px; heading 48px/1.14/-0.96px; display 64px/1.0/-1.28px; eyebrow Inter 12px 500 `#909090` lowercase 8px gap
- icons: Google Material Symbols only

## COMPONENT OVERRIDES
- btn: Filled Dark: `#181818` bg, `#fcfcf9` text, 4px radius, 6px 14px pad, Inter 14px 500 lowercase, no border/arrow; Ghost Link: transparent bg, `#181818` text, Inter 14px 500, trailing `→` at 6px gap
- card: Ghost Card: `#fcfcf9` bg, 1px `#d7d7d6` border, 8px radius, 24-32px pad, flat/no shadow; Product Screenshot Card: `#fcfcf9` bg, 8px radius, 32px pad, `--shadow-md`, `#c1c1c0` traffic-light dots top-left, `#909090` sidebar, `#ffffff` canvas, `#f3f3f4` right panel inputs 4px radius
- other: Two-Tone Headline: Matter 400 64px/48px, line 1 `#181818`, continuation `#83837e`, same font/size, lh 1.0-1.14; Code Block: 8px radius, 12-24px pad, `#fcfcf9` bg, 1px `#d7d7d6` border, 11-12px Mono 400, paths/keywords `#5d8cd7`, comments `#909090`, no syntax rainbow; Geometric Pattern Overlay: thin `#d7d7d6` isometric grid ~20% opacity upper-right triangular wedge clip, never full-bleed

## SECTIONS
- header: flat top bar, no sticky shadow/mega-menu; left fictional wordmark Inter 16px 600 `#181818` + 14x14 `#5d8cd7` rounded-square mark; nav links Inter 14px 400 `#181818` 8px h-pad, active weight 500; right cluster 'sign up' 400 + 'downloads →' 500
- hero: eyebrow -> two-tone headline -> lead paragraph -> filled + ghost button pair -> centered wider Product Screenshot Card below
- features: 3 flat Ghost Cards in a row (Material icon + title + description)
- how_it_works: 3 visually connected steps (number + title + description)
- testimonials: 2-3 quote cards (Material icon avatar, name, role, quote)
- pricing: 3 tiers (name, price, features, CTA); middle tier highlighted
- faq: keyboard-accessible accordion
- cta: centered two-tone headline + lead + filled dark button
- footer: logo, link columns, secondary links, copyright
- extra: Logo Cloud (centered eyebrow + monochrome `#83837e` customer wordmarks, 40-48px tall, 32-40px gap, no dividers/cards)

## DO / DONT
- do: `#181818` only filled-btn bg; split headline `#181818`/`#83837e` in same Matter size; `#efefe4` page bg, `#ffffff` only for elevated cards/product chrome; 4px btns/tags, 8px cards, 12-24px product frames; Matter 18px 400 `#666666` 1.75 lh body; `--shadow-md` only on product screenshots/floating panels; `#5d8cd7` only on brand mark/vectors/code accents
- dont: chromatic CTA/links/active states; `#ffffff` page bg; bold inline body keywords; card shadows on headings/logos/icon rows; mixed fonts/sizes in two-tone headline; saturated red/green/yellow status colors (use Pewter/Iron); gradients; real "Paper" brand/trademarks
