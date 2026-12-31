# THEME: Merlin
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: airy paper-white editorial SaaS; top atmospheric sky-to-neutral gradient wash; monochrome surface chrome with single signal-green CTA and handwritten script annotation accent
- brand: invent fictional brand name, product, English copy; forbid "Merlin", its logo, trademarks, or product names

## TOKENS
- light: `--color-paper-white: #f5f5f4` (page canvas, never pure white, never invert; `#fefefe` where near-white needed); `--color-card-snow: #ffffff` (cards, nav capsule); `--color-blush-mist: #fdf8f7` (accent surface); `--color-ink-black: #000000` (headings, strong borders); `--color-body-charcoal: #1c1d1f` (body text, ghost/outline btns); `--color-steel-gray: #6a6b6c` (icons, muted UI); `--color-graphite: #808080` (muted headings, tertiary text, trust logos); `--color-ash: #aaaaaa` (light borders, disabled text); `--color-hairline: #cccccc` (dividers); `--color-mist: #dddddd` (card borders); `--color-cloud: #eeeeee` (soft outlines); `--color-signal-green: #34c759` (primary CTA + handwritten annotations only); `--color-link-blue: #3575f8` (inline links only); `--color-dawn-wash: linear-gradient(180deg, rgb(150,223,255) 0%, rgb(237,237,237) 58.17%, rgb(221,221,221) 100%)`
- dark: define `.dark` and `@media (prefers-color-scheme: dark)` preserving light/dark contrast pairing
- shape: `--radius-sm: 12.5px` (inputs min); `--radius-md: 20px` (cards min); `--radius-lg: 30px`; `--radius-pill: 100px` (all buttons, nav capsule); `--shadow-subtle`, `--shadow-sm`, `--shadow-xl` (nav capsule `rgb(238,238,238) 0px 3px 8px 0px`; product mockup card `40px 60px` deep shadow only; standard cards no shadow, 1px `#eeeeee`/`#dddddd` hairline border); `--spacing-gap`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Inter', sans-serif` (Google Fonts weights 300, 400, 500, 600); second voice only handwritten script annotation in `#34c759` (~20px) with curved arrow connectors
- scale: display headlines 60-70px weight 400 (never 700), tracking -0.031em to -0.043em, line-height 1.13; feature statement 25px weight 500; buttons 14px weight 400/500; uppercase labels 9-10px weight 500 tracking +0.036em
- icons: Google Material Symbols/Icons; no raw inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: all `100px` pill radius; primary CTA fill `#34c759`, text `#ffffff`, Inter 14px/500, padding 10px 20px, no border; ghost text transparent, no border, text `#1c1d1f`, Inter 14px/400; outline sign-up transparent, 1px `#1c1d1f` border, 100px radius, text `#1c1d1f`, Inter 14px/500
- card: `#ffffff` fill, `20px` radius, no box-shadow, 1px `#eeeeee`/`#dddddd` hairline borders; product mockup card gets `40px 60px` deep shadow (sole dramatic elevation)
- other: inputs min `12.5px` radius; floating nav capsule bottom-center fixed `24px` from bottom, `#ffffff` pill `100px` radius, shadow `rgb(238,238,238) 0px 3px 8px 0px`

## SECTIONS
- header: bottom-center fixed floating nav capsule (`24px` from bottom): logo icon, ghost text links (Pricing, Manifesto), Login ghost text, outlined Sign-up button, theme toggle
- hero: center-aligned stack on `#f5f5f4` canvas with `--color-dawn-wash` gradient bleed at top; 60-70px headline, subtext, `#34c759` CTA, social proof badge (`#34c759` dot + "7,000+ users")
- features: 3 cards (icon, title, description; 20px radius, no heavy shadow); plus left-aligned max-width 600px feature statement block (no card chrome, `#34c759` ~20px handwritten script annotation + curved arrow above bold Inter 25px/500 statement)
- how_it_works: 3 steps (number, title, description)
- testimonials: quote cards with author name and role
- pricing: 3 tiers with feature lists and CTA buttons
- faq: accordion questions and answers
- cta: centered headline + primary `#34c759` button
- footer: secondary links, logo, copyright
- extra: trust logo bar ("Used by professionals at" in Inter 10px/500 uppercase `#808080` tracking 0.036em + 5 grayscale logos in `#808080`, ~20px gap)

## DO / DONT
- do: keep `#f5f5f4` canvas and `#ffffff` cards; use `#34c759` strictly for primary CTA, social dot, and handwritten annotations; use 100px radius on all buttons and nav capsule; reserve +0.036em uppercase tracking for 9-10px labels; keep display headlines weight 400
- dont: invert canvas/card colors; use Dawn Wash as a section divider; add extra greens or chromatic accents; apply box-shadow to standard cards or weight 700 to display headlines; use radii below 12.5px (inputs) or 20px (cards)
