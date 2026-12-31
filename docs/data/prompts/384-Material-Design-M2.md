# THEME: Material Design (M2)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Google Material Design M2 (2014-2021) paper-and-ink metaphor with real elevation shadows as the ONLY depth cue, bold color, meaningful motion, 8dp grid, FAB, and ripple feedback; executed with Minimalist/Swiss discipline (strict grid, generous whitespace, restrained palette, typography-led hierarchy, zero decorative clutter)
- brand: invent one coherent fictional product (e.g. team productivity platform); realistic English marketing copy; zero lorem ipsum

## TOKENS
- light: `--primary: #6200ee`; `--secondary: #03dac6`; `--primary-variant: #3700b3`; `--bg-primary: #fafafa`; `--bg-secondary: #fefefe` (normalized from `#ffffff`); `--bg-surface-strong: #eeeeee`; `--text-primary: #212121`; `--text-secondary: #616161`; `--text-success: #2e7d32`; `--text-error: #b00020`; `--border-default: #e0e0e0`; `--border-error: #b00020`; `--border-success: #2e7d32`; `--error: #b00020`; `#ffffff` allowed ONLY on primary button text & ripple highlight; contrast pairings `#3700b3` <-> `#fefefe` (Final CTA) and `#03dac6` <-> `#003731` (badge/FAB only, NEVER `#03dac6` text on light bg)
- dark: `.dark` + `@media (prefers-color-scheme: dark)` (`localStorage` key `theme`): `--bg-primary: #121212`; `--bg-secondary: #1e1e1e`; `--bg-surface-strong: #2c2c2c`; `--primary: #bb86fc`; `--text-primary: #fefefe`; `--text-secondary: #b3b3b3`; `--border-default: #333333`; `--text-success: #81c784`; `--text-error: #cf6679`; `--border-error: #cf6679`; `--border-success: #81c784`; `--secondary` & `--primary-variant` unchanged; contained primary buttons flip to dark text (e.g. `#3700b3`) on `#bb86fc`; elevated dark surfaces may add `linear-gradient(rgba(255,255,255,0.04), rgba(255,255,255,0.04))` so dp shadows read clearly
- shape: `--radius-sm: 4px`, `--radius-md: 4px`, `--radius-lg: 8px`, `--radius-pill: 999px`; `--shadow-sm: 0 1px 3px rgba(0,0,0,0.20), 0 1px 1px rgba(0,0,0,0.14)`; `--shadow-md: 0 3px 6px rgba(0,0,0,0.16), 0 3px 6px rgba(0,0,0,0.23)`; `--shadow-lg: 0 10px 20px rgba(0,0,0,0.19), 0 6px 6px rgba(0,0,0,0.23)`; `--shadow-fab: 0 6px 10px rgba(0,0,0,0.14), 0 1px 18px rgba(0,0,0,0.12), 0 3px 5px rgba(0,0,0,0.20)`; `--elevation-1dp: 0 2px 1px -1px rgba(0,0,0,0.20), 0 1px 1px 0 rgba(0,0,0,0.14), 0 1px 3px 0 rgba(0,0,0,0.12)`; `--elevation-8dp: 0 5px 5px -3px rgba(0,0,0,0.20), 0 8px 10px 1px rgba(0,0,0,0.14), 0 3px 14px 2px rgba(0,0,0,0.12)`; 8dp spacing `--space-1: 4px` to `--space-24: 96px` (4/8/12/16/24/32/48/64/96) + `--spacing-gap`; `--z-nav: 900`, `--z-fab: 950`, `--z-dropdown: 1000`, `--z-modal: 1100`, `--z-toast: 1200`
- motion: `--transition-fast: 150ms`, `--transition-normal: 200ms`, `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`, `--ease-entrance: cubic-bezier(0, 0, 0.2, 1)`, `--ease-exit: cubic-bezier(0.4, 0, 1, 1)`; `--ripple: radial-gradient(circle, rgba(255,255,255,0.35) 10%, transparent 10.5%)` (click-positioned via JS; suppressed under `prefers-reduced-motion`)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Roboto` (400/500/700) -> `--font-base`/`--font-display`; optional `Roboto Mono` -> `--font-mono`; clean custom CSS only (no framework; organize `style.css` as Tokens -> Base -> Layout -> Components -> Sections -> States -> Media Queries); BEM naming
- scale: `--text-xs: 0.75rem` to `--text-5xl: 4rem` (0.75/0.875/1/1.125/1.375/1.75/2.25/3/4); fluid `clamp()` display/headings; breakpoints ~480/768/1024
- icons: Google Material Symbols Rounded (`font-variation-settings` FILL where needed): `dark_mode`, `light_mode`, `menu`, `expand_more`, `arrow_upward`, `progress_activity`, plus check/star/section glyphs; CSS-composed avatars & hero visual (zero image assets, zero inline SVGs, zero emojis)

## COMPONENT OVERRIDES
- btn: `.btn` (text), `.btn--primary` (contained, `--shadow-fab`), `.btn--outlined` (1px `--primary` border), `.btn-danger`; uppercase, 500 weight, `letter-spacing: .05em`; hover primary tint `rgba(98,0,238,0.08)` on text/outlined, contained elevates `--shadow-fab` -> `--shadow-lg` + `--primary-variant`; `:focus-visible` `2px solid var(--primary)` offset 2px; click ripple + `scale(0.97)`; `.is-loading` `progress_activity` spinner
- card: `--bg-secondary`, `--radius-lg`, `--elevation-1dp`, `--space-6` padding; hover elevates to `--elevation-8dp` over `--transition-normal` (shadow-only, NO transform); focus-within `--primary` `box-shadow` ring; `.skeleton` shimmer; `.empty-state`
- other: `.input-group` (focused 2px `--primary` bottom border + label color shift, valid/invalid icons); FAQ `<details>/<summary>` styled as Material cards, `expand_more` rotates 180deg, answer animates via `grid-template-rows: 0fr -> 1fr` with `--ease-standard`, open state pairs chevron rotation with border/elevation shift; no modal

## SECTIONS
- header: sticky Top App Bar (`--bg-secondary`, `--shadow-md`, `--z-nav`), mark + wordmark, smooth-scroll links, dark-mode toggle, mobile `menu` hamburger -> `--z-dropdown` panel (<768px)
- hero: eyebrow `.badge`, `h1`, supporting paragraph, contained `.btn--primary` + text `.btn` smooth-scrolling to Features; right-side pure-CSS stacked paper sheets at distinct dp elevations + one bold primary/accent geometric shape
- features: overline, `h2`, lede; 3 cards (row -> 1 col), each with Material Symbol in tinted circle, `h3`, description
- how_it_works: 3-step stepper row: numbered circles (1-3) with desktop connector line, Material Symbol, `h3`, description (vertical list on mobile)
- testimonials: 3 quote cards: Material Symbol star rating row, quote, CSS-tinted initials avatar circle, name, role
- pricing: 3 tiers (3 -> 1 row); middle tier featured with higher elevation, "Most Popular" `.badge`, contained `.btn--primary`; side tiers outlined CTAs; name, price, billing note, check-icon feature list
- faq: 5-6 Material expansion panels (`<details>/<summary>`)
- cta: full-width band on `--primary-variant` (`#3700b3`) with `#fefefe` text, `h2`, supporting line, email `.input-group` + submit button (loading -> `.is-success` "Subscribed" -> reset)
- footer: brand + tagline, 2-3 secondary link columns, bottom bar with copyright + Material Symbol social links
- extra: global scroll-to-top FAB (fixed bottom-right, 56px circle, `--secondary` bg with `#003731` `arrow_upward`, `--shadow-fab`, `--z-fab`, hidden until scrolled past hero)

## DO / DONT
- do: enforce 8dp spacing grid; represent depth strictly via shadow elevation (no card hover transform); validate both light and dark modes (`#121212` surface, `#bb86fc` primary, dark text on `#bb86fc` contained buttons)
- dont: use `#ffffff` as a background, use `--secondary` (`#03dac6`) as text on light surfaces, add CSS frameworks/image files/inline SVGs, or add a modal
