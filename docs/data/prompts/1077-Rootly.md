# THEME: Rootly-Inspired
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: near-monochrome light-theme design; barely-tinted off-white canvas (`#fbfaff`) under crisp white cards, near-black (`#100f12`) structural heavy-lifting, single vivid violet (`#8d6fde`) accent in thin strokes only; whisper-thin 200-weight display headlines + 500-weight UI copy; full-pill (`1440px`) interactive controls
- brand: fictional brand, product, and English copy only; never use "Rootly", its logo, trademarks, or product names

## TOKENS
- light: `--color-ink:#100f12` (primary text, dominant borders, filled CTA, badge borders); `--color-snow:#fbfaff` (page canvas, never pure white; `#fefefe` where near-white needed); `--color-paper:#ffffff` (card surfaces); `--color-graphite:#44434e` (mid borders, secondary emphasis); `--color-slate:#65646e` (body text, helper copy); `--color-mist:#787685` (muted text, form outlines); `--color-lavender-wash:#ebe5ff` (soft highlights, tag fills); `--color-lilac-edge:#d9cffa` (input borders, tag outlines, hairlines); `--color-iris:#8d6fde` (brand accent: strokes, icons, outlined actions); `--color-amethyst:#4a3e8a` (pressed accent, linked labels); `--color-dawn-viol:linear-gradient(112deg, rgb(119, 72, 246), rgb(245, 187, 195) 80%)` (hero gradient); `--color-rose-drift:#f5bbc3` (gradient terminus); semantic `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` class; maintain light-on-dark / dark-on-light contrast pairing across all surfaces
- shape: `--radius-sm:6.92px`; `--radius-md:17.3px`; `--radius-lg:34.6px`; `--radius-pill:1440px`; `--shadow-sm`, `--shadow-md`, `--shadow-hero`, `--shadow-floating`, `--shadow-phone` (shadows on floating product artifacts only); `--spacing-gap`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-base` bound to Google Font `Inter` (substitute for Ppmori), weights `200, 500, 600` only
- scale: `--text-caption:10px` (ls `-0.009em`); `--text-body:14px` (ls `-0.010em`); `--text-heading:31px` (ls `-0.013em`); `--text-display:52px` (ls `-0.015em`); corresponding line-heights
- icons: Google Material Symbols/Icons; feature icon in `#8d6fde`, `12px` nav chevron; forbid raw inline SVGs and local icon files

## COMPONENT OVERRIDES
- btn: `1440px` pill radius on all variants; Filled CTA (`#100f12` bg, `#ffffff` text, `9px 21px` or `14px 21px` padding); Ghost Secondary (transparent, `#100f12` text); Outlined Brand (`1.5px` `#8d6fde` border/text, pressed `#4a3e8a`); Top Nav Login (ghost, `1px` `#ffffff` border, pressed fills `#ebe5ff`)
- card: `17.3px` radius, `#ffffff` bg, `1px` `#ebe5ff` or transparent border, `28px` padding, `31px` w200 headline, `14-16px` w500 `#65646e` body, optional `#8d6fde` icon; defined by `#ebe5ff`/`#d9cffa` `1px` borders, no drop shadows
- other: Pill Input (`1440px` radius, `#ffffff` bg, `1px` `#d9cffa` border, `#100f12` `14px` w500 text, `#787685` placeholder, `9px 17px` padding, focus `1.5px` `#8d6fde` border); Section Label Pill (`#ebe5ff` bg, `#4a3e8a` `10-12px` w500 text, `3px 10px` padding, `1440px` radius); Status Badge (`1440px` pill, `1px` semantic border + darker semantic `12px` w500 text, `3px 7px` padding, green resolved / amber in-progress / red active / blue info tints)

## SECTIONS
- header: sticky top bar; logo left; centered nav pills (transparent bg, `#ebe5ff` hover, `#100f12` `14px` w500, `12px` chevron, active w600); Login + filled CTA + theme toggle right
- hero: full-viewport `--color-dawn-viol` gradient (`linear-gradient(112deg, #7748f6, #f5bbc3 80%)`) + desaturated mountain photo ~40% opacity right; `#ffffff` `52px` w200 headline centered-left, `16px` w500 subtext `#ffffff` 80-85% opacity (`max-width:560px`), filled + ghost CTA pair; logo cloud below (2 rows of 6-8 logos, 40-60% opacity `#100f12`, `21px` row gap); 3 floating product artifacts (calendar grid, incident card, phone mockup) overlapping lower third with elevation shadows
- features: 3 cards in grid; `#8d6fde` icon, `31px` w200 headline, `14px` body
- how_it_works: 3 numbered steps, left-aligned body copy
- testimonials: cards with quote, author, role
- pricing: 3 tiers; middle tier highlighted with `#ebe5ff` wash or accent border
- faq: keyboard-accessible accordion
- cta: centered headline + filled CTA
- footer: secondary links, minimal

## DO / DONT
- do: `200` weight at `52px` display headlines; `1440px` pill radius on every interactive element; stack surfaces Snow -> Paper -> Wash -> Edge; `#100f12` filled CTAs and dominant borders; violet `#8d6fde` only for thin outlines/accents; tight tracking (`-0.015em` display, `-0.009em` body); gradients hero-only, rest flat monochrome; `1px` `#ebe5ff`/`#d9cffa` card borders (shadows only on floating product artifacts)
- dont: weights `400`, `700`, `800` (only `200`/`500`/`600`); large `#8d6fde` fills; sharp card corners below `34.6px`; letter-spacing `> -0.005em`; drop shadows on flat UI; secondary brand colors; centered long-form body copy; pure white `#ffffff` canvas
