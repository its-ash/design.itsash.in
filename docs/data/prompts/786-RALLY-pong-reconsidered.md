# THEME: RALLY: Pong, Reconsidered
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Contemporary minimalist tactile game landing page; warm paper-like canvas, soft neumorphic surfaces, recurring paddle-and-ball motifs; calm, playful, restrained.
- brand: `RALLY` ("pong, reconsidered"); all user-facing copy in English; no lorem ipsum.

## TOKENS
- light: default (`:root`, `color-scheme: light`); `--primary: #191713` (ink: headings, primary buttons); `--secondary: #a39d8f` (warm gray: decorative accents, borders, secondary buttons; fails contrast on `#f4f1ea`, decorative only); `--bg-primary: #f4f1ea` (page canvas); `--bg-secondary: #fdfcf8` (raised surfaces, theme near-white); `--text-primary: #191713`; `--text-secondary: #6f6a5c`; `--text-success: #3e7c58`; `--text-error: #b3432b`; `--border-default: rgba(163,157,143,0.4)`; `--border-error`; `--border-success`.
- dark: `.dark` + `@media (prefers-color-scheme: dark)` scoped to `:root:not(.light)` so explicit toggle beats OS (`color-scheme: dark`); `--bg-primary: #191713`; `--bg-secondary: #211e18`; `--text-primary: #fdfcf8`; `--text-secondary: #b3ac9d`; borders `rgba(163,157,143,0.28)`; lightened `--text-success` and `--text-error`; redefined dark neu shadows (e.g. `8px 8px 18px rgba(0,0,0,0.55), -8px -8px 18px rgba(255,255,255,0.04)`).
- shape: `--radius-sm: 8px`; `--radius-md: 16px`; `--radius-lg: 24px`; `--spacing-gap`; `--shadow-out` (e.g. `6px 6px 14px rgba(25,23,19,0.14), -6px -6px 14px rgba(255,255,255,0.9)`), `--shadow-out-lg`, `--shadow-in` (pressed/inset), `--shadow-sm`, `--shadow-md`; `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 250ms`; `--ease-standard: cubic-bezier(0.4,0,0.2,1)`; `prefers-reduced-motion` disables rally loop, transforms, and smooth scrolling, rendering a composed static court frame.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` only; `--font-display: 'Space Grotesk'` (headings, scores, numerals); `--font-base: 'Inter'` (body).
- scale: fluid `clamp()` type and spacing; retro score digits (`"03 - 05"`) in Space Grotesk; Tailwind `@layer`/`@apply` or clean custom CSS mapped to tokens; strict BEM.
- icons: Google Material Symbols (Rounded, `.material-symbols-rounded`); glyphs: `dark_mode`, `light_mode`, `sports_esports`, `devices`, `self_improvement`, `check`, chevron; no inline SVGs or local icon files.

## COMPONENT OVERRIDES
- btn: `.btn--primary` ink fill + light text; `.btn--secondary` neumorphic raised (`--shadow-out`, switches to `--shadow-in` + `scale(0.97)` on active); `.btn--ghost`; `.btn--danger` distinct in both themes; hover deepens shadow or `translateY(-1px)`; loading rotating Material Symbol spinner.
- card: `.card` `--radius-lg`, neumorphic raised on canvas; hover `translateY(-2px)` + deepened shadow; `:focus-within` visible border accent (never shadow-only); `.skeleton` shimmer + structured empty state with Material Symbol.
- other: `.input-group` uses neumorphic inset (`--shadow-in`) `<input>`; FAQ accordion uses `<button>` + rotating chevron + CSS transition (answers present in DOM if JS fails); NO modals or popups permitted anywhere on page.

## SECTIONS
- header: sticky neumorphic bar gaining shadow class on scroll; wordmark `RALLY`, links (Features, How It Works, Pricing, FAQ) with `scroll-margin-top`, theme toggle (`dark_mode`/`light_mode`, `aria-pressed`, `localStorage`), compact `.btn--primary` `"Play now"`.
- hero: 2-col (stacked mobile); left: kicker badge `"PONG, RECONSIDERED"`, `h1` `"Every rally tells a story."`, physics-driven pong subcopy, `.btn--primary` `"Play the rally"` + `.btn--secondary` `"See how it works"`; right (`aria-hidden="true"`): interactive neumorphic court panel (`aspect-ratio: 16/9`), dashed center line (`repeating-linear-gradient`), 2 ink paddles + ball from pure styled elements (no SVG/images) auto-playing transform-only CSS keyframe rally loop (optional JS pointer-follow on near paddle), Space Grotesk score `"03 - 05"`.
- features: 3 cards with `aspect-ratio: 1/1` neumorphic circle icon tiles: `sports_esports` `"True-feel physics"` (spin, momentum, weight), `devices` `"Play anywhere"` (one hand-off, any screen), `self_improvement` `"Quiet by design"` (calm canvas, zero noise).
- how_it_works: 3 steps with `01`/`02`/`03` numerals in inset neumorphic circles (`"Pick your paddle"`, `"Enter the rally"`, `"Master the spin"`), joined by dashed pong center-line motif.
- testimonials: 3 cards with initials avatars in inset circles, quote, Material Symbol star rating + text-equivalent label, name + role; hover lift.
- pricing: 3 tiers: `Rookie` (Free), `Rally` (featured: `"Most popular"` badge, elevated shadow, `.btn--primary`), `Legend` (`.btn--secondary`); feature lists with `check` icons.
- faq: 5-6 accordions covering controller support, offline play, `"is it really just pong?"`, accessibility, cancellation.
- cta: centered neumorphic panel `"Your serve."` with inset email capture, `.btn--primary` `"Join the rally"`, small print below.
- footer: wordmark + tagline; 3 text-only link groups (`Game`, `Company`, `Support`; no brand logos); bottom bar with copyright + Terms/Privacy links.

## DO / DONT
- do: keep `#fdfcf8` as near-white; use `#6f6a5c` for light secondary copy; pair shadow affordance with labels, `cursor: pointer`, and `:focus-within` border; keep JS strictly progressive enhancement.
- dont: use `#ffffff` anywhere; use `#a39d8f` for text on `#f4f1ea`; add modals or popups; use inline SVGs, local icon files, or brand logos in footer.
