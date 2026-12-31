# THEME: Apple (España) Style System
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: ultra-clean Cupertino hardware showcase; layered neutral fog/white/ash planes, shadow-free large-radius cards, tight 600-weight display headlines, single electric-blue conversion pill
- brand: invent fictional brand name, product, and English copy; never use "Apple", "iPhone", "Mac", "iPad", or real Apple trademarks, logos, or product names

## TOKENS
- light: `--color-fog-canvas: #f5f5f7` (`--bg-primary`, never default to pure white; `#fefefe` for generic near-white); `--color-pure-white: #ffffff` (`--bg-secondary`, card surfaces only); `--color-ash: #e8e8ed`; `--color-apple-ink: #1d1d1f` (`--text-primary`); `--color-graphite: #707070` (`--text-secondary`); `--color-slate: #86868b`; `--color-charcoal: #333336`; `--color-smoke: #474747`; `--color-iron: #5b5b61`; `--color-electric-blue: #0071e3` (`--primary`, buy pill fill only); `--color-link-blue: #0066cc` (inline text links only); `--color-iridescent-spectrum: linear-gradient(60deg, rgb(8,148,255) 0%, rgb(201,89,221) 40%, rgb(255,46,84) 67%, rgb(255,144,3) 100%)` (decorative ring behind product only); semantic `--secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: `@media (prefers-color-scheme: dark)` and `.dark`; contrast-paired light-on-dark and dark-on-light across all surface layers
- shape: `--radius-sm: 18px; --radius-md: 28px` (cards/images); `--radius-lg: 980px` (pills), chips 999px (no container radius <18px); `--shadow-sm: none; --shadow-md: none` (flat, zero shadows); spacing base 4px (4,8,12,16,20,24,28,32,40,44,48,52,76,80,100,160px); section gap 120px; card padding 28px; `--spacing-gap: 10px`; page max-width 1440px; nav inner max-width 1024px
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-base`, `--font-display`, `--font-text` bound to Inter or Inter Tight (SF Pro Display/Text substitutes); all display headlines weight 600, lh 1.07
- scale: caption 12px/1.33/-0.22px (min visible size); body-sm 17px/1.47/-0.32px; body 20px/1.47/-0.2px; subheading 28px/1.14/-0.25px; heading-sm 32px/1.19/-0.16px (-0.005em); heading 56px/1.07/0.22px; heading-lg 72px/1.07/0.5px; display 96px/1.07/1.15px (+0.012em)
- icons: Google Material Symbols/Icons only (small inline arrow/play for links); no raw inline SVGs or local files

## COMPONENT OVERRIDES
- btn: Primary buy pill (`#0071e3` bg, `#ffffff` text 17px 400, 980px radius, 8px 16px padding, no border/shadow); Ghost pill (1px `#1d1d1f` border, 980px radius, transparent, `#1d1d1f` 17px 400 text, 10px 20px padding, hover fills `#1d1d1f` + white text); Inline link (17px 400 `#0066cc`, no underline, optional small inline arrow/play icon)
- card: `#ffffff` surface, 28px radius, no shadow, inner images 28px radius, subtle `translateY(-2px)` hover
- other: BEM naming; whitespace is the only section divider (no rules/borders)

## SECTIONS
- header: nav inner max-width 1024px
- hero: 100vh on fog canvas `#f5f5f7`; centered floating product visual (no frame/card/bg, optional iridescent light-ring behind product only); lower-left headline block with generous negative space: product name 21px weight 600 `#1d1d1f`, headline 56-80px weight 600 `#1d1d1f` lh 1.07, subtext 17px weight 400 `#707070`, price 17px `#1d1d1f` + buy pill 12px right + inline "Learn more" `#0066cc` link
- features: 3-column responsive card grid; 28px radius white cards, no shadow, 28px-radius image, 17-21px `#1d1d1f` caption
- how_it_works: 3 numbered steps; 32-56px heading, 17px `#707070` body, 80-120px vertical spacing
- testimonials: centered 20-28px quote, 17px `#707070` attribution, no card background, whitespace divider
- pricing: 3-column cards; middle tier highlighted via fog/white surface progression; buy pill + ghost CTA
- faq: flexbox accordion with CSS transitions and `aria-expanded`
- cta: centered 56-80px headline, subtext, buy pill + ghost button
- footer: dark translucent bar (`#1d1d1f` at 0.8 opacity); `#f5f5f7` 12px links in 4-column grid -> 1-col mobile; whitespace only, no borders/dividers

## DO / DONT
- do: `#0071e3` exclusively on buy/conversion pill; `#0066cc` exclusively on un-underlined inline links; surface layering `#f5f5f7` -> `#ffffff` -> `#e8e8ed`; 28px radius on cards/images, 980px pills, 999px chips; display weight 600 lh 1.07; body 17px 400 `#1d1d1f`/`#707070`; centered product visuals, lower-left hero copy
- dont: shadows, gradients, or elevation on cards/buttons; iridescent gradient on UI controls; `#0071e3` on text, borders, or icons; headlines <32px; visible text <12px; container radius <18px; decorative dividers/rules; stock photos, illustrations, or abstract graphics; mixing display and text font families
