# THEME: Midnight Terminal with Violet Beacons
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Midnight terminal meets luxury travel editorial; confident, expensive, slightly secretive (2am lounge with a single neon sign); full-bleed near-black canvas, single rationed Signal Violet flare, hairline dividers instead of shadows.
- brand: Invent fictional brand name, product, and English copy; never use "dope.security", its logo, trademarks, or product names.

## TOKENS
- light: optional light variant; use `#fefefe` (never `#ffffff`); enforce dark-on-light contrast pairing; expose `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`.
- dark: default theme; `--color-near-black`: `#090909` (void canvas, surface 0); `--color-nav-bg`: `rgba(51,50,72,0.7)` (surface 1); `--color-iron`: `#423738` (surface 2 wash); `--color-signal-violet`: `#af50ff` (surface 3 bloom, rationed: max 1 feature card glow, 1 filled action, 1 accent stroke per page); `--color-lavender-mist`: `#e1bdff` (contrast-safe text on violet); `--color-almost-white`: `#f7f9fa` (primary text + hairline border base at 10-20% opacity); `--color-soft-white`: `#f0f0f0` (stamped labels); `--color-steel`: `#828384` (muted text); `--color-graphite`: `#474747` (card-internal text); `--color-ash`: `#6b6b6b` (helper text + nav bottom border).
- shape: `--radius-sm`: `6px` (small controls); `--radius-md`: `8px` (buttons); `--radius-lg`: `19.2px` (cards); `--radius-pill`: `1584px` (pills); borders `1px` or `0.5px` solid `rgba(247,249,250,0.1-0.2)`; `--shadow-subtle`: `rgba(16,24,40,0.05) 0px 1px 2px 0px` (nav hairline only; all other box-shadows forbidden); spacing `4px` base (`--spacing-4` to `--spacing-160`), max-width `1200px`, section gap ~`120px`, card padding `40px`, element gap `16px`; `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts; `--font-base` / `--font-whyte-inktrap`: `Inter` or `General Sans` (substitutes Whyte Inktrap); `--font-whyte-inktrap-mono`: `JetBrains Mono` or `IBM Plex Mono` (substitutes Whyte Inktrap Mono); `--font-grandslang`: `Lora` italic or `Tiempos Headline` (substitutes GrandSlang italic).
- scale: caption `10px` w400 `1` lh `0.18em` tracking uppercase (Whyte Inktrap); body-sm `14px` w300 `1.5` lh; body `16px` w300 `1.5` lh; subheading `20px` w400 `1` lh `-0.01em`; heading-sm `32px` w400 `1.2` lh `-0.03em`; heading `48px` w400 `1.2` lh `-0.03em`; heading-lg `64px` w400 `1.2` lh `-0.03em`; section-stamp `74px` Mono w400 `0.9` lh `0.2em` tracking uppercase; display `88-146px` GrandSlang italic w300 `0.8` lh `-0.03em` (only 2-3 largest display moments, never below `32px`, never body/nav).
- icons: Google Material Symbols/Icons exclusively (no raw inline SVGs or local files); minimal line glyphs in `#f7f9fa`; footer uses `+` and heart icons.

## COMPONENT OVERRIDES
- btn: Filled Action (`#090909` bg, `1px solid #f7f9fa`, `8px` radius, `16px` pad, white text, Whyte Inktrap `16px` w400); Ghost Pill (`rgba(237,195,196,0.05)` bg, borderless, `1584px` radius, `20px 32px` pad, `#f7f9fa` text); Compact Outlined (`rgba(247,249,250,0.08)` bg, `1px solid #f7f9fa`, `6px` radius, `9px 15px` pad).
- card: Hero Boarding Pass (`19.2px` radius, `rgba(237,195,196,0.05)` fill, `1px` white border, `40px` pad, "Boarding Pass" label, origin->destination line, heading, 2 pill CTAs); Comparison Card (`19.2px` radius, gradient/violet bloom bg, `40px` pad, no border/shadow, oversized faint `01`-`04` behind label, `vs. Competitor ->` link, connected by horizontal route line with circular nodes); Feature Row Card (transparent bg, `19.2px` radius, `0` pad, left `Learn More` link, right `18px` w400 copy); Violet Bloom Card (`#af50ff` fill, `19.2px` radius, `40px` pad, max 1 per page).
- other: frosted fixed nav bar + zero-padding coordinate footer; no box-shadows outside nav hairline.

## SECTIONS
- header: fixed top frosted bar, `rgba(51,50,72,0.7)` bg, `backdrop-filter: blur(10px)`, `1px solid #6b6b6b` bottom border; left wordmark (Whyte Inktrap w500); center nav items (`12px` uppercase `0.07em` tracking); right 2 buttons + theme toggle.
- hero: full-viewport dark twilight sky photograph; left col: GrandSlang italic `146px` + Whyte Inktrap `64px` w400 + GrandSlang italic closing phrase + `20px` w300 muted subhead; right col: Hero Boarding Pass card with 2 pill CTAs.
- features: stamped `74px` Mono uppercase (`0.2em` tracking) heading above 3 Feature Row Cards with `Learn More` links; iconographic line glyphs only after hero.
- how_it_works: stamped heading above 3 numbered steps with descriptions (optional Comparison route-line / `01`-`04` motif).
- testimonials: dark-aesthetic quote cards with hairline borders.
- pricing: 3 tier cards with feature lists and CTA buttons.
- faq: Q&A accordion with hairline dividers.
- cta: single Violet Bloom Card (`#af50ff` fill, `#e1bdff`/`#f7f9fa` contrast-safe text) with headline + CTA.
- footer: coordinate footer; full-bleed dark band, no fill, `0` padding; left `+` icon, `Fly Direct` & product labels (`14px`), secondary links; right live GPS coordinate + heart icon.

## DO / DONT
- do: default to dark mode; ration `#af50ff` strictly (1 feature glow, 1 filled action, 1 accent stroke max); use `1px`/`0.5px` `#f7f9fa` (10-20% opacity) hairlines; limit photography to 1 hero twilight sky image.
- dont: reference "dope.security" or its products/logos; use `0px` or `4px` button radii; use `#af50ff` for borders, text, or body backgrounds; add box-shadows beyond the nav hairline; use GrandSlang italic below `32px` or in body/nav; use multi-column or centered body copy.
