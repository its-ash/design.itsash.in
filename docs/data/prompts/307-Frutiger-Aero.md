# THEME: Frutiger Aero (Glass & Soft UI)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2004-2013 retrofuturism; Web 2.0 aqua gloss, glossy skeuomorphic bubbles and glass, water/grass/blue-sky nature motifs, lens flares, clean tech, auto-glow; optimistic clean-tech English copy; category Glass & Soft UI
- brand: Fictional product "AquaFlow", smart hydration and water-care app (hydration tracking, water-quality insights, eco habits); no lorem ipsum

## TOKENS
- light: "Clear Skies" (`:root`): `--bg-primary: #eaf6ff`; `--bg-secondary: rgba(255,255,255,0.55)`; `--text-primary: #0b3d2e`; `--text-secondary: #2f6b57` (darken to `#245a48` if blur reduces contrast <4.5:1); `--primary: #38b6ff`; `--secondary: #7ed957`; `--text-success: #157a3a`; `--text-error: #c0392b`; `--border-default: rgba(11,61,46,0.15)`; `--border-success: #5bd06a`; `--border-error: #ff6b5e`; `--sky: #8fd3ff`; `--green: #5bd06a`; `--aqua: #00c2c7`; `--glossy: linear-gradient(180deg, rgba(255,255,255,0.85) 0%, rgba(255,255,255,0.25) 50%, rgba(255,255,255,0.4) 51%, rgba(255,255,255,0.65) 100%)`; `--sky-bg: linear-gradient(180deg, #eaf6ff 0%, #bfe8ff 55%, #d9f7d0 100%)`; `--shadow-gloss: inset 0 1px 0 rgba(255,255,255,0.9), 0 8px 20px rgba(56,182,255,0.25)`; `--shadow-sm: 0 4px 12px rgba(56,182,255,0.2)`; near-white `#fefefe` (never `#ffffff`); bright fills (`--primary`, `--secondary`, badges) always pair with near-black `#0b1f26` text
- dark: "Deep Aqua Night" (`html.dark`, plus `@media (prefers-color-scheme: dark)` targeting `html:not(.light)`): `--bg-primary: #061826`; `--bg-secondary: rgba(13,42,60,0.55)`; `--text-primary: #eaf6ff`; `--text-secondary: #9cc9e0`; `--primary: #4cc4ff`; `--secondary: #7ed957`; `--text-success: #8ce0a0`; `--text-error: #ff8a7a`; `--border-default: rgba(143,211,255,0.25)`; `--border-success: #5bd06a`; `--border-error: #ff8a7a`; `--sky-bg: linear-gradient(180deg, #061826 0%, #0a2c42 55%, #0e3a30 100%)`; `--shadow-gloss: inset 0 1px 0 rgba(143,211,255,0.35), 0 8px 24px rgba(0,194,199,0.35)`; `localStorage` key `theme`; nav toggle announces `"Dark theme enabled"` via visually-hidden `aria-live`
- shape: `--blur-backdrop: 10px`; `--radius-sm: 8px`; `--radius-md: 16px`; `--radius-lg: 24px`; `--radius-pill: 999px`; `--spacing-gap: 16px`; `--space-1..--space-24`: 4/8/12/16/24/32/48/64/96px; `--z-nav: 90`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`
- motion: `--transition-fast: 120ms`; `--transition-normal: 240ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; staggered bubble float `translateY(+-20px)` 8-14s alternate; reduced motion disables float/shimmer/reveal loops and replaces spinners with static states

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Nunito Sans` (400/600/700/800) as `--font-base`; `Source Sans 3` (600/700/900) as `--font-display`; local `Frutiger` and `Myriad Pro` allowed only as fallbacks after Google Fonts; humanist type with slightly tightened display tracking
- scale: `--text-xs..--text-5xl` scale; fluid `clamp()` display sizes; breakpoints ~640/768/1024px
- icons: Google `Material Symbols Rounded` (variable font); glyphs: `water_drop`, `eco`, `bubble_chart`, `waves`, `cloud`, `wb_sunny`, `grass`, `spa`, `rocket_launch`, `verified`, `check_circle`, `cancel`, `format_quote`, `expand_more`, `dark_mode`, `light_mode`, `arrow_forward`, `mail`

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--primary` fill, `#0b1f26` text, `--radius-pill`, `::before` `var(--glossy)` overlay, `--shadow-gloss`, auto-glow `0 0 24px rgba(56,182,255,0.35)` intensified in dark); `.btn--secondary` (glass `--bg-secondary` + blur + `--border-default`); `.btn--ghost`; `.btn--danger` (solid error fill, `#fefefe` light / `#061826` dark text); hover `brightness(1.05)` + `translateY(-1px)` + glow; focus-visible `2px solid var(--secondary)` offset 2px; `.is-loading` `::after` conic-gradient spinner; `.is-success`/`.is-error` swap icon to `check_circle`/`cancel`
- card: `.card` glass (`--bg-secondary`, `backdrop-filter: blur(var(--blur-backdrop))`, `@supports` fallback `rgba(255,255,255,0.92)` light / `rgba(13,42,60,0.92)` dark, 1px `--border-default`, `--shadow-gloss`, `--radius-lg`); `.card--interactive` hover `translateY(-2px)` + glow, focus-within `--primary` border; `.card--skeleton`; `.card--empty` (64px Material icon + heading + guidance)
- other: CSS `@layer tokens, base, layout, components, utilities;` (Tailwind allowed only via `@layer`/`@apply`); BEM naming exclusively; `.badge` pill with `::before` `var(--glossy)`; `.bubbles` (`aria-hidden="true"`, `pointer-events: none`) with 6-10 `.bubble` divs (`40-220px`, `50%` radius, `radial-gradient(circle at 30% 30%, rgba(255,255,255,0.95), rgba(143,211,255,0.35) 55%, rgba(56,182,255,0.15) 80%, transparent)`, dark bioluminescent `0 0 24px rgba(0,194,199,0.35)`); `.flare` (1-2 upper-corner layered radial gradients, `mix-blend-mode: screen`); accordion `h3 > button.accordion__trigger` + rotating `expand_more` + CSS grid `0fr -> 1fr`

