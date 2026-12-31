# THEME: Biomimetic / Organic 2.0 (Morpho)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: living cellular/bioluminescent generative design platform; breathing motion, fluid organic morphing blobs, blurred radial-gradient cellular backdrops, organic `clip-path` frames, Fraunces editorial warmth paired with bioluminescent neon accents
- brand: **Morpho** ("Design that grows itself", "Grown by 12,000+ design teams"); original English copy; no lorem ipsum

## TOKENS
- light: (`:root`): `--primary: #FF9999` (Cellular Pink); `--secondary: #00FF41` (Chlorophyll Green); `--accent: #00E5FF` (Bioluminescent Blue); `--warm: #FF7F50` (Coral); `--bg-primary: #F4F9F2` (never `#ffffff`); `--bg-secondary: #FEFEFE`; `--text-primary: #001E3C`; `--text-secondary: #44606F`; `--text-success: #0B7A3B`; `--text-error: #D32F2F`; `--border-default: #D8E6DC`; `--border-error: #D32F2F`; `--border-success: #0B7A3B`; `--shadow-sm: 0 2px 10px rgba(0,30,60,.08)`; `--shadow-md: 0 10px 30px rgba(0,30,60,.12)`
- dark: (`html.dark` & `@media (prefers-color-scheme: dark)`, key `morpho-theme`): keeps `--primary: #FF9999`, `--secondary: #00FF41`, `--accent: #00E5FF`, `--warm: #FF7F50`; `--bg-primary: #001E3C` (Deep Ocean); `--bg-secondary: #012B52`; `--text-primary: #EAF7F0`; `--text-secondary: #A3C6D6`; `--text-success: #3AE070`; `--text-error: #FF7A7A`; `--border-default: #17466B`; `--border-error: #FF7A7A`; `--border-success: #3AE070`; `--shadow-sm: 0 2px 10px rgba(0,0,0,.4)`; `--shadow-md: 0 10px 30px rgba(0,0,0,.5)`; bioluminescent accent-tinted `box-shadow` glows (`rgba` or `color-mix()`)
- shape: `--radius-sm: 10px`; `--radius-md: 18px`; `--radius-lg: 28px`; `--spacing-gap: 1.5rem`; `--gradient-bio: linear-gradient(135deg, #00E5FF 0%, #00FF41 50%, #FF9999 100%)`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(.4,0,.2,1)`; `--ease-organic: cubic-bezier(.68,-.35,.27,1.2)`; `--duration-breathe: 6s`; `--duration-morph: 14s`; `--z-dropdown: 900`; `--z-header: 1000`; `--z-modal: 1100`; `--z-toast: 1200`; `@keyframes breathe` (scale 1 to 1.03 + opacity/filter, staggered), `@keyframes morph` (asymmetric `border-radius` values), blurred `40px+` radial-gradient cellular drift, optional DPR-aware vanilla Canvas 2D hero cell network (pauses when tab hidden), pointer lerp/damping `translate3d` parallax on desktop; reduced-motion disables canvas, parallax, smooth scroll, near-zero animations

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Fraunces` (400-700, `--font-display: 'Fraunces', serif`) and `Nunito Sans` (400, 600, 700, `--font-base: 'Nunito Sans', sans-serif`)
- scale: fluid `clamp()` headings; breakpoints `48em`, `64em`, `80em` (`72rem` max-width container)
- icons: Google Material Symbols Rounded (`light_mode`, `dark_mode`, `spa`, `forest`, `waves`, `monitor_heart`, `eco`, `account_tree`, `all_inclusive`, `star`, `check_circle`, `error`, `progress_activity`, `expand_more`, `close`); decorative non-icon morphing `<svg aria-hidden="true">` allowed only without text/interactivity (prefer CSS `border-radius` morph)

