# THEME: Vetric
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: editorial, ultra-flat white paper aesthetic with sharp 1px borders, serif display headlines + geometric sans UI, zero drop shadows, and a 4-color iridescent prism gradient confined to full-bleed washes and hero glass refraction
- brand: strictly fictional brand name, product, logo, and English copy; NEVER use "Vetric", its logo, trademarks, or product names

## TOKENS
- light: `--color-midnight-ink:#090a1e` (primary text, filled CTA); `--color-paper-white:#ffffff` (use `#fefefe` if near-white needed over tinted surface); `--color-ash-border:#e0e0e0`; `--color-carbon-nav:#222222`; `--color-mist-blue:#c3dae3` (alt 1px border); `--color-pure-black:#000000` (never body text); prism hues `--color-prism-blue:#2969ff`, `--color-prism-pink:#f75cc3`, `--color-prism-yellow:#ffd363`, `--color-prism-green:#5ab040`; pastel washes `--color-cream-wash:#fffdea`, `--color-mint-wash:#eaffed`, `--color-blush-wash:#fff3fb`, `--color-sky-wash:#e5f5ff`; `--color-prism-gradient:linear-gradient(90deg,#f75cc3,#2969ff,#ffd363,#5ab040)`
- dark: `.dark` and `@media (prefers-color-scheme:dark)`; invert light canvas/text while maintaining Midnight Ink / Paper White contrast pairing and zero drop shadows
- shape: `--radius-sm:7px`; `--radius-md:7px`; `--radius-lg:24.5px`; NO drop shadows/glows/elevation (flatness intentional, 1px `#e0e0e0` or `#c3dae3` borders only); `--spacing-4:4px`, `--spacing-28:28px`, `--spacing-44:44px`, `--spacing-48:48px`, `--spacing-56:56px`, `--spacing-88:88px`, `--spacing-gap:14px`; container `max-width:1200px`; section gaps `80px+`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`; Tailwind CSS or `@layer`/`@apply` mapped to tokens

## TYPOGRAPHY & ICONS
- fonts: `--font-noto-serif:'Noto Serif'` (Google Fonts, 400/500) for headlines ONLY; `--font-manrope:'Manrope'` (Google Fonts, 400/500/600/700) for UI/body
- scale: Hero display `77px` Noto Serif (`-0.05em` tracking); primary headlines `49-77px` Noto Serif; step titles `26-35px` Noto Serif; card titles `19-23px` Noto Serif/Manrope; body `16-19px` Manrope (`18px` hero subtext, `14-16px` compact card/nav); eyebrows `11px` Manrope weight 500, `0.06em` tracking, all-caps
- icons: Google Material Symbols/Icons only; flat single-weight outlines in Midnight Ink or single prism accent (never multicolor filled sets)

## COMPONENT OVERRIDES
- btn: Primary `#090a1e` bg, `#ffffff` text, Manrope 500 `14-16px`, `padding:11px 28px`, `7px` radius, borderless; Ghost secondary transparent bg, 1px `#090a1e` or `#e0e0e0` border, `#090a1e` text, `7px` radius; NO `9999px` pill buttons
- card: Feature Card (Compact) `#ffffff` bg, 1px `#e0e0e0` border, `7px` radius, `18-25px` pad, top-left 20-24px monochrome outline icon, title 19-23px, body 14-16px, 3-bullet list; Tinted Pastel Card `#fffdea`/`#eaffed`/`#fff3fb`/`#e5f5ff` bg, 1px border tinted to matching prism hue, `7-24.5px` radius, `25-28px` pad
- other: minimal abstract imagery only (no people/office/device photos)

## SECTIONS
- header: `#ffffff` bg, 1px bottom border, `64-72px` tall, no fill/shadow/sidebar/mega-menu; left blue diamond + fictional wordmark; right 4-5 links (`Products ▾`, `Use Cases`, `About`, `Careers`) in Manrope 14-16px 500 Midnight Ink
- hero: centered on `#ffffff`; Noto Serif `77px` display (`-0.05em`), `18px` Manrope subtext, Primary + Ghost CTA pair, single large faceted translucent glass-diamond/prism graphic refracting pink/blue/yellow/green into white (sole hero artwork)
- features: "We Do the Heavy Lifting" + 11px all-caps eyebrow; 3 Compact Feature Cards in 2-col grid (3rd wraps)
- how_it_works: 3 Borderless Feature Rows (collapse to col on mobile); icon above, Noto Serif 26-35px title, Manrope 16-18px body
- testimonials: flat cards on `#ffffff` with 1px borders, no shadows
- pricing: 3 tiers; 1 highlighted (Midnight Ink fill or prism border), 2 standard; feature lists + CTAs
- faq: keyboard-accessible accordion with `aria-expanded`
- cta: full-width Prism Gradient Banner (`#f75cc3` -> `#2969ff` -> `#ffd363` -> `#5ab040`) with feathered edges, centered headline + subtext + CTA
- footer: secondary link columns, muted gray text, no shadow
- extra: Logo Strip (`TRUSTED BY` 11px all-caps eyebrow + horizontal row of ~24px monochrome/muted `#222`/`#e0e0e0` wordmarks, `35-42px` gaps); Comparison Split Section (full-bleed 2-col: left `#ffffff` w/ scattered floating/overlapping pill/tag chips, right full-bleed iridescent gradient w/ white-tinted supporting text); Tinted Pastel Cards (3-4 accent-keyed cards in cream/mint/blush/sky)

## DO / DONT
- do: pair Noto Serif 49-77px headlines with Manrope 16-19px body; pull accents strictly from 4 prism hues; use iridescent gradient only as full-bleed feathered wash or behind hero prism; separate surfaces with 1px `#e0e0e0`/`#c3dae3` borders
- dont: zero drop shadows/glows/elevation; no `9999px` pill buttons; no multicolor filled icons; no body text directly on iridescent gradient without white scrim; no Noto Serif for body/UI; no `#000000` body text; no people/office/device photos; no alternating background bands
