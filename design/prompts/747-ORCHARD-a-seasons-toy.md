# THEME: ORCHARD - a Seasons Toy
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s digital glassmorphism; frosted translucent glass panels floating over layered warm gradients; large organic radii, soft diffuse shadows, seasonal orchard warmth.
- brand: ORCHARD ("ORCHARD - a seasons toy"), tactile toy/object line transforming across four orchard seasons; English marketing copy in orchard/harvest vocabulary (seasons, harvest, grafting, sap, fruit); `localStorage` key `orchard-theme`.

## TOKENS
- light: primary/default presentation; `--primary: #5a4a32` (deep bark brown); `--secondary: #a08c6a` (weathered wood, decorative only: borders, dividers, large display accents, never body text); `--accent: #b0552f` (harvest persimmon); `--bg-primary: #faf6ec` (warm cream, never `#ffffff`; `#fefefe` only if near-white needed); `--bg-secondary: #e9e3d3`; `--text-primary: #5a4a32`; `--text-secondary: #6a5a40`; `--text-success: #4a7c59`; `--text-error: #b03a2f`; `--border-default: rgba(90,74,50,0.22)`; `--border-error`; `--border-success`; `--glass-bg: rgba(250,246,236,0.55)`; `--glass-border: rgba(255,255,255,0.4)`; `--glass-blur: blur(18px) saturate(160%)`; `--glass-shadow` (soft, diffuse, large blur radius).
- dark: `.dark` + `@media (prefers-color-scheme: dark)`; `--bg-primary: #16130e`; `--bg-secondary: #1f1a12`; `--glass-bg: rgba(31,26,18,0.55)`; `--glass-border: rgba(250,246,236,0.12)`; `--text-primary: #f3ead8`; `--text-secondary: #cbbfa4`; brighten `--accent` (e.g. `#d06a3f`); adjust `--text-error`/`--text-success` for dark contrast.
- shape: `--radius-sm: 8px`; `--radius-md: 16px`; `--radius-lg: 28px`; `--shadow-sm`; `--shadow-md`; `--spacing-gap: clamp(1rem, 3vw, 2rem)`; `--z-header`; `--z-dropdown` (mobile nav); `--z-toast`; container ~1200px max.
- motion: `--transition-fast: 150ms`; `--transition-normal: 280ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; slow orb drift (transform-only, reduced-motion safe); never animate `backdrop-filter`.

## TYPOGRAPHY & ICONS
- fonts: `--font-display`: Fraunces; `--font-base`: Inter via Google Fonts.
- scale: fluid `clamp()` typography and spacing.
- icons: Google Material Symbols Rounded (`light_mode`, `dark_mode`, `spa`, `swap_horiz`, `toys`, `star`, `check`, social icons); zero inline SVGs or local icon files.

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--accent`, `.btn--ghost`, `.btn-danger` / `.btn--danger` (distinct in both themes); loading Material Symbol spinner without dimension shift.
- card: `.card`, `.card--featured`; glass recipe: `background: var(--glass-bg)`, `backdrop-filter: var(--glass-blur)`, 1px `--glass-border`, `box-shadow: inset 0 1px 0 rgba(255,255,255,0.3)` + `--shadow-md`, `--radius-lg`; hover `translateY(-2px)` + shadow/border shift; shimmer keyframe skeleton class; `@supports not ((backdrop-filter: blur(1px)) or (-webkit-backdrop-filter: blur(1px)))` raises background alpha.
- other: `.glass`, `.input-group`, `.faq__item`, `.faq__trigger`; custom CSS with `@layer`/`@apply` or Tailwind mapped to tokens; strict BEM; FAQ one-open-at-a-time accordion; mobile nav panel follows overlay/modal rules (backdrop, transitions, `Esc`, focus management, `--z-dropdown`).

## SECTIONS
- header: sticky glass header with "ORCHARD" wordmark, anchor links (Features, How It Works, Pricing, FAQ), theme toggle, "Pre-order" accent CTA; `scroll-margin-top` on anchors; mobile links collapse into flex-column overlay.
- hero: layered seasonal gradient background (palette browns/creams + `--accent` terracotta) with 2-3 stacked radial/linear gradients and floating translucent orbs (`aria-hidden`); glass panel with Fraunces display headline, subheadline, `.btn--accent` ("Reserve yours") + `.btn--ghost` ("See it in season"), decorative four-season indicator.
- features: 3 glass cards with Material Symbol (`spa`, `swap_horiz`, `toys`), title, seasonal transformation copy.
- how_it_works: 3 numbered steps with glass number discs; row to column on mobile; connecting line via pseudo-element only.
- testimonials: 3 glass quote cards with Material `star` icons + accessible text ("Rated 5 out of 5"), quote, name, role.
- pricing: 3 tiers: "Sapling" (one season), "Bough" (two seasons, highlighted with accent border, "Most loved" badge, subtle scale/elevation), "Orchard Keeper" (all four seasons); price, feature list with Material `check` icons, full-state CTA.
- faq: 5-6 accordion items in glass panels, one open at a time.
- cta: large glass panel over gradient; email capture `.input-group` with loading/success/error states and `aria-live="polite"`.
- footer: flex-wrap columns with brand blurb, secondary link groups (Product / Company / Support), Material Symbol social buttons (`aria-label`), copyright.

## DO / DONT
- do: keep blur radius <= 20px and limit frosted layers per viewport; include `@supports not (backdrop-filter: blur(1px))` fallback raising alpha; keep `--secondary` `#a08c6a` decorative/large only; use BEM exclusively.
- dont: animate `backdrop-filter`; use `#ffffff` (use `#faf6ec` or `#fefefe`); invent empty states for static elements that do not need them; use `--secondary` `#a08c6a` for body text.
