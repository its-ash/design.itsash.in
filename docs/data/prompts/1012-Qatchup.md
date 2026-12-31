# THEME: Qatchup
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: "Ink on warm paper, whispered quietly"; near-achromatic warm-white `#fafafa` canvas structured by border weight, vertical editorial rhythm, layered hairline shadows, and one handwritten script accent; strictly monochrome UI with color confined solely to a decorative illustration band
- brand: strictly fictional brand name, product, and English copy; NEVER use "Qatchup", its logo, trademarks, or product names (wordmark lockup uses fictional uppercase 14px 500 mark or 24px standalone initial+period glyph)

## TOKENS
- light: `--color-charcoal:#080808` (primary headings); `--color-graphite:#222222` (body, icon strokes, secondary headings); `--color-mid-ink:#292929` (primary pill fill, strong borders); `--color-steel:#696969` (`--border-default`, `--text-secondary`, rest icon strokes); `--color-fog:#999999` (muted borders); `--color-ash:#b2b2b2` (inner dividers); `--color-slate:#8d8d8d` (disabled borders); `--color-mist:#cccccc` (shadow base); `--color-silk:#e4e4e7` (image borders, body dividers, hero grid lines); `--color-bone:#fafafa` (`--bg-primary`, card surface, text on dark; `#fefefe` only if near-white needed, never `#ffffff`); `--color-cream:#f4f4f5` (`--bg-secondary`, secondary pill fill); semantic `--primary`, `--secondary`, `--text-primary` (`#080808`), `--text-success`, `--text-error`, `--border-error`, `--border-success` mapped consistently
- dark: `.dark` and `@media (prefers-color-scheme:dark)`; invert neutral palette (`#0a0a0a` to `#111111` canvas, `#1a1a1a` elevated surface, `#fafafa`/`#e4e4e7` text, `#3a3a3a` to `#4a4a4a` borders); lower shadow opacity and rely on subtle borders; swap pill fills so primary uses light surface token and secondary uses dark surface token
- shape: 4px base (`4,8,12,16,20,24,32,40,48,56,60,64,100` px); `--radius-sm:12px` (small images); `--radius-md:16px` (images); `--radius-lg:32px` (cards); pills `999px`; buttons `100px`; container `max-width:1200px`, `40-60px` outer pad, `80-120px` section gap, `24-32px` card pad, `10-16px` element gap; hairline-first shadows: Content Card `rgba(19,19,22,0.05) 0px 0px 0px 1px, rgba(0,0,0,0.04) 0px 2px 3px 0px, rgba(34,42,53,0.04) 0px 4px 6px 0px, rgba(0,0,0,0.05) 0px 1px 1px 0px`; Elevated Modal adds `rgba(47,48,55,0.05) 0px 24px 68px 0px`; Image Frame `rgba(16,24,40,0.08) 0px 17px 23px -6px, rgba(16,24,40,0.03) 0px 6px 9px -3px`; Subtle Card Hairline `rgba(0,0,0,0.2) 0px 0px 0.5px 0.5px, rgba(0,0,0,0.08) 0px 1px 1px -0.5px, rgba(0,0,0,0.1) 0px 2px 4px 0px`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`; Tailwind CSS CDN or `@layer`/`@apply` mapped to tokens

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter',sans-serif` (Aspekta substitute; weights `400`, `500`; OpenType `"ss01" on, "cv11" on`); handwritten accent `'Caveat'` (Fasthand substitute; weight `400`, `32px`, `lh:1.38`, `ls:-0.010em`, max 1 kicker per section e.g. "Listen!", "Open Letter")
- scale: weight `400` for headings & body, `500` reserved for button labels & single-word emphasis; `caption:12px/1.5/-0.12px`; `body-sm:14px/1.43/-0.14px`; `body:16px/1.5/-0.16px`; `body-lg:18px/1.56/-0.20px` (`-0.011em` to `-0.010em`); `subheading:20px/1.4/-0.34px`; `heading-sm:24px/1.38/-0.38px`; `heading:32px/1.38/-0.54px`; `heading-lg:40px/1.25/-0.80px` (`-0.020em`); `display:48px/1.2/-1.44px` (`-0.030em`); `display-lg:56px/1.14/-1.96px` (`-0.035em`)
- icons: Google Material Symbols Outlined (`24px`, thin monoline, `#292929` light / adapted dark)

## COMPONENT OVERRIDES
- btn: Dark Pill (primary) `#292929` bg, `#fafafa` text, weight 500 `16px`, `100px` radius, `padding:11px 22px`, borderless; Light Pill (secondary) `#f4f4f5` bg, `#292929` text, `100px` radius, same dims; `.btn-danger` distinct in both themes
- card: Floating Content Card `#fafafa` bg (same as canvas; distinguished by `32px` radius + layered hairline shadow), `24-32px` pad; structured icon + title + desc rows (`16-24px` gaps) separated by 1px Silk/Ash hairlines
- other: Rounded Image Frame `16px` radius + Image Frame shadow (high-key desaturated photos); Text Link `16px` 400 `#292929` with no default underline; Feedback Option Row (`24px` `#292929` icon + `16px` 500 title + `14px` 400 desc, `12px` v-pad, `8px` gap or subtle bg shift, no divider line)

## SECTIONS
- header: full-width `#fafafa`, ~60px tall, no border/fill/sticky; 3 zones: small uppercase 14px 500 mark left, centered 24px typographic glyph, right text link + Dark Pill btn
- hero: centered single-col stack (`80-120px` v-pad) over CSS-generated faint 1px `#e4e4e7` square grid; Caveat `32px` Steel accent line, 2-line `48-56px` Charcoal display headline, `16-18px` Steel subtext, Dark Pill + Light Pill CTAs; full-bleed CSS-only rainbow decorative crowd band (blue/yellow/pink/orange/green circles/dots/gradient strip, zero SVG/images) at base
- features: 3 Floating Content Cards (icon + title + desc rows) with generous editorial spacing (no dense grids); 2-col asymmetric layout (`40%` heading+kicker / `55%` body, `40-60px` gap)
- how_it_works: 3 steps (number/icon + title + short desc) in two-col or stacked editorial layout
- testimonials: 2-3 Floating Content Cards (quote, author name, role)
- pricing: 3 tiers as Floating Content Cards with feature lists & pill CTAs; middle tier subtly highlighted via elevation or border emphasis (no color)
- faq: semantic `<details>/<summary>` accordion separated by 1px Silk/Ash hairlines
- cta: centered type block with headline, subtext, single Primary Dark Pill btn
- footer: wordmark lockup, secondary link columns, small copyright line, neutral palette only
- extra: Two-Column Letter Layout (~40% Caveat kicker + 40px subhead / ~55% 18px Steel body `lh:1.56`, `40-60px` gap); floating centered Feedback Widget Card overlapping the rainbow decorative crowd band

## DO / DONT
- do: use `100px`/`999px` radius on interactive pills/tags and `32px` on cards; use `#696969` default border; layer hairline ring first in shadows; reserve Caveat for max 1 kicker per section; keep all UI neutral and confine rainbow color strictly to CSS decorative band; keep `80-120px` section rhythm
- dont: no chromatic accents on buttons/links/text/icons; no square or `4-8px` card radii; no weight `500` on body text; no section background fills; no gradients on UI controls; no `0` or positive display tracking; no dense card grids