## COMPONENT OVERRIDES
- btn: `.btn--primary` `--gradient-bio` fill with `#001E3C` ink; `.btn--secondary` transparent, `1.5px solid var(--border-default)`, `--text-primary`; `.btn--lg` for hero/CTA; hover brightness lift + `--shadow-md`; focus-visible 2px `--accent` outline (2px offset) + glow; active `scale(0.97)`; `.is-loading` spinning `progress_activity`
- card: `.card` `--bg-secondary`, `1px solid var(--border-default)`, `--radius-lg`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md` + accent border glow (`var(--transition-normal) var(--ease-organic)`); focus-within shifts border to `--accent`; static content so skeleton/empty states are not required
- other: `.toast` static HTML bottom-fixed (`--z-toast`, 4s auto-dismiss, `close` icon, e.g. "You're on the list, your garden awaits."); pure hand-written CSS in `@layer` order (`reset`, `tokens`, `base`, `components`, `utilities`); strict BEM

## SECTIONS
- header: sticky blurred backdrop (`--z-header`), `spa` icon + "Morpho" Fraunces wordmark, nav links with growing organic underline, theme toggle, "Start Growing" `.btn--primary`, mobile panel (`48em`) with Esc/outside-click/focus management
- hero: 2-col flex; left: pill eyebrow with pulsing dot ("Biomimetic Design System"), single Fraunces `<h1>` with `--gradient-bio` text ("Interfaces that grow themselves."), copy, "Start Growing" (`#cta`) + "Watch It Breathe" (`#how-it-works`), trust line ("Grown by 12,000+ design teams"); right (`aria-hidden`): layered morphing/breathing blurred blobs, central glass cell with `spa` icon, optional Canvas 2D cells, pointer-parallax layers, organic `clip-path` frame
- features: 3 equal-height `.card`s (`stretch` commented exception), each with slowly morphing icon blob: **Generative Growth** (`forest`), **Living Motion** (`waves`), **Bio-Feedback** (`monitor_heart`)
- how_it_works: 3 horizontal desktop / vertical mobile steps connected by CSS pseudo-element gradient line with traveling pulse, numbered organic chip + icon + `<h3>`: **Plant** (`eco`), **Grow** (`account_tree`), **Adapt** (`all_inclusive`)
- testimonials: 3 cards with `<blockquote>`, `<figcaption>`, 5 `star` icons (`aria-hidden`) + sr-only "Rated 5 out of 5", CSS blob initials avatars (`aria-hidden`)
- pricing: 3 tiers: **Seed** ($0), **Bloom** ($29/mo, `.pricing-card--featured` with double-background `--gradient-bio` border, breathing chlorophyll halo, coral "Most Grown" badge, elevated shadow), **Canopy** (Custom); 4-5 `check_circle` feature rows + CTA to `#cta`
- faq: 5 exclusive `<details name="faq">` items (graceful multi-open fallback) with `expand_more` rotating 180deg and JS height/grid transition animation; covers designer control, nature algorithms, animation perf, a11y/reduced motion, browser support
- cta: `#cta` full-width panel with organic `clip-path` edges, breathing blurred `--gradient-bio` aura, `<h2>` ("Ready to grow something alive?"), email `.input-group` (blur+submit validation, loading -> `.is-success` + toast), microcopy ("No spam. Just sunlight and water.")
- footer: Morpho logo, tagline, dynamic JS copyright year (with static fallback), 4 link columns (Product, Company, Resources, Legal)

## DO / DONT
- do: use `#001E3C` ink on all bright accent fills (`--primary`, `--secondary`, `--accent`, `--warm`); restrict `--secondary` (`#00FF41`) to large dark-mode display text, icons, borders, and glows (use `--text-success` for small light-mode green text); gate scroll-reveal behind `.js` class on `<html>`
- dont: load external animation/GSAP/WebGL/physics/SMIL/Tailwind libraries; use `#ffffff`; use emojis as icons; add modals, dropdowns, skeleton cards, or destructive buttons
