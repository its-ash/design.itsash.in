# THEME: THREE BODY - a Gravity Playground
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s-contemporary space/cosmic glassmorphism inspired by the three-body problem; gravity & orbits metaphor, translucent blurred glass panels floating over layered cosmic gradients and drifting starfield; zero external images
- brand: "THREE BODY", fictional browser-based three-body physics/orbital playground; English copy and code comments only, no lorem ipsum

## TOKENS
- anchor_palette: ONLY permitted anchor hex values are `#08090f`, `#c9d2e8`, `#e8eefb`, `#67729a`, `#2a3350`, `#5a7ac9` (all other colors are `rgba()` derivatives or semantic success/error tokens)
- light: default/primary theme (`color-scheme: light`); `--bg-primary:#e8eefb` (`#fefefe` only if near-white genuinely needed, never pure white); `--bg-secondary:#c9d2e8`; `--text-primary:#08090f`; `--text-secondary:#2a3350`; `--primary:#08090f`; `--text-on-primary:#e8eefb`; `--secondary:#5a7ac9` (icons/borders/decor/large text >=18.66px bold only); `--text-success:#0f7a4d`; `--text-error:#c93440`; `--border-default:rgba(8,9,15,0.18)`; `--glass-bg:rgba(232,238,251,0.55)`; `--glass-border:rgba(103,114,154,0.35)`; `--glass-blur:16px`
- dark: mandatory companion theme (`color-scheme: dark`) under `.dark` & `:root:not(.light)` inside `@media (prefers-color-scheme: dark)`; `--bg-primary:#08090f`; `--bg-secondary`: derived deep tint of `#2a3350`; `--text-primary:#e8eefb`; `--text-secondary:#c9d2e8`; `--primary:#e8eefb`; `--text-on-primary:#08090f`; `--secondary:#5a7ac9`; `--text-success:#3ddc97`; `--text-error:#ff6b76`; `--border-default:rgba(201,210,232,0.18)`; `--glass-bg:rgba(42,51,80,0.35)`; `--glass-border:rgba(201,210,232,0.15)`; `--glass-blur:16px`; plus `--focus-ring`, `--border-success`, `--border-error`
- shape: `--radius-sm:8px`; `--radius-md:16px`; `--radius-lg:28px`; `--shadow-sm`, `--shadow-md` (stronger/alpha in dark); `--shadow-glow:0 0 48px rgba(90,122,201,0.35)`; `--spacing-gap:1.5rem`; `--spacing-section:clamp(4rem, 10vw, 7rem)`; `--container-max:1200px` with `clamp(1rem, 5vw, 2.5rem)` inline padding; `--z-dropdown:100`; `--z-modal:1000`; `--z-toast:2000`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; 60s/90s/120s linear infinite orbit rotations + slow starfield drift; under `prefers-reduced-motion`, disable orbits/drift/shimmer/transforms/smooth-scroll, retain color/opacity transitions

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Space Grotesk'` (headings/display); `--font-base:'Inter'` (body)
- scale: fluid `clamp()` sizing; breakpoints ~960px & ~640px; body copy strictly `--text-primary`/`--text-secondary`; `#67729a` & `#5a7ac9` reserved for icons, borders, decor, and large bold text (>=18.66px bold)
- icons: Google Material Symbols Rounded (fixed width/height/font-size to avoid layout shift); key glyphs: `dark_mode`, `light_mode`, `hub`, `track_changes`, `rocket_launch`, `format_quote`, `star`, `check_circle`, `expand_more`, `error`

## COMPONENT OVERRIDES
- btn: `.btn` (pill or `--radius-md`, min 44x44px, active `scale(0.97)`); `.btn--primary` (`--primary` bg + `--text-on-primary`); `.btn--secondary` (ghost, `--border-default` + `--text-primary`); `.btn--accent` (`--secondary` bg, large bold text only); hover `filter:brightness(1.08)` + `--shadow-md`; `:focus-visible` `box-shadow:0 0 0 3px var(--focus-ring)`; `.is-loading` (`1em` `currentColor` CSS border spinner); `.is-success`/`.is-error`; NO `.btn--danger` or destructive actions
- card: `.card--glass` (`backdrop-filter:blur() saturate()` + `-webkit-`, `@supports not (backdrop-filter...)` near-opaque fallback); hover `translateY(-2px)` + `--shadow-glow` or border shift toward `--secondary`; `:focus-within` border highlight; `.skeleton`, `.skeleton--text`, `.skeleton--circle`; `.empty-state`
- other: clean custom CSS with strict BEM (`block__element--modifier`), NO Tailwind/Bootstrap; fixed full-viewport CSS cosmic backdrop (layered `radial-gradient` planet glows/nebula tints in `#5a7ac9`/`#2a3350` alpha + CSS repeating-gradient/multi-`box-shadow` drifting starfield); NO modals/popups (scoped out); floating glass `.theme-toggle` fixed top-right (`--z-dropdown`+)

## SECTIONS
- header: no navbar; floating fixed top-right glass `.theme-toggle` button (`dark_mode`/`light_mode`, `localStorage` + live system fallback)
- hero: `#hero` 2-column centered flex (desktop) -> stacked (mobile); text block (glass pill eyebrow, `<h1>` e.g. "Gravity, at your fingertips", subheadline, `.btn--primary` "Start exploring" -> `#cta`, `.btn--secondary` "See how it works" -> `#how`, short trust/stat hint); visual: pure-CSS 3-ring orbital system (60s/90s/120s linear infinite rings, glowing radial-gradient + `box-shadow` bodies, central glowing star)
- features: `#features` 3 `.card--glass` cards in wrapping flex row -> column; Material icon in glass circle (`hub`, `track_changes`, `rocket_launch`), `<h3>`, description
- how_it_works: `#how` 3 steps (glass number badges 01/02/03, `<h3>`, description, e.g. "Place your bodies" -> "Set initial conditions" -> "Watch gravity unfold") connected on desktop by dashed pseudo-element orbit-line (hidden on mobile)
- testimonials: `#testimonials` 3 `.card--glass` quote cards: `format_quote` icon, `<blockquote>`, 5-`star` row (`aria-label="Rated 5 out of 5"`), CSS-gradient initials avatar circle + name + role
- pricing: `#pricing` 3 `.card--glass` tiers; middle `.card--featured` (desktop-only `scale(1.03)`, `--shadow-glow`, "Most popular" pill on `--secondary`); feature lists (`align-items:flex-start` justified exception) with `check_circle` icons; `.btn--primary` featured / `.btn--secondary` others -> `#cta`
- faq: `#faq` 5-6 native `<details class="faq-item">` + `<summary>` (`expand_more` rotates 180deg on `[open]`, fade/slide answer); JS single-open accordion
- cta: `#cta` full-width glass panel over accent cosmic gradient; `<h2>`, copy, email `.input-group` (loading -> success/error `aria-live`, e.g. "You're in orbit - check your inbox to confirm."), 1-line privacy microcopy
- footer: flex-wrap -> columns (optional inverted cosmic panel with `--primary`/`--text-on-primary`); brand ("THREE BODY" + orbit Material icon + tagline), 3 link columns (Product real anchors, Company, Support), labeled social icons, copyright & legal

## DO / DONT
- do: restrict hex palette to the 6 anchors (+ `rgba()` derivatives and success/error tokens); provide `@supports not (backdrop-filter...)` opaque fallback; use strict BEM
- dont: add modals/popups, destructive actions, Tailwind/Bootstrap, external/raster images, inline SVGs, emoji icons, or body text in `#67729a`/`#5a7ac9`