## SECTIONS
- header: sticky glass bar (blur + `--shadow-gloss`, `--z-nav`); logo `water_drop` + "AquaFlow"; links (Features, How It Works, Testimonials, Pricing, FAQ); right theme toggle + `.btn--primary` "Get the App"
- hero: `--sky-bg` + `.bubbles` + `.flare`; centered column; `h1` ("Hydration, made effortless."); `--text-secondary` subcopy; `.btn--primary` "Start free" (`arrow_forward`) + `.btn--secondary` "See how it works"; 2-3 glossy `.badge` stat pills
- features: 3 `.card--interactive` glass cards (3->1 grid); glossy circular icon chip (`water_drop`, `eco`, `bubble_chart`), `h3`, copy
- how_it_works: 3 steps with glossy pill number badge (`01`/`02`/`03` + `::before` gloss), Material icon, `h3`, copy; desktop horizontal gradient connector via `::before` (hidden mobile)
- testimonials: 3 glass cards; `format_quote` icon, quote, CSS radial-gradient `.avatar` circle with initials + name + role
- pricing: 3 tiers (3->1 grid); `check_circle` feature lists; middle `.card--featured` (`--primary` border, `--glossy` overlay, auto-glow, elevated shadow, glossy `.badge` "Most Popular")
- faq: 5-6 accordion items (billing, devices, privacy, cancellation)
- cta: large glass panel over `--sky-bg` + bubbles; `h2`, copy, email `.input-group` + `.btn--primary` "Join the waitlist" (~900ms `.is-loading` -> `.is-success`/`.is-invalid` with `aria-live`)
- footer: glass surface with thin grass-green gradient edge (Windows XP "Bliss" nod); brand block, Product/Company/Support columns, copyright & bottom links

## DO / DONT
- do: enforce `#0b1f26` text on bright fills; verify >=4.5:1 contrast on glass in both themes; generate all visuals in CSS
- dont: never use `#ffffff` (use `#fefefe`), white text on aqua/green fills, external image files, inline SVG, or non-BEM classes
