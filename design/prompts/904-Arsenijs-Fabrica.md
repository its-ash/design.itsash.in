# THEME: Arsenijs Fabrica
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: editorial beauty spread under gallery lights; expansive white canvas, whisper-weight display type, compact spacing, single vivid orange accent
- brand: fictional beauty/skincare brand; invent fictional name, products, and copy; never use "Arsenijs Fabrica" or real trademarks/product names

## TOKENS
- light: `--color-ember-orange:#f15730` (`--primary`, filled CTA); `--color-tangerine-blaze:#f7651a` (`--secondary`, promo surfaces, btn hover, nav badges); `--color-apricot-whisper:#ff8562` (card borders, link underlines, icon strokes); `--color-graphite-black:#111111` (`--text-primary`, `--border-default`, announcement bar); `--color-inkwell:#0d1717` (headings, nav); `--color-pure-white:#ffffff` (`--bg-primary`, `--bg-secondary`, card surfaces, text on dark/orange); `--color-mist-gray:#eeeeee` (soft borders on white); `--color-smoke:#818181` (`--text-secondary`, captions, stat labels)
- dark: full dark token set under `@media (prefers-color-scheme: dark)` and `.dark` preserving contrast pairings
- shape: max-width `1280px`; compact spacing scale `4,5,8,9,10,12,13,15,20,24,25,30,40,50,90px`; section-gap `80px`; card-padding `20px`; element-gap `10px`; radius tags `30px`, inputs `30px`, cards `10px`, images `15px`, avatars `3000px`, buttons `600px` (pill); zero box-shadows (depth via borders and color only)
- motion: `transition: var(--transition-normal)` on all state changes, respect `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Onest',Inter,'General Sans','DM Sans',sans-serif` (weights `200,300,400,500,600,800`, sole typeface); display `>=48px` at weight `200-300` with aggressive negative tracking (`-0.019em` at `14px` scaling to `-0.091em` at `152px`); body/UI `400-500`
- scale: caption `12px`; body-sm `14px`; body `16px`; subheading-sm `20px`; subheading `23px`; heading-sm `32px`; heading `48px`; heading-lg `52px`; display `152px`; line-heights `0.90-1.60`
- icons: Google Material Symbols (`1.5px` line-art feel for nav/trust icons); no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: primary pill (`#f15730` bg, `#ffffff` text, `600px` radius, `15px 40px` padding, Onest `500 14px`, hover `#f7651a`); ghost/white pill (`#ffffff` bg, `#111111` text, same radius/padding); on-orange modal submit (`#ffffff` bg, `#f15730` text, `600px` radius, `15px 48px` padding, Onest `500 16px`)
- card: Outlined Product Card (`#ffffff` bg, `1.5px` `#ff8562` border, `10px` radius, `20px` padding, no shadow, full-width image, title Onest `500 16px #0d1717`, price/CTA Onest `400 14px #111111`)
- other: inputs `30px` radius; Stat Callout (Onest `200 152px #111111`, lh `0.90`, tracking `-13.83px`, Onest `400 14px #818181` label beneath, no bg/border); Feature Row trust signals (inline `20px` `#111111` line-art icon + `10px` gap + Onest `400 14px`, `40px` between items, no bg/border); Email Capture Modal (`#f7651a` bg, `10px` radius, `~480px` wide, `rgba(0,0,0,0.6)` backdrop, heart icon + `32px` Onest `300` italic white header, `16px` white body, transparent input `2px` white border / `30px` radius / `13px 20px` padding / white placeholder, white pill submit, `~20px` `2px` white-stroke close X top-right `16px` margin)

## SECTIONS
- header: full-bleed `~32px` announcement bar (`#111111` bg, `#ffffff 11px` Onest `400` centered) + sticky `#ffffff` `~64px` nav (zero shadow, Onest `600` tight uppercase wordmark left, `14px #0d1717` links `24px` gaps, utility `~20px` `1.5px` line-art icons right `20px` gaps + optional `#f7651a` badge with `9px` white text)
- hero: asymmetric full-bleed product photo bg; bottom-left Onest `200 52px #0d1717` headline (lh `1.00`, tracking `-2.91px`) + white pill CTA; right-side floating `#818181` annotations
- features: 3-column grid of `#ff8562`-outlined product cards (plus Stat Callout / inline trust Feature Row)
- how_it_works: 3 steps
- testimonials: cards or quotes
- pricing: 3 tiers
- faq: accordion
- cta: `#f7651a`/`#f15730` orange surface or `#ffffff` with primary `#f15730` pill btn
- footer: secondary links on dark or white surface

## DO / DONT
- do: favor asymmetric compositions (center only hero overlay text and modal content); maintain `80px` section gaps; keep display sizes `>=48px` at whisper weights `200-300` with tight negative tracking
- dont: never add box-shadows anywhere; never use "Arsenijs Fabrica" branding or inline SVGs
