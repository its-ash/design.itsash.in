# THEME: EMBER: A Focus Ritual
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Neumorphism (soft UI), 2020s Digital; warm evening ritual of cream clay surfaces, glowing terracotta embers, slow breathing motion; keywords: terracotta, pomodoro, neumorphism, animated, gradient, blur, grid-layout; effects: Blur (`backdrop-filter`), Glow, Gradients, CSS Filters (`blur()`, `saturate()`/`brightness()`), Keyframes (`ember-pulse`, `rotate` conic ring, `float`, `gradient-shift`, `fade-in-up`, `shimmer`, `spinner`), `aspect-ratio: 1`; CSS stack: Tailwind via `@layer`/`@apply` or clean custom CSS mapped to variables.
- brand: EMBER (pomodoro/focus-session app); real English copy, no lorem ipsum; default mode: Light (Dark mandatory); `localStorage` persistence.

## TOKENS
- light: `:root`; `--primary: #C4552D` (terracotta); `--secondary: #E8A87C` (ember peach); `--bg-primary: #F4E9DC` (warm cream, never pure white; near-white `#fefefe`); `--bg-secondary`: slightly lighter raised tone derived from `#F4E9DC`; `--text-primary: #2A1614` (espresso); `--text-secondary: #8A6F60` (darken toward `#6E574A` if needed for >=4.5:1 AA on cream); warm-palette `--text-success` (muted sage) / `--text-error` (deep ember red) passing AA; `--border-default: rgba(42, 22, 20, 0.12)`; `--border-success`; `--border-error`; deep accent `#3B1F1A` (footer/dark panels); `--shadow-neu-raised: 8px 8px 20px rgba(59,31,26,0.16), -8px -8px 20px rgba(255,251,245,0.95)`; `--shadow-neu-inset: inset 6px 6px 12px rgba(59,31,26,0.14), inset -6px -6px 12px rgba(255,251,245,0.9)`; `--glow-ember: 0 0 24px rgba(196,85,45,0.45)`; `--glow-ember-lg: 0 0 48px rgba(232,168,124,0.35)`.
- dark: `@media (prefers-color-scheme: dark)` + `.dark`; `--bg-primary: #2A1614`; raised surfaces from `#3B1F1A`; `--text-primary: #F4E9DC`; `--text-secondary`: lightened warm taupe passing AA; terracotta accents kept (small text brightened toward peach); redefine `--shadow-neu-raised` / `--shadow-neu-inset` with deeper black shadows + faint peach-tinted light shadows.
- shape: `--radius-sm: 8px`; `--radius-md: 16px`; `--radius-lg: 28px`; `--shadow-sm`; `--shadow-md`; `--spacing-gap: 1.5rem`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `prefers-reduced-motion` removes decorative motion while keeping state feedback; IntersectionObserver `.is-visible` scroll reveals (readable without JS).

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`: `Fraunces` (`--font-display`) and `Inter` (`--font-base`).
- scale: fluid `clamp()`; single `<h1>`; smooth anchor scroll disabled under reduced motion.
- icons: Google Material Symbols only; glyphs: `local_fire_department`, `timer`, `self_improvement`, `insights`, `format_quote`, `check`, `mail`, `arrow_forward`, `dark_mode`, `light_mode`, `expand_more`.

## COMPONENT OVERRIDES
- btn: `--radius-md`, weight 600; `.btn--primary` terracotta fill/gradient with light text, hover brightness/saturate + `--glow-ember`; `.btn--ghost` neumorphic raised with `--text-primary`; active `scale(0.97)` + inset neumorphic press; `.btn--danger` distinct via `--text-error`/`--border-error`.
- card: `--bg-secondary`, `--shadow-neu-raised`, `--border-default`; hover `translateY(-2px)` + shadow/glow shift on interactive cards only; `.is-loading` shimmer + `.card--empty` fallback.
- other: `.input-group` inset neumorphic field (`min-height: 44px`) raising on focus with ember ring; neumorphic track+thumb toggles (theme & billing) syncing inset shadow + `aria-pressed` + icon/label swap; conditional modal only if optional "Watch the ritual" demo is added (otherwise no modals).

## SECTIONS
- header: sticky frosted-cream glass bar (`backdrop-filter`, `--z-dropdown`) inside Hero block; flame icon + "EMBER" wordmark, anchor links (Features, Ritual, Testimonials, Pricing, FAQ), neumorphic theme toggle (`dark_mode`/`light_mode`), compact primary CTA; small screens collapse to logo + toggle + CTA (no hidden hamburger menu).
- hero: 2-col Grid -> stacked mobile; left: neumorphic eyebrow pill, H1 with gradient accent word (`background-clip: text`), subcopy, "Start your ritual" primary + "See how it works" ghost, micro trust line; right: neumorphic circular pomodoro timer (`aspect-ratio: 1`, `border-radius: 50%`), rotating conic-gradient ring, inner ember core with `ember-pulse` glow, "25:00" readout, "Deep Focus" label; floating blurred gradient orbs (`aria-hidden="true"`).
- features: 3 static cards (`1 col -> 3 cols >= 768px`), Material icon in inset well, title, 2-3 sentences (Deep Focus Sessions, Adaptive Break Rituals, Ember Streaks & Insights), no fake links.
- how_it_works: 3 numbered steps (gradient numerals or icon chips), desktop-only dashed connector line: Set your intention -> Enter the focus ritual -> Bank the ember.
- testimonials: 3 quote cards; `format_quote` icon, quote, neumorphic circle avatar with gradient text initials, name + role in `--text-secondary`.
- pricing: Monthly/Yearly neumorphic segmented toggle (`aria-pressed`, `aria-live="polite"`, "Save 20%"); 3 tiers (`1 -> 3 cols`): Spark (Free), Ember (Pro, featured: gradient border + `--glow-ember`, "Most popular" badge, slightly elevated), Blaze (Teams); `check` lists.
- faq: 5-6 items (`<details>/<summary>` or button + `aria-expanded`/`aria-controls`), smooth height transition, rotating `expand_more` chevron, instant under reduced motion.
- cta: full-width `#C4552D` to `#E8A87C` `gradient-shift` panel with glow, centered headline, `.input-group` email capture (loading -> success in `aria-live`, or error border/icon/message).
- footer: dark `#3B1F1A` panel (adapted in dark mode) with light text pairing in both themes; brand block, Product/Company/Support columns, copyright, hairline top border.

## DO / DONT
- do: redefine neumorphic raised/inset shadows in dark mode so soft UI reads on `#2A1614`; pair shadow state changes with ARIA attributes and icon/text changes; mark decorative orbs/timers `aria-hidden="true"`.
- dont: rely on shadows alone for state; add hidden hamburger menus on mobile; use pure `#FFFFFF`, inline SVGs, local icon files, or stray color magic numbers.
