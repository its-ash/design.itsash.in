# THEME: Pop Site
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Swiss-modern consumer link-in-bio builder; crisp near-white canvas, 1px charcoal borders, monumental tight-tracked display type, single electric blue CTA accent, zero host gradients.
- brand: Fictional brand name, product, domain suffix (replacing `.pop.site`), and English copy; never use "Pop Site", "pop site", or real trademarks/logos.

## TOKENS
- light: `--color-page-white:#fefefe` (use instead of pure white); `--color-ink-black:#000000`; `--color-charcoal:#171717`; `--color-granite:#5e5e5e`; `--color-slate:#6e6e73`; `--color-mist:#d2d2d7`; `--color-wash-blue:#e3eeff`; `--color-signal-blue:#3b82f6`; `--color-link-blue:#6ea5ff`; preview surface `#f5f5f7`; primary hover `#2f6fd6`; map `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; light bg pairs with dark text.
- dark: Invert bg/text tokens under `@media (prefers-color-scheme: dark)` and `.dark` so dark bg pairs with light text; preserve `#3b82f6` CTA contrast.
- shape: `--radius-sm:8px`, `--radius-md:22px`, `--radius-lg:9999px` (tertiary btn `26px`, inner phone content `18-20px`); `--shadow-sm:0 2px 8px rgba(0,0,0,0.08)` (max host shadow); phone frame shadow `0 20px 40px rgba(0,0,0,0.12)` (frames only); max-width `1200px`, section gap `80px`, card pad `20px`, element gap `12-16px`, base `4px`, spacing `--spacing-gap`, `--spacing-8..--spacing-120`; `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; card hover `translateY(-2px)`; active `scale(0.97)`.

## TYPOGRAPHY & ICONS
- fonts: `--font-base`: Satoshi (substitutes Inter, General Sans, Switzer); `--font-inter`: Inter (inputs); `--font-system-ui`: system-ui fallback.
- scale: `--text-caption:12px/1.2`; `--text-body:15px/1.4`; `--text-subheading:21px/1.3/-0.63px`; `--text-heading:53px/1.2/-2.44px`; `--text-display:93px/1.0/-4.65px`; `--text-display-xl:120px/0.9/-7.08px`; negative tracking tightens at 53px+; section headings 53-93px weight 700, lh `1.0-1.1`.
- icons: Google Material Symbols/Icons only; left nav wordmark includes `*` asterisk.

## COMPONENT OVERRIDES
- btn: Primary pill: `#3b82f6` bg, `#ffffff` text, Satoshi 500 15px, radius `9999px`, pad `12px 24px`, no border, hover `#2f6fd6`, min `44x44px`. Secondary pill: `#ffffff` bg, `1px #171717` border, `#171717` text, radius `9999px`, pad `10px 20px`. Tertiary rounded: radius `26px`, secondary colors.
- card: White surface, `8px` radius, `1px #171717` border, `20px` pad; top phone-screen preview image (`8px` radius, `#f5f5f7` surface), title Satoshi 500 21px `#000000`, description Satoshi 400 13px `#5e5e5e`; 3-col grid.
- other: Inline claim form: white pill (`9999px`), `1px #171717` border, borderless `'yourname'` input (15px 400), fictional suffix badge as secondary btn, primary blue CTA. Social proof pill: centered, `9999px` radius, `1px #d2d2d7` border, Satoshi 13px 400, bolded brand name. Phone preview frame: black-bordered, `22px` outer radius, `18-20px` inner radius. Section heading block: centered Satoshi 700 53-93px `#000000`, subhead 15-21px 400 `#5e5e5e`, `'See all below'` `#3b82f6` link, `40-60px` vertical margins. Floating action widget: `40px` circle `#171717` bg, white icon, absolute bottom-right.

## SECTIONS
- header: White bg, no border/shadow; left wordmark Satoshi 700 ~18px with `*`; right text-only links Satoshi 400 13-15px spaced `13px` + `'Create Account'` and `'Log In'` text links (no bg buttons).
- hero: Centered social proof badge; monumental Satoshi display headline (`93-120px`); subhead; inline claim form; fanned/overlapping iPhone-proportion phone carousel (`22px` radius, black borders, shadow `0 20px 40px rgba(0,0,0,0.12)`).
- features: Centered section heading block + 3-column showcase card grid with phone-screen previews.
- how_it_works: 3 steps.
- testimonials: User quotes/reviews.
- pricing: 3 tiers.
- faq: Accordion Q&A.
- cta: Final CTA section.
- footer: White bg, `22px` top radius on inner blocks, Satoshi 400 13px `#5e5e5e` links, minimal columns, no heavy bg.

## DO / DONT
- do: Reserve `#3b82f6` solely for primary CTAs and active link states; build depth via borders/radii; keep section headlines >=53px; max 1 primary blue button per viewport.
- dont: No drop shadows on cards/buttons/sections (only on hero phone frames); no gradients on host page; no serif/mono/decorative fonts; no `#3b82f6` on icons/decorations/backgrounds.
