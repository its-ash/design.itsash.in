# THEME: Clipdrop-Style Editorial AI Image Editor
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: editorial minimalist AI image-editing showcase on bone `#ededed` canvas; flat zero-shadow system with `1px` hairline borders, Newsreader/GT Sectra display serifs paired with Inter UI, full-bleed photography, and transparency checkerboard hero graphic
- brand: fictional AI image-editing product; invent original brand name, product name, and all English copy; never use "Clipdrop", "Jasper", or any real trademark/logo/product name

## TOKENS
- light: `--color-cobalt-signal:#1c60f6` (only filled CTA bg); `--color-ember-vermillion:#fa4028` (brand wordmark accent / single-point accents); `--color-midnight-ink:#24355c`; `--color-periwinkle-mist:#c9d7f5`; `--color-bone:#ededed` (dominant page canvas + `1px` hairlines; never pure white canvas); `--color-ink-black:#000000`; `--color-charcoal:#2d2d2d`; `--color-graphite:#404040`; `--color-slate:#767676`; `--color-frost:#dddddd`; `--color-ash:#8f8f8f`; `--color-onyx:#171717`; `--color-paper-white:#ffffff` (lifted card surface; `#fefefe` where near-white needed); map mandatory semantic tokens with strict contrast pairing
- dark: `.dark` + `@media (prefers-color-scheme: dark)` (`localStorage` persisted); invert canvas to `#171717`/`#0f0f12`, card surface `#242424`, text `#ededed`/`#ffffff`, borders `#333333`; keep cobalt `#1c60f6` (contrast-adjusted if needed) and ember `#fa4028`
- shape: base `4px`, comfortable density; spacing `4,8,12,16,20,24,28,32,64px`; max-width `1200px` centered; section gap `64-80px`; card padding `20-24px`; element gap `8-12px`; `--radius-sm:8px` (links), `--radius-md:12px` (small buttons), `--radius-lg:16px` (cards/images/media), `9999px` (buttons/tags/pills); `--shadow-sm:none; --shadow-md:none` (flat zero-shadow system); `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; respect `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-base` `Inter` (`400,500,600,700`) for body/UI/buttons/captions; editorial serif `Newsreader` (GT Sectra substitute, weight `400`) strictly for section/page headlines
- scale: caption `12px/1.5`; body-sm `14px/1.5`; body `16px/1.4`; subheading `20px/1.2`; heading `60px/1.1` tracking `-1.2px`; display `96px/1.1` tracking `-1.92px`
- icons: Google Material Symbols minimal outlined/duotone (`16-20px`, single-stroke) in `#24355c` Midnight Ink or `#767676` Slate; zero inline SVG, zero illustrations/3D/abstract decorative graphics

## COMPONENT OVERRIDES
- btn: Cobalt Primary (`9999px` pill, `#1c60f6` bg, `#ffffff` text, Inter `500` `14-16px`, `12x20` or `14x24` padding, only filled CTA, max 1 per section/viewport); Ghost Outline (`9999px` pill, `1px #ededed` border, `#2d2d2d` text, `12x20` padding); Periwinkle Soft (`9999px` pill, `#c9d7f5` bg, `#24355c` text); destructive actions use cobalt/neutral extensions (no green/red semantic colors)
- card: Tool Card (`#ffffff` surface, `16px` radius, no border/shadow, full-bleed lifestyle/product photo via `picsum.photos` clipped to `16px` with zero image padding, `20-24px` text-block padding, Inter `600` `16px #2d2d2d` title with `16-20px #24355c` icon prefix, Inter `400` `14px #404040` desc, hover `translateY(-2px)`); Hero Visual Card (`16px` radius container with CSS `repeating-linear-gradient` checkerboard transparency grid, white `48-60px` editorial serif overlay, centered circular play button)
- other: FAQ Accordion Row (full-width, transparent bg, `1px #ededed` bottom border, Inter `500` `16px #2d2d2d` question, `#767676` chevron left, `12-16px` vertical answer padding); Editorial Section Heading (serif `60px` `400` `-1.2px` tracking `#2d2d2d`, centered); Icon Prefix Tag (Inter `600` `16px`, `4-8px` gap, `#24355c` icon `16-20px`)

## SECTIONS
- header: sticky, `#ededed` bg, no border, `64-80px` height; left: fictional brand logo with accent word in `#fa4028`; center/right: Inter `500` `14px #2d2d2d` links; far right: Ghost Outline sign-in/up button + theme toggle
- hero: centered `96px` weight `400` `-1.92px` tracking `#2d2d2d` editorial serif headline + body subheadline + single Cobalt primary CTA + full-width Hero Visual Card (checkerboard transparency grid, white `60px` overlay text, centered play button)
- features: editorial heading + 3-column Tool Card grid (`24-32px` gutters) with full-bleed photos, icon prefix, title, description
- how_it_works: 3 responsive steps (number/icon, title, description)
- testimonials: 2-3 quote cards (`#ffffff` surface, `16px` radius, author name/role)
- pricing: 3 tiers (`#ffffff` surface, `16px` radius; Cobalt primary CTA on recommended tier, Ghost on others; optional monthly/annual toggle)
- faq: editorial heading + centered single-column stack of FAQ Accordion Rows
- cta: centered editorial serif headline + single Cobalt primary button
- footer: `#ededed` canvas bg, no border; Product/Company/Resources/Legal links, Material Symbols social icons, copyright

## DO / DONT
- do: use editorial serif `60-96px` strictly for section/page headlines; keep `#1c60f6` as the only filled button bg (max 1 per section/viewport); `16px` radius on cards/media and `9999px` on buttons/tags/pills; `#ededed` canvas with `#ffffff` only on lifted cards; `#fa4028` only on wordmark/single-point accents; `1px #ededed` hairlines for dividers
- dont: never use serif for body/UI/buttons; never introduce green/red semantic colors; never add drop shadows; never use `9999px` on cards/images; never fill large surfaces with `#c9d7f5`; never set body copy in `#000000` (use `#404040`/`#2d2d2d`); no form validation/popup logic beyond UI state unless requested
