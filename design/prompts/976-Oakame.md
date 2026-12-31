# THEME: Oakame Style
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: monochromatic warm-stone editorial; shadowless square-edged Linen Canvas; edge-to-edge lifestyle photography separated strictly by 1px hairline rules
- brand: invent fictional brand, products, and English copy; forbid "Oakâme", its logo, trademarks, or product names

## TOKENS
- light: `--color-walnut-ink:#403a34` (text, borders, filled btn); `--color-linen-canvas:#f6f1eb` (sole page/card/btn bg; use `#fefefe` only where near-white needed, never `#ffffff`); `--color-charcoal-note:#333333` (secondary body); `--color-slate-whisper:#555555` (tertiary/helper); `--text-primary:var(--color-walnut-ink)`; `--text-secondary:var(--color-charcoal-note)`; `--text-tertiary:var(--color-slate-whisper)`; `--bg-primary`/`--bg-secondary:var(--color-linen-canvas)`; `--border-default:1px solid var(--color-walnut-ink)`; define `--border-error`, `--border-success`, `--text-success`, `--text-error`
- dark: invert to warm-stone dark mood (dark walnut bg, linen text); zero chromatic accents; `@media (prefers-color-scheme: dark)` + `.dark` + `localStorage`
- shape: `--spacing-4:4px`; `--spacing-8:8px`; `--spacing-20:20px`; `--spacing-40:40px`; `--spacing-68:68px`; `--spacing-gap:20px`; `--radius-sm/md/lg:0px` (square default); `9999px` pill only for pill buttons, tags, cart badge; `--shadow-sm/md:none`; max-width `~1400px` w/ `20-30px` pad (hero `100vw` full-bleed); section gaps `60-120px`; `1px` Walnut Ink hairline dividers only
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter'` (substitute for BwGradual) w/ OpenType `"ss01" on, "cv11" on, "tnum" on` globally; weights 400 (body, hero display) & 500 (headings, eyebrows, wordmark, buttons)
- scale: `--text-label:10px` (+0.100em uppercase); `--text-caption:12px` (+0.083em to +0.100em uppercase); `--text-body-sm:18px` (-0.004em, lh 1.50, max ~50ch); `--text-body:20px` (-0.004em, lh 1.50, max ~50ch); `--text-heading-sm:40px`; `--text-heading:50px` (-0.056em, lh 1.20-1.24, uppercase); `--text-heading-lg:60px` (-0.056em, lh 1.20-1.24, uppercase); `--text-display:120px`; `--text-display-xl:180px`; `--text-display-hero:250px` (120-250px w400, -0.056em, lh 1.10); jump 20->40px (no 24/28/32/36px)
- icons: Google Material Symbols/Icons outline (`20px`, `1px` stroke, Walnut Ink) for account, cart, dropdown caret, checkmarks, FAQ chevrons; cart badge `12px` in `16px` Walnut Ink circle w/ Linen Canvas text

## COMPONENT OVERRIDES
- btn: Pill Nav (`1px` Walnut Ink border, `9999px` radius, `8px 20px` pad, `12px` w500 uppercase `+0.083em`, no fill; hover inverts to Walnut Ink fill + Linen Canvas text); Filled Action (solid Walnut Ink bg, Linen Canvas text, `0px` radius, `12px 24px` pad, `12px` w500 uppercase `+0.083em`; max 1 filled btn per viewport)
- card: Product Category Card square aspect, `0px` radius, `1px` Walnut Ink border, `20px` gutters, `0` internal pad, edge-bleeding image, no overlay text
- other: Eyebrow (`10-12px` w500 uppercase `+0.083em` to `+0.100em`); Section Display Heading (`50-60px` w500 uppercase `-0.056em` lh `1.20-1.24`, full content width wrapping 3-4 lines); Asymmetric Split (left right-aligned `18-20px` label, right `18-20px` w400 Charcoal Note body max `~50ch`, bleeding photo, `60-120px` vertical breathing room); `1px` Walnut Ink hairline divider

## SECTIONS
- header: full-bleed `60-80px` h, Linen Canvas bg, bottom hairline only (no sticky); left `18px` w500 Walnut Ink wordmark w/ single underline; center `"PRODUCTS"` + caret; right uppercase `12px` (`+0.083em`) links, account icon, cart icon + `16px` circle badge; `20-30px` col-gap; theme toggle
- hero: `100vw` x `~80vh` lifestyle photo; bottom-left Hero Display Title (`10px` `+0.100em` eyebrow + `120-250px` w400 `-0.056em` lh `1.10` Linen Canvas product name); bottom-right 4-thumb strip (`~140x90px`, `0px` radius, `20px` gap, active `1px` Linen Canvas border); no other overlays
- features: eyebrow + Section Display Heading; 3-col desktop / 1-col mobile grid, `20px` gutters; square-ish `0px`-radius `1px`-bordered photo cards, no overlay text
- how_it_works: 3-col responsive steps; `120px+` display number, `40-50px` title, `18-20px` Charcoal Note body; hairline dividers
- testimonials: asymmetric image-text split or centered quote blocks (`18-20px` quote, `12px` tracked uppercase attribution); hairline dividers
- pricing: 3-col responsive cards (`1px` Walnut Ink border, `0px` radius); eyebrow tier name, display price, body list, CTA (max 1 filled per viewport, others pill-outlined); highlight recommended tier via border emphasis only
- faq: accordion (`18-20px` w500 question + chevron, body answer)
- cta: centered Section Display Heading + short body + 1 Filled Action Button; hairline dividers above/below
- footer: Linen Canvas bg, hairline top border; secondary link columns (`12px` uppercase tracked) + fictional wordmark

## DO / DONT
- do: keep `#f6f1eb` sole bg; `0px` corners on cards/images/blocks and `9999px` only on buttons/tags/cart badge; `1px` Walnut Ink hairlines between sections; `+0.083em` to `+0.100em` on `10-12px` uppercase and `-0.056em` above `100px`; `18-20px` w400 lh `1.50` body
- dont: no chromatic accents, gradients, or shadows; no body text `<18px`; never mix two dark text colors in same paragraph; max 1 filled button per viewport; no intermediate sizes (`24/28/32/36px`); no text/badges on lifestyle photos outside hero title and thumb strip
