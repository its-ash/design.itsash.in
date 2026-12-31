# THEME: VERDURE - A Garden at Dusk
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Nature/organic, 2020s contemporary with Art Nouveau undertones; elegant serif display type, soft organic curves, generous radii, twilight gradients, subtle film-grain atmosphere
- brand: Fictional brand "VERDURE" (e.g., plant-care companion app or organic garden subscription service); real, polished English marketing copy throughout; wordmark "VERDURE"

## TOKENS
- light: Default theme (source spec is Light-only; Dark mandatory as twilight variant); `--primary: #55673f` (deep olive, primary CTAs); `--secondary: #b08d3e` (golden ochre, accents/featured badge); `--accent-rose: #c98d8d` (dusty rose, soft decorative accents only); `--bg-primary: #f3ecd9` (cream); `--bg-secondary: #e9e7d3` or `#ece0c3` (sage-washed/warm cream tint); `--text-primary: #4a4436` (dark umber); `--text-secondary: #7a7260` (softened umber); `--text-success` (verdant green); `--text-error` (organic clay red); `--border-default: rgba(74, 68, 54, 0.22)`; `--border-error`; `--border-success`; `#7d9273` (sage: decorative/large display/borders/gradients only, fails AA for body text on cream); `#fefefe` near-white; `--gradient-dusk` (multi-stop cream `#f3ecd9` -> sage `#7d9273` -> olive `#55673f` with ochre `#b08d3e` glow)
- dark: "Twilight garden" variant via `.dark` and `@media (prefers-color-scheme: dark)` (`localStorage` key `verdure-theme`); deep olive-umber backgrounds (`#1c2014`, `#262c1b`); cream/sage text; glowing ochre accents
- shape: `--radius-sm`, `--radius-md`, `--radius-lg` (generous organic curves); `--spacing-gap`; `--shadow-sm`, `--shadow-md` (soft, widely-blurred, umber/olive-tinted, never pure black); `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; keyframes for hero `--gradient-dusk` `background-position` shift, foliage gentle sway, staggered fade-in-up entrance/scroll reveals; disabled under `prefers-reduced-motion: reduce`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Fraunces` (`--font-display`, organic display serif for headings, subtle text-shadow on hero) + `Jost` (`--font-base`, geometric humanist sans for body)
- scale: Fluid type and spacing across breakpoints (~480px, 768px, 1024px); sage `#7d9273` allowed on large display text only, body copy uses `#4a4436` or `#55673f`
- icons: Google Material Symbols Rounded via official stylesheet using ligature names (`eco`, `local_florist`, `spa`, `grass`, `water_drop`, `check`, `star`, sun/moon toggle, chevron); raw inline SVGs and local icon files forbidden

## COMPONENT OVERRIDES
- btn: `.btn--primary` (olive `#55673f` gradient, cream text); `.btn--secondary` (ghost/outline); `.btn--danger` (visually distinct in both light and dark modes); `transform: scale(0.97)` active press feedback
- card: `--bg-secondary`, `--border-default`, `--radius-lg`, `--shadow-sm`; hover `transform: translateY(-2px)` shifting to `--shadow-md`
- other: Fixed `pointer-events: none` low-opacity film-grain overlay via CSS `background-image` data-URI SVG turbulence filter (tuned separately for light and dark modes); FAQ accordion transition via `grid-template-rows` and rotating chevron

## SECTIONS
- header: Sticky with gradient/soft-blur backdrop and scroll-triggered shadow; "VERDURE" wordmark, anchor nav (`Features`, `How It Works`, `Testimonials`, `Pricing`, `FAQ`), sun/moon Material Symbol theme toggle, mobile dropdown drawer at `--z-dropdown`
- hero: Full-height animated `--gradient-dusk` (cream -> sage -> olive + ochre glow), grain overlay, `Fraunces` headline with subtle text-shadow, subheadline, primary + secondary CTAs, swaying Material foliage icons, staggered fade-in-up reveals, scroll cue
- features: 3 cards (Material icon, title, copy) in responsive grid with hover lift and staggered scroll-reveal
- how_it_works: 3 numbered steps connected by a gradient line, each with Material icon, title, description
- testimonials: 3 quote cards with Material `star` icons, quote text, author name, role, initials-in-circle avatars
- pricing: 3 tiers; middle tier featured with golden ochre `#b08d3e` gradient border and "Most Popular" badge; feature lists with `check` icons and per-tier CTAs
- faq: 5-6 questions in accessible accordion with animated `grid-template-rows` open/close and rotating chevron icon
- cta: Full-width gradient panel with grain overlay, headline, email `.input-group` + submit button showing validation and visible success state
- footer: Deep olive panel (adjusted for dark mode), "VERDURE" wordmark + tagline, 2-3 columns of secondary links, social icon row, copyright, back-to-top link

## DO / DONT
- do: Restrict sage `#7d9273` to decorative accents, borders, gradients, and large display type; use `#fefefe` for near-white and umber/olive-tinted shadows; tune grain opacity per theme; write complete English copy for VERDURE
- dont: Never use `#7d9273` for body text on cream; never use pure `#ffffff` or pure black shadows; never embed inline SVG icons or local icon files (data-URI SVG turbulence filter permitted only for grain texture); never emit lorem ipsum or TODOs
