# THEME: FOLD - One Thousand Cranes
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Contemporary artisanal landing page; origami, folding ritual, senbazuru legend (1,000 folded cranes, 1 granted wish); warm, creative, animated paper-craft aesthetic in warm English brand copy.
- brand: wordmark "FOLD"; tactile origami kits and guided folding ritual; zero raster images, all artwork CSS-drawn.

## TOKENS
- light: default presentation; `--bg-primary: #f6efdd` (warm paper, never `#ffffff`, `#fefefe` only if unavoidable); `--bg-secondary: #d8cbb0`; `--text-primary: #4a3a28`; `--text-secondary: #7a6a4a`; `--primary: #c9552e` (rust); `--primary-strong: #a83e1c` (mandatory for small text on rust or small rust text, since `#c9552e` on white is ~4.3:1); `--secondary: #9a8760`; `--border-default: #c4b598`; `--text-success: #2f6b45`; `--text-error: #b3261e`; palette accent `#5a4a32`; warm gradients `#d8cbb0` -> `#9a8760` -> hints of `#c9552e`.
- dark: `--bg-primary: #221a10`; `--bg-secondary: #2e2415`; `--text-primary: #f1e9d6`; `--text-secondary: #c9bfa8`; `--primary: #e0693f` (brightened rust for dark AA); success/error tokens re-tuned for AA on dark surfaces.
- shape: `--radius-sm`; `--radius-md` (generous buttons, step medallions); `--radius-lg` (cards); `--shadow-sm`; `--shadow-md`; `--spacing-gap`; `--border-error`; `--border-success`; `--text-on-primary`; `--z-dropdown`; `--z-modal`; `--z-toast`; fixed full-viewport CSS data-URI `feTurbulence` noise/grain overlay (`pointer-events: none`, low opacity preserving text contrast); `backdrop-filter: blur()` on header; soft `filter: blur()` on decorative depth layers.
- motion: `--transition-fast`; `--transition-normal`; `--ease-standard`; hero `perspective` + single passive `rAF` parallax (`translateZ`/`translate3d`, `transform`-only, scroll + optional pointer tilt); keyframe "fold-in" (`rotateX`/`scaleY` from flat) on hero crane; `IntersectionObserver` `.is-visible` staggered fade-up scoped under `html.js`; FAQ `grid-template-rows: 0fr -> 1fr`; disable parallax, floating, fold-in, and scroll animations under reduced motion.

## TYPOGRAPHY & ICONS
- fonts: `--font-display: Fraunces` (headlines, solid `--text-primary` unless gradient text meets AA); `--font-base: Inter` (body/UI); Google Fonts `<link>` with `preconnect`.
- scale: single `h1` hero headline; `h2` per section; `scroll-margin-top` on sections to clear sticky header.
- icons: Google Material Symbols Rounded only; signature glyphs `auto_awesome`, `gesture`, `diversity_3`, `format_quote`, `check_circle`, `error`, `expand_more`, plus sun/moon theme icons; CSS data-URI `feTurbulence` background permitted, inline SVG icons and emoji icons forbidden.

## COMPONENT OVERRIDES
- btn: solid rust (`--primary`, `--primary-strong` for small labels), secondary (`--bg-secondary` + dark text), outline (`--border-default`), `--radius-md`; hover adds elevation/brightness shift plus origami-fold `perspective()` tilt or corner-fold accent; loading uses Material Symbol or CSS spinner without dimension shift.
- card: `--bg-secondary` (light) / elevated dark surface, `--border-default`, `--radius-lg`, `--shadow-sm`, `translateY(-2px)` hover; `.card--featured` middle pricing tier has stronger border/elevation, "Most popular" badge, scale/emphasis in both modes; testimonial `.avatar` uses `aspect-ratio: 1` circle, gradient fill, contrasting initials, `format_quote` icon, and text/`aria-label` star ratings (e.g. "Rated 5 out of 5").
- other: FAQ accordion uses `<button>` + rotating `expand_more` + `grid-template-rows: 0fr -> 1fr`; Final CTA optional email capture uses flex input group with `check_circle`/`--text-success` and `error`/`--text-error`.

## SECTIONS
- header: sticky, translucent + `backdrop-filter: blur()`, bottom border, wordmark "FOLD", anchor links, sun/moon theme toggle, accessible mobile disclosure menu.
- hero: warm paper gradient (`#d8cbb0` -> `#9a8760` -> `#c9552e` hints); single `h1` (e.g. "One thousand folds. One wish."), tagline, dual CTAs (primary + secondary); CSS-only origami crane showpiece via `clip-path: polygon()` triangles + gradient fills + load "fold-in" keyframe; 2-3 smaller decorative floating cranes on parallax layers (`aria-hidden="true"`, `pointer-events: none`, clipped in `overflow: hidden`).
- features: 3 cards with Material Symbols (`auto_awesome`, `gesture`, `diversity_3`), title + body, hover lift, staggered reveal.
- how_it_works: 3 steps with square numbered medallions (`aspect-ratio: 1`, `--radius-md`), thematic names ("Choose your paper" -> "Fold along the creases" -> "String your wish"), dashed fold lines connecting steps, staggered entrance.
- testimonials: 3 cards with gradient-initial `.avatar` circles, `format_quote`, quotes, names, roles.
- pricing: 3 tiers ("Single Fold", "Flock of One Hundred", "Thousand Cranes"), middle `.card--featured` ("Most popular"), `check_circle` feature lists, per-tier CTAs.
- faq: 6 on-brand Q&As (paper choices, folding time, thousand-crane tradition, gifting, group folds, shipping/fulfillment); multiple panels may stay open.
- cta: full-width cream-to-rust gradient panel, headline, primary button, optional email capture.
- footer: brand blurb, secondary links (About, How It Works, Pricing, FAQ, Privacy, Terms, Contact), labeled Material Symbol social links, copyright.

## DO / DONT
- do: default to Light mode (`#f6efdd`) while supporting `.dark` + `prefers-color-scheme: dark`; use `--primary-strong` (`#a83e1c`) for small rust labels/text; build all cranes/visuals in pure CSS (`clip-path: polygon()`, gradients, `feTurbulence` grain); gate initial reveal hiding behind `html.js`; preserve strict BEM naming (`card--featured`, `hero__title`).
- dont: never use `#ffffff` as primary bg; never use brand rust `#c9552e` for error states (use `--text-error` `#b3261e`); never use raster images, inline SVG icons, emoji icons, or external JS/CSS libraries.
