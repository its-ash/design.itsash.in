# THEME: Seline Analytics Warm-Stone
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: warm-stone minimalist editorial SaaS (`#fafaf9` canvas, `#ffffff` hairline-bordered flat cards, single cyan signal `#3ba6f1`/`#3398e1`, Roobert weight-400 display + Inter body, pill CTAs, floating grayscale dashboard preview)
- brand: fictional analytics SaaS product; invent brand/product name and English copy; never use "Seline", its logo, trademarks, or product names

## TOKENS
- light: `--color-stone-canvas: #fafaf9` (`--bg-primary`, never `#ffffff`); `--color-pure-white: #ffffff` (`--bg-secondary`, cards only; `#fefefe` where near-white needed); `--color-stone-border: #e8e6e5` (`--border-default`); `--color-stone-muted: #d6d3d1`; `--color-ash-gray: #a8a29e`; `--color-warm-gray: #78716c` (`--text-secondary`); `--color-ink-black: #0c0a09` (`--text-primary`); `--color-soot: #1c1917` (optional inverted CTA band); `--color-sky-wash: #c1e1f7`; `--color-cyan-signal: #3ba6f1` (`--primary`); `--color-cyan-edge: #3398e1`
- dark: dark mode tokens under `@media (prefers-color-scheme: dark)` and `.dark`; dark/inverted sections (`#1c1917`) pair with light text
- shape: `--radius-sm: 4px` (highlight span); `--radius-md: 6px` (inputs); `--radius-lg: 10px` (content cards); `16px` (floating preview); `--radius-pill: 9999px` (buttons); `--shadow-subtle`, `--shadow-sm`, `--shadow-md`, `--shadow-xl` (preview shadow `rgba(17,12,46,0.12) 0px 12px 45px 0px`); 4px spacing scale `--spacing-4` through `--spacing-160`; `max-width: 1200px` centered; section gaps `96px`; card padding `24px`; element gap `8px`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-display`: Roobert (or Google Fonts `"Inter Tight"` / `"Satoshi"` / tightly tracked Inter fallback) strictly weight `400` for all display/heading sizes; `--font-base`: Inter w400/500
- scale: hero headline `52px` Roobert w400 `#0c0a09` `lh 1.12` `tracking -1.092px`; card/section heading `32px` Roobert w400 `#0c0a09`; subheadline/quote `16px` Inter w400 `lh 1.69`; body `14px` Inter w400 `#78716c` `lh 1.64`; nav/wordmark/attribution `14px` Inter w500 `#0c0a09` or w400 `#78716c`
- icons: Google Material Symbols (`1px`-stroke outline style in `#0c0a09` or `#3ba6f1`, never filled); logo uses small black spark/flame glyph; sole inline SVG exception: static outline-only mascot sticker with drop-shadow, once per section

## COMPONENT OVERRIDES
- btn: Primary CTA: `9999px` pill, `#3ba6f1` fill, `1px` `#3398e1` border, `#ffffff` w500 text, `8px 16px` padding (only chromatic filled element per viewport); Secondary Ghost: `9999px` pill, transparent fill, `1px` `#e8e6e5` border, `#0c0a09` w400 text, `8px 16px` padding
- card: Flat Content Card: `#ffffff` fill, `10px` radius, `1px` `#e8e6e5` border, `24px` padding, subtle shadow; Floating Dashboard Preview: `#ffffff` fill, `16px` radius, `8px` padding, `rgba(17,12,46,0.12) 0px 12px 45px 0px`, `filter: grayscale(1) contrast(0.94)`
- other: Text Input: `#ffffff` fill, `6px` radius, `1px` `#d6d3d1` border, `#78716c` placeholder, `4px 12px` padding, `2px` `#3ba6f1` focus ring; Inline Headline Highlight Span: max 1 per headline, `#3398e1` text on `#c1e1f7` pill bg, `~2px 8px` padding, `4px` radius

## SECTIONS
- header: minimal top bar; left spark glyph + `14px` w500 `#0c0a09` wordmark; center `14px` `#78716c` links (hover `#0c0a09`); mid-nav 4 overlapping `24px` circular avatars (`2px` ring, `-8px` overlap); right sign-in link + cyan pill CTA + theme toggle
- hero: left-aligned 2-row text block (`52px` Roobert w400 headline with 1 `"simple & actionable"` cyan highlight span + `16px` `#78716c` subheadline) + dual pills (cyan + ghost) + grayscale partner logos + 5 `#0c0a09` stars + platform name (`14px` `#78716c`) + full-width floating grayscale dashboard preview overlapping slightly into next section
- features: 3 flat `#ffffff` content cards (`32px` Roobert heading, `14px` `#78716c` body) + 1 static outline mascot sticker SVG
- how_it_works: 3 steps with stone neutrals and `#3ba6f1` numbered indicators
- testimonials: alternating single-column rows in 2-col grid, no card chrome, `16px` vertical gap; 5 `#0c0a09` stars, `16px` `#0c0a09` quote (`lh 1.69`) with 1 inline cyan highlight span, `32px` circular avatar + `14px` w500 `#0c0a09` name + `14px` `#78716c` role
- pricing: 3 flat cards; recommended tier highlighted with cyan border/accent; pill buttons
- faq: hairline-bordered accordion with Material chevrons
- cta: centered text block (headline with 1 highlight span, subheadline, cyan pill CTA); optional `#1c1917` inverted band
- footer: logo, secondary links, copyright in stone neutrals

## DO / DONT
- do: keep all display/headings at Roobert (or substitute) weight `400`; enforce `#fafaf9` page canvas and `#ffffff` cards; limit to 1 cyan highlight span per headline and 1 cyan filled CTA per viewport
- dont: use weight `600`/`700` on headings or Inter for headlines; use `#ffffff` as page bg; invert canvas/card roles; put heavy drop shadows on content cards; use dark/neutral filled primary buttons; use gradients, glassmorphism, extra accent colors, or animate the mascot sticker
