# THEME: Geometric Origami
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Geometric Origami (source: "Origami Geométrico") fused with Swiss minimalism; folded, angular, faceted, low-poly tessellation on a strict 8px grid (1200px max-width) with generous whitespace and left-aligned typography
- brand: one invented fictional precision design toolkit or paper-craft studio name; all copy, comments, class names, and file names in English

## TOKENS
- light: Paper default; `--primary:#FF6B6B` (Accent Coral); `--secondary:#4A4A4A` (Steel Grey); `--bg-primary:#FAFAFA` (Paper White); `--bg-secondary:#F0F0F0` (`#fefefe` max if brighter surface needed, never `#ffffff`); `--text-primary:#1A1A1A` (Ink Black); `--text-secondary:#4A4A4A`; `--text-success:#2E6B4F` (darkened Sage >=4.5:1 on `--bg-primary`, never `#A8D5BA` text on light); `--text-error:#C0392B` (darkened Coral >=4.5:1); `--border-default:#B0B0B0` (Fold Shadow crease lines); `--border-error:#C0392B; --border-success:#2E6B4F`; decorative facet fills/borders only (pair text with `--text-primary`): `--accent-sky:#87CEEB; --accent-sage:#A8D5BA; --accent-warm:#F0C987`
- dark: Ink secondary theme (required exception despite source "no dark mode") via `.dark` + `@media (prefers-color-scheme: dark)`; `--bg-primary:#1A1A1A; --bg-secondary:#242424; --text-primary:#FAFAFA; --text-secondary:#B0B0B0; --border-default:#4A4A4A; --primary:#FF6B6B` (~6.2:1 on Ink Black); hard shadows switch to `#0F0F0F` and white highlight layer becomes `rgba(255,255,255,0.06)`
- shape: `--radius-sm:0; --radius-md:0; --radius-lg:0` (rounded corners forbidden except CSS loading spinner); hard no-blur shadows `--shadow-sm:2px 2px 0 var(--border-default); --shadow-md:4px 4px 0 var(--border-default)`; dual-layer paper-depth shadow `4px 4px 0 #B0B0B0, -4px -4px 0 rgba(255,255,255,0.8)` (dark `#0F0F0F` + `rgba(255,255,255,0.06)`); 8px-based `--spacing-gap`; `--z-dropdown:100; --z-modal:200; --z-toast:300` (sticky header below `--z-dropdown`)
- motion: `--transition-fast:0.15s ease; --transition-normal:0.4s ease; --ease-standard:ease`; hover fold `perspective(800px) rotateY(2deg)` or `translateY(-2px)` + hard shadow offset +2px (`0.4s ease`); reduced motion disables perspective/rotate/spin/shimmer (opacity fallback)

## TYPOGRAPHY & ICONS
- fonts: Google Font `Poppins` (300-700) bound to `--font-base`; single-family Swiss discipline
- scale: fluid `clamp()` type scale; display headings 600-700 with tight tracking; body 400; left-aligned
- icons: Google Material Symbols (Outlined) exclusively (`light_mode`, `dark_mode`, `menu`, `check`, `format_quote`, `expand_more`)

## COMPONENT OVERRIDES
- btn: sharp 0px corners, Poppins 600; `.btn--primary` (Coral `#FF6B6B` + Ink Black text ~6.2:1 + hard shadow), `.btn--ink` (Ink bg + Paper text, inverts in dark), `.btn--outline` (transparent + 1px crease border + `--text-primary`, hover fills `--bg-secondary`); `:focus-visible` `2px solid var(--primary)` with `3px` offset
- card: faceted `clip-path: polygon()` cutting >=1 corner (e.g. `polygon(0 0, 100% 0, 100% calc(100% - 28px), 0 100%)`, alternating corner across adjacent cards), `--bg-secondary` or paper + 1px crease border, hard shadow; hover lifts `translateY(-2px)` + `perspective(800px) rotateY(2deg)` + +2px shadow
- other: `.divider-fold` (`aria-hidden="true"`, `clip-path: polygon(0 0, 100% 0, 100% 85%, 0 100%)`, alternating slant per section); native `<details>/<summary>` accordion (no JS toggle), crease-line separators, `expand_more` rotates 180deg on `[open]`; `.skeleton` shimmer utility; no modals/popups

## SECTIONS
- header: sticky (< `--z-dropdown`), CSS origami logo mark, nav links (`scroll-margin-top` on target sections), theme toggle (`light_mode`/`dark_mode`), CTA button; mobile collapses to `menu` button
- hero: low-contrast tessellation bg (`linear-gradient(135deg, #FAFAFA 25%, #F0F0F0 25%, #F0F0F0 50%, #FAFAFA 50%)`, `background-size: 48px 48px`); pure CSS `.hero__graphic` composition (4-8 positioned `div`s with `clip-path` polygons in coral, sky, sage, warm-crease + dual-layer paper-depth shadow)
- features: 3 faceted cards, each with Material Symbol in an angular badge using 1 accent (sky, sage, warm) + title + copy
- how_it_works: 3 steps connected by dashed crease connectors, step-number badges in accent fills
- testimonials: 3 crease-bordered quote cards, large Material `format_quote` icon, faceted CSS-polygon initial badges (no avatar images), name + role in `--text-secondary`
- pricing: 3 tiers (equal-height flex stretch allowed); middle `.card--featured` with coral crease border, elevated shadow, angular `clip-path` "Most Popular" tag, `.btn--primary`; others `.btn--outline`; `check` feature icons
- faq: 6 entries via native `<details>/<summary>`, faceted crease styling
- cta: tessellation bg; `.input-group` switches to flex row (`align-items: center`) >=768px; email capture with loading -> success button sequence
- footer: Product, Company, Resources columns + legal line

## DO / DONT
- do: enforce strict BEM (`.facet--coral`, `.is-*`, `.dark`); keep `clip-path` dividers inside box + `overflow-x: hidden` on `body`
- dont: add any rounded corners (except loading spinner), blurred shadows, modals/popups, `#A8D5BA` text on light backgrounds, or inline SVGs/images
