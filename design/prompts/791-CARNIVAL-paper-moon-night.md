# THEME: CARNIVAL: Paper Moon Night
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s-digital Glassmorphism; nostalgic nighttime carnival, glowing paper moon, frosted-glass panels, warm paper tones, deep twilight purples; keywords: carnival, paper, moon, glass, translucent, gradient, blur, animated.
- brand: original polished English copy themed to carnival, paper moon, and night motifs; no lorem ipsum.

## TOKENS
- light: default primary mode; paper cream family (`#f0e4d0` range) for `--bg-primary`/`--bg-secondary`; warm cream translucent `--glass-bg` over paper; `#fefefe` only if near-white needed (never `#ffffff`); text in deep twilight purples (`#141031`, `#38204e`); palette anchors: twilight purples `#141031`, `#241546`, `#38204e`, paper cream `#f0e4d0`, moonlight `#ffe8c0`, mauve accent `#a894c0`; required tokens: `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`, `--glass-bg`, `--glass-border`, `--glass-blur`, `--glow-color`; mandatory contrast pairing in both modes.
- dark: `.dark` class + `@media (prefers-color-scheme: dark)` fallback (`localStorage` persisted); twilight gradient bg (`#141031` to `#38204e`, via `#241546`); purple translucent `--glass-bg` over twilight gradient; text in paper cream (`#f0e4d0`) and moonlight (`#ffe8c0`).
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast` (sticky header must use a z-index token, never raw literal); 1px `var(--glass-border)`; `backdrop-filter: blur(var(--glass-blur))` with `@supports` near-solid fallback.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; CSS keyframes for animated paper moon (slow float/drift); hover elevation + `translateY(-2px)` subtle glow; `IntersectionObserver` scroll-reveal; `prefers-reduced-motion: reduce` disables all motion.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts via `<link>` or `@import`: display serif (`Fraunces` or `Playfair Display`) -> `--font-display`; clean sans-serif (`Inter` or `Poppins`) -> `--font-base`; subtle moonlight `text-shadow` on display headings.
- scale: fluid sizing and breakpoints; zero horizontal overflow at any viewport width.
- icons: Google Material Symbols (outlined, variable-font `FILL`, `wght`, `GRAD`, `opsz` configured in CSS); header toggle swaps light/dark icons; rotating Material icon spinner in loading buttons.

## COMPONENT OVERRIDES
- btn: `.btn--primary` (twilight purple in Light, moonlight cream in Dark), `.btn--secondary` (glass/ghost with translucent border), `.btn--danger` (visually distinct in both themes); loading reserves spinner space/overlay without dimension change; Final CTA submit transitions loading -> success/error via `--text-success`/`--text-error`.
- card: `.glass-card` (flex, `var(--glass-bg)`, `backdrop-filter: blur(var(--glass-blur))`, 1px `var(--glass-border)`, `--bg-secondary` base, `@supports` solid fallback); hover elevation/`translateY(-2px)` + glow; `.pricing-card--featured` with elevated shadow/glow, badge element, stronger border.
- other: clean custom CSS in `style.css` (Tailwind `@layer`/`@apply` allowed if included); BEM exclusively (`.hero`, `.hero__title`, `.glass-card`, `.glass-card__icon`, `.btn`, `.btn--primary`, `.pricing-card--featured`); FAQ uses native `<details>/<summary>` accordion with CSS marker/chevron rotation (no modal required).

## SECTIONS
- header: sticky glass navigation (consumes z-index token) with theme toggle (`aria-pressed`, `aria-label`, Material light/dark icons).
- hero: full-viewport flex, centered content stack, entrance animation on load, animated CSS paper moon (pure CSS radial moon glow, linear night-sky washes, gradients, pseudo-elements), headline, subheadline, `.btn--primary` + `.btn--secondary`.
- features: 3 `.glass-card` items with Material icons.
- how_it_works: 3 numbered steps, visually connected.
- testimonials: 3 `.glass-card` quote cards with CSS-styled circular initials avatar, name, role.
- pricing: 3 `.glass-card` tiers; middle tier `.pricing-card--featured` (elevated shadow/glow, badge, stronger border), per-tier CTA with full button states.
- faq: `<details>/<summary>` accessible accordion with CSS chevron rotation.
- cta: full-width glass banner with email capture form (`.btn` loading -> success/error + `aria-live="polite"`).
- footer: multi-column flex layout stacking on mobile, secondary links with visible hover/focus feedback.

## DO / DONT
- do: render all decorative art (paper moon, glowing orbs, starlight specks, gradient washes) as pure CSS gradients/pseudo-elements (`aria-hidden="true"`, `pointer-events: none`); keep `align-items: center` default on flex containers (document exceptions in CSS comment).
- dont: never use pure white (`#ffffff`); no image files, no inline SVGs, no local icon files; no mixed naming conventions outside BEM; no raw z-index literals on sticky header.
