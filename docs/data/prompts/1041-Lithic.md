# THEME: Lithic
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Warm architectural fintech/infrastructure; obsidian hero vault alternating with warm cream, lavender mist, and mint whisper bands, low-opacity warm concentric-arc motifs, crisp elevated surfaces
- brand: Fictional brand, product, and English copy; never use "Lithic", its logo, trademarks, or product names; single consistent naming convention (BEM or fixed utility set, never mix)

## TOKENS
- light: `--color-ember-orange:#ff6600` (`--primary`); `--color-architect-violet:#5c2999`; `--color-lichen-green:#00cc88`; `--color-sandstone:#aa8855`; `--color-bark-brown:#665233`; `--color-honey-bronze:#eec07a`; `--color-obsidian:#000000`; `--color-paper-white:#ffffff`; `--color-warm-cream:#f6f3ee` (default elevated surface); `--color-lavender-mist:#f6f1fe`; `--color-mint-whisper:#ebfef6`; `--color-ash-gray:#888888`; `--color-smoke:#e5e5e5`; `--bg-primary:#fefefe` (never pure `#ffffff` for near-white canvas); plus generic semantic tokens (`--secondary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`)
- dark: `@media (prefers-color-scheme: dark)` and/or `.dark` tokens maintaining light-bg/dark-text and dark-bg/light-text contrast pairing
- shape: `--radius-sm:8px` (small controls/ghost buttons); `--radius-md:24px`, `--radius-lg:24px` (cards, panels, primary buttons); `--shadow-sm:0px 4px 8px 0px rgba(0,0,0,0.1)`; `--shadow-md:0px 16px 32px 0px rgba(0,0,0,0.1)`; `--shadow-xl:0px 16px 32px 0px rgba(0,0,0,0.5)`; max-width `1200px` centered; `--spacing-gap:24px`; element gaps on `8px` scale; section gaps min `80px`; card padding `40px`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-base` Inter (Google Fonts, substitute for Monument Grotesk), weights `400` and `500`; letter-spacing `-0.02em` at every size
- scale: `--text-caption:14px`/1.52/`-0.28px`; `--text-body-sm:16px`/1.5/`-0.32px`; `--text-subheading:20px`/1.4/`-0.4px`; `--text-heading-sm:24px`/1.2/`-0.48px`; `--text-heading:36px`/1.2/`-0.72px`; `--text-display:64px`/1.0/`-1.28px`
- icons: Google Material Symbols/Icons only (trailing arrow icons on CTAs and footer links); `16-20px` circular `#5c2999` check icon with white check (`8-12px` icon-label gap, `12-16px` vertical gap); `6-8px` `#00cc88` circle + `14px` w400 availability status label right-aligned in rows

## COMPONENT OVERRIDES
- btn: Primary CTA (`#ff6600` fill, `#ffffff` text, w500, `16px`, `24px` radius, `12px 38px` padding, `--shadow-sm`, trailing arrow icon); Ghost (transparent, `1px solid #000000`, `#000000` text w500, `8px` radius, `10px 16px` padding, trailing arrow icon)
- card: Warm Feature Card (`#f6f3ee`, `24px` radius, `40px` padding, `24px` w500 heading, `16px` w400 body); Lavender Feature Panel (`#f6f1fe`, `24px` radius, `40px` padding, violet concentric arc decoration); Mint Metric Callout (`#ebfef6`, `24px` radius, `16-24px` padding, `#00cc88` accent text)
- other: Tailwind CSS (`@layer`/`@apply`) mapped to CSS variables and `.btn`/`.card`/`.input-group`

## SECTIONS
- header: `#ffffff` bg, non-sticky, `16-24px` vertical padding; left wordmark (`20px` w500, `-0.4px` tracking); nav links (`16px` w400, ~`24px` gap); right contact link + ghost Dashboard button + theme toggle
- hero: full-bleed `#000000` obsidian vault; `64px` w500 `#ffffff` display headline (`1.0` leading, `-1.28px` tracking); `20px` subhead `rgba(255,255,255,0.7)`; ghost + primary buttons side by side (`16px` gap); low-opacity concentric-arc background/edge decoration (`#aa8855`, `#665233`, `#5c2999`)
- features: 3 cards (`24px` radius, `40px` padding) across warm cream, lavender, and mint surface variants; availability status badges and `#5c2999` circular check lists
- how_it_works: 3 steps on `8px` spacing scale with `#f6f3ee`/`#fefefe` contrast pairing
- testimonials: responsive card grid (`24px` radius, `--shadow-sm`/`--shadow-md`)
- pricing: 3 tiers with `#5c2999` circular check items (`16px` w400) and `#ff6600` primary / ghost CTAs
- faq: expandable rows with `1px` `#e5e5e5` dividers and Material Symbols toggles
- cta: full-width `#ebfef6` mint or `#f6f3ee` cream footer CTA bar; centered text stack (`20-24px` w500 headline, `16px` w400 links with `24-32px` gap and arrow icons)
- footer: secondary links grid with contrast-paired surface
- extra: Brand Logo Strip (`#f6f3ee` warm cream band, `80px` vertical padding, centered `36px` w500 heading above 6-8 monochrome wordmarks ~`100px` wide, `64px` gap)

## DO / DONT
- do: enforce `-0.02em` tracking globally; alternate surfaces (`#fefefe`, `#f6f3ee`, `#f6f1fe`, `#ebfef6`, `#000000`); keep concentric warm arcs strictly as low-opacity background/edge decoration; maintain `80px+` section gaps and `40px` card padding
- dont: never use pure `#ffffff` for near-white page canvas; never place concentric arcs in foreground content; never make top nav sticky; never mix naming conventions
