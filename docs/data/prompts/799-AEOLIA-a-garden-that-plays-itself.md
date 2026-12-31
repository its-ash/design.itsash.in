# THEME: AEOLIA - a garden that plays itself
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Minimal / Zen; airy, meditative, quiet precision-tuned wind-chime gardens where wind is performer and garden is instrument; generous whitespace, soft sage gradients, slow gentle sway motion
- brand: `AEOLIA` (uppercase letter-spaced `--font-base` wordmark); quiet, evocative, minimal English copy

## TOKENS
- light: `:root` primary default; `--primary: #3d4a3c` (moss); `--secondary: #1a2230` (deep navy); `--bg-primary: #dfe8dd` (sage, never `#ffffff`); `--bg-secondary: #fefefe` (card near-white, never `#ffffff`); `--text-primary: #1a2230`; `--text-secondary: #3d4a3c`; `--text-on-primary: #dfe8dd`; `--text-success: #1f6b3a`; `--text-error: #b3261e`; `--border-default: #b8ccb4`; `--border-success: #7fae8c`; `--border-error: #d78f8a`; `--gradient-page: linear-gradient(180deg, #dfe8dd 0%, #c9d8c6 60%, #b8ccb4 100%)`; `--gradient-panel: linear-gradient(150deg, #c9d8c6 0%, #dfe8dd 45%, #fefefe 100%)`; `--gradient-chime: linear-gradient(180deg, #3d4a3c 0%, #1a2230 100%)`
- dark: `.dark` class + `@media (prefers-color-scheme: dark) { :root:not(.light) { ... } }`, `localStorage` key `aeolia-theme` (apply before first paint); `--primary: #c9d8c6`; `--secondary: #b8ccb4`; `--bg-primary: #141c28`; `--bg-secondary: #1a2230`; `--text-primary: #dfe8dd`; `--text-secondary: #c9d8c6`; `--text-on-primary: #141c28`; `--text-success: #9fd4ab`; `--text-error: #f2b8b5`; `--border-default: #3d4a3c`; `--border-success: #4e7a5b`; `--border-error: #8c4a44`; `--gradient-page: linear-gradient(180deg, #1a2230 0%, #141c28 100%)`; `--gradient-panel: linear-gradient(150deg, #1a2230 0%, #141c28 100%)`; `--gradient-chime: linear-gradient(180deg, #c9d8c6 0%, #b8ccb4 100%)`; `--shadow-sm: 0 2px 10px rgba(0,0,0,0.45)`; `--shadow-md: 0 14px 34px rgba(0,0,0,0.55)`
- shape: `--radius-sm: 10px; --radius-md: 18px; --radius-lg: 28px`; `--shadow-sm: 0 2px 10px rgba(20,28,40,0.08); --shadow-md: 0 14px 34px rgba(20,28,40,0.14)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 100; --z-modal: 1000; --z-toast: 1100`; hand-authored custom CSS in `style.css` (no Tailwind CDN/frameworks) layered tokens -> reset/base -> layout -> components -> sections -> utilities
- motion: `--transition-fast: 150ms; --transition-normal: 320ms; --ease-standard: cubic-bezier(0.4,0,0.2,1)`; `@keyframes sway` (`transform-origin: top center`, +/-3deg) staggered solely via `:nth-child()`; `prefers-reduced-motion` disables sway, reveals, and spinner spin

## TYPOGRAPHY & ICONS
- fonts: `Cormorant Garamond` (500, 600, italic, Georgia fallback, `--font-display`) + `Inter` (400, 500, 600, system-ui fallback, `--font-base`) via Google Fonts with preconnect + `display=swap`
- scale: fluid `clamp()` sizing; uppercase letter-spaced `--font-base` wordmark
- icons: Google Material Symbols Rounded (`font-variation-settings: 'FILL' 0, 'wght' 400, 'GRAD' 0, 'opsz' 24`); glyphs: `air`, `graphic_eq`, `spa`, `check`, `chevron_down`, `mail`, `arrow_forward`, `check_circle`, `error`, `menu`, `close`, `dark_mode`, `light_mode`

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--primary` bg + `--text-on-primary`), `.btn--ghost` (transparent + `--border-default` + `--text-primary`); hover `brightness(1.05)` + `--shadow-sm`; `:focus-visible` `2px solid var(--text-primary); outline-offset: 3px`
- card: `--bg-secondary`, `1px solid var(--border-default)`, `--radius-md`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md`; `.card--featured` stronger border, `--shadow-md`, `.badge` pill ("Most planted")
- other: `.faq__panel` animated with `grid-template-rows: 0fr -> 1fr` (multiple open allowed); CTA form ~1.2s simulated submit -> "Your invitation is growing. We'll write soon."; no modal, no destructive actions

## SECTIONS
- header: sticky translucent `backdrop-filter: blur(8px)`; wordmark "AEOLIA", links (Features, How It Works, Testimonials, Pricing, FAQ), dual-icon theme toggle (`dark_mode`/`light_mode`), compact `.btn--primary` "Begin"; mobile `menu`/`close` drawer at `--z-dropdown`
- hero: `--gradient-page`; `<h1>` in `--font-display` "A garden that plays itself.", subcopy, `.btn--primary` "Begin your garden" (`#cta`) + `.btn--ghost` "How it works" (`#how`); decorative chime cluster (`aria-hidden="true"`, `align-items: flex-start` exception): top rail + 5-7 flex-hung `.chime__bar` elements of descending heights, `--gradient-chime`, rounded ends, swaying via `:nth-child()` delays/durations
- features: `<h2>` "Everything the breeze needs." - 3 cards: `air` "Tuned to the weather", `graphic_eq` "A score that never repeats", `spa` "Effortless by design"
- how_it_works: `<h2>` "Three breaths to begin." - 01/02/03 row -> column: "Plant it", "Let the wind compose", "Listen anywhere"
- testimonials: `<h2>` "Notes from the garden." - 3 cards with italic `--font-display` quote, CSS gradient-circle initials avatar, fictional name/role (potter, sound engineer, therapist)
- pricing: `<h2>` "Choose how your garden grows." - Seedling ($49), Grove ($129, `.card--featured` + "Most planted"), Canopy ($299); `check` lists; featured uses `.btn--primary`, others `.btn--ghost` (`#cta`); one-line reassurance below
- faq: `<h2>` "Quiet questions, clear answers." - 5-6 items (weather resistance, materials, power, tuning/scale, shipping & returns, recording)
- cta: `#cta` large `--gradient-panel` block, `--radius-lg`, `<h2>` "Let the wind do the rest.", `.input-group` email capture, privacy note "One email when the garden opens. No noise."
- footer: dark `--secondary`-family panel with light sage text in both themes; wordmark + tagline "Instruments for patient air.", columns Garden, Company, Legal, minimal text social links, auto-year "(c) 2025 AEOLIA"

## DO / DONT
- do: default Light; stagger `.chime__bar` animations via `:nth-child()` only; keep content visible if JS disabled
- dont: use `#ffffff`, Tailwind CDN, inline `style=` attributes, modals, or `alert()`/`confirm()`/`prompt()`
