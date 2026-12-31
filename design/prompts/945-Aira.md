# THEME: Aira
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: editorial-monochrome Sunday-broadsheet-at-midnight; paper-quiet bone-white canvas, hairline ink borders, deep-obsidian inverted showcase blocks, warm photography
- brand: invent fictional brand name, product, and English copy; never use "Aira", its logo, trademarks, or product names

## TOKENS
- light: `--color-bone-white: #fafafb` (level 0 canvas, card surfaces, button text, input fills; never pure white; `#fefefe` where near-white needed); `--color-cloud: #ededed` (level 1 elevated cards); `--color-ash-gray: #e3e3e3` (level 2 badges, input borders, tags); `--color-fog: #cbcbcb` (disabled/low-emphasis outlines); `--color-stone: #70706f` (secondary text, helper copy, muted icons, eyebrows); `--color-slate: #444444` (mid-weight button borders); `--color-graphite-ink: #2c2c2b` (primary borders, hairlines, link underlines, heading accents); `--color-deep-coal: #1f1f1f` (high-contrast neutral action fill); `--color-obsidian: #111111` (level 3 inverted surfaces, max-weight text, dark hero overlays, icon strokes); `--color-press-black: #080808` (hardest text/button fills); semantic `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: `@media (prefers-color-scheme: dark)` and `.dark`; contrast-paired (15:1+ required before light-on-light or dark-on-dark)
- shape: cards 16px (dark inverted feature cards 22px), badges/buttons 999px pill, images/inputs 8px; shadows: lg `rgba(0,0,0,0.08) 0px 1px 20px 3px`, xl `rgba(0,0,0,0.18) 0px 20px 60px 0px, rgba(0,0,0,0.08) 0px 4px 16px 0px` (phone mockup soft shadow only); spacing base 4px (4,8,12,16,20,24,32,36,40,56,64,80,120,192px); max-width 1200px; section gap 80px; card padding 24px; element gap 8px
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-display` Fraunces (400/600, 36/48/56/66px, lh 1.00-1.20, tracking -0.020em at 66px -> -0.007em at 14px, always negative; Gestura substitute); `--font-base` Inter (400/500/600/700, 10/12/13/14/15/16/18/72px, lh 1.20-1.50 body / 0.80-1.00 oversized utility, tracking -0.060em at 72px -> -0.009em at 16px, +0.140em uppercase eyebrows)
- scale: caption 12px/1.4/0.14px; body-sm 14px/1.4/-0.01px; body 16px/1.5/-0.009px; subheading 20px/1.4/-0.015px; heading-sm 30px/1.2/-0.02px; heading 36px/1.2/-0.02px; heading-lg 48px/1.15/-0.015px; display 66px/1.0/-0.02px
- icons: Google Material Symbols/Icons only; no inline SVGs or local files

## COMPONENT OVERRIDES
- btn: all 999px pills; Filled pill (`#111111` bg, `#fafafb` text, Inter 14-16px 500, 10px 20px padding, no shadow/border); Outlined pill (transparent, 1px `#cbcbcb` light or `#fafafb` on dark hero, matching text, Inter 14-16px 500, 10px 20px padding); Dark inverted pill (`#1f1f1f` bg, `#fafafb` text, 12px 24px padding)
- card: dark inverted feature card (`#111111` bg, 22px radius, 48px padding, holding centered white phone mockup card 16px radius, 60px internal padding, layered shadow); elevated `#ededed` testimonial cards with `#2c2c2b` hairline borders
- other: pair every serif headline with 12px Inter +0.14em uppercase `#70706f` eyebrow; hover only underline or 1-shade border darken

## SECTIONS
- header: transparent over hero, transitions on scroll to `#fafafb` with 1px `#ededed` bottom border; logo left; centered nav links 14px Inter 500 `#fafafb`/`#1f1f1f` 32px gap; right cluster outlined "Sign in" + filled fictional-CTA pill 8px apart
- hero: full-bleed warm photo bg + dark overlay; left ~40%: 12px Inter 500 +0.14em uppercase `#70706f` eyebrow, 66px Fraunces 400 `#fafafb` -0.02em lh 1.00 headline, 18px Inter 400 `#fafafb` lh 1.50 body, horizontal filled + outlined pills 8px gap; right ~50%: phone mockup with `0 20px 60px rgba(0,0,0,0.18)` shadow
- features: 3 dark `#111111` cards (22px radius, 48px padding) on light canvas; each holds centered white phone mockup card (16px radius, 60px internal padding, layered shadow) + eyebrow + serif headline + body
- how_it_works: 3 steps in centered stack (eyebrow -> serif headline -> body -> single input), 80-120px vertical breathing room; numbered with Google Material Icons
- testimonials: light section; `#ededed` cards, `#2c2c2b` hairline borders, serif quote headline, Inter attribution
- pricing: 3 tiers; dark `#111111` inverted card for featured tier; hairline borders; pill CTAs; zero chromatic accents
- faq: flexbox accordion, hairline dividers, CSS transitions
- cta: dark `#111111` inverted section, Fraunces headline, filled pill button
- footer: secondary links Inter 14-16px, 1px `#2c2c2b` underline on hover, no blue links

## DO / DONT
- do: Fraunces for 36-66px display with negative tracking paired with 12px Inter +0.14em `#70706f` eyebrows; 999px pills on all buttons/badges; `#1f1f1f`/`#111111` fills with `#fafafb` text; invert surface contrast for major blocks; Inter 14-16px 400-500 for body/nav/inputs; photography carries warmth
- dont: blue/green/red/chromatic accents or blue links; Inter headlines >24px; shadows to separate same-surface cards (use hairlines or inversion); square/4-8px radius on buttons/badges; bright/saturated hovers; light-on-light or dark-on-dark without 15:1+ contrast; gradients, glows, or colored blurs (only phone-mockup soft shadow allowed)
