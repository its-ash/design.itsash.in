# THEME: Playful
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Warm-indie creator aesthetic; friendly, informal, approachable human English copy (never corporate); "Sun-Warm Peach" light default + "Espresso" warm-brown dark mode (overrides source "Dark Mode: None")
- brand: Invent a believable creator/indie-maker toolkit product; original on-brand copy across all sections (no lorem ipsum); visual direction governs palette conflicts (`#F5C8A0` canvas, `#2A1A10` ink, `#E86820` accent)

## TOKENS
- light: `--bg-primary: #F5C8A0` (canvas); `--bg-secondary: #F7DEC6` (cards, inputs); `--bg-tertiary: #E8B88E` (alt section bands, icon chips); `--text-primary: #2A1A10`; `--text-secondary: #6B4A35`; `--accent: #E86820`; `--accent-hover: #D4581A`; `--accent-soft: rgba(232, 104, 32, 0.14)`; `--on-accent: #2A1A10` (~5:1 AA on accent; `#FEFEFE` allowed only for large bold display >= 18.66px bold; near-white is `#FEFEFE`, never `#FFFFFF`); `--text-success: #2F7D4F`; `--text-error: #C0392B`; `--border-default: rgba(42, 26, 16, 0.18)`; `--border-error: #C0392B`; `--border-success: #2F7D4F`; `--shadow-sm: 0 2px 8px rgba(42, 26, 16, 0.10)`; `--shadow-md: 0 8px 24px rgba(42, 26, 16, 0.16)`
- dark: `.dark` ("Espresso", warm browns only, never cold grays): `--bg-primary: #1F130B`; `--bg-secondary: #2A1B10`; `--bg-tertiary: #3A2818`; `--text-primary: #F7DEC6`; `--text-secondary: #C9A98C`; `--accent: #F07830`; `--accent-hover: #FF8A40`; `--accent-soft: rgba(240, 120, 48, 0.18)`; `--on-accent: #1F130B`; `--text-success: #7FCB9B`; `--text-error: #F09080`; `--border-default: rgba(247, 222, 198, 0.22)`; `--border-error: #F09080`; `--border-success: #7FCB9B`; `--shadow-sm: 0 2px 8px rgba(0, 0, 0, 0.35)`; `--shadow-md: 0 8px 24px rgba(0, 0, 0, 0.45)`
- shape: `--radius-sm: 6px`; `--radius-md: 8px` (base); `--radius-lg: 16px`; `--radius-pill: 999px`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`; `--z-modal: 1100`; `--z-toast: 1200`
- motion: `--transition-fast: 200ms`; `--transition-normal: 350ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `--ease-bounce: cubic-bezier(0.34, 1.56, 0.64, 1)` (bouncy click return); hover `scale(1.03)` over `200ms`; reduced-motion disables transforms, scaling, and scroll-reveal (opacity fades only)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Syne` (400, 500, 700, 800); `--font-display: 'Syne', sans-serif`; `--font-base: 'Syne', sans-serif` (optional Google Fonts `Nunito` for long-form body readability only; Syne mandatory for display)
- scale: display headlines 800, hero `clamp(2.75rem, 7vw, 5rem)`; section headings, buttons, nav, prices 700 (`clamp()` prices); body copy 400-500
- icons: Google Material Symbols Rounded (`material-symbols-rounded`); glyphs: `light_mode`, `dark_mode`, `check_circle`, `person`, `format_quote`, `star` (`font-variation-settings: 'FILL' 1`), `keyboard_arrow_down`, `priority_high`, `progress`

## COMPONENT OVERRIDES
- btn: `.btn` Syne 700, `--radius-md`, `gap: 0.5rem`, min 44x44px; hover `scale(1.03)` at `--transition-fast`; active `scale(0.97)` returning with `--ease-bounce`; variants `.btn--accent` (`--accent` bg, `--on-accent` text), `.btn--ink` (ink bg, `--bg-secondary` text), `.btn--ghost` (transparent, `--border-default`), `.btn--danger` (distinct in both themes); loading `.is-loading` uses CSS border-spinner or rotating `progress`
- card: `.card` on `--bg-secondary`, `--radius-md`, `--shadow-sm`; hover `translateY(-4px) scale(1.03)` at `200ms` + `--shadow-md`; `:focus-within` border in `--accent`; `.card--featured` uses `--accent` border, `--radius-pill` badge, elevated shadow, larger desktop footprint
- other: tonal banding alternating `--bg-primary` and `--bg-tertiary`; `.input-group` pairs `--border-success` + `check_circle` (valid) and `--border-error` + `priority_high` + `--text-error` (invalid); CSS-only blobs (`border-radius`) and dotted textures (gradients); no modals (mobile nav panel is only overlay at `--z-dropdown`)

## SECTIONS
- header: sticky on `--bg-primary` with `--shadow-sm`; left Syne 800 wordmark; anchor nav links with underline-grow hover (`scroll-margin-top` on target sections); `light_mode`/`dark_mode` toggle; CTA button; <768px hamburger panel at `--z-dropdown`
- hero: centered flex column; CSS-only blob behind Syne 800 `clamp(2.75rem, 7vw, 5rem)` headline with 1 keyword in accent span or CSS hand-drawn underline; 2-line max `--text-secondary` subhead; dual CTAs (`.btn--accent` + `.btn--ghost`); social-proof chip row (3-4 overlapping `person` avatar circles + "Loved by 12,000+ creators"); bounce-in entrance
- features: 3 cards (3-up -> 1-up <768px); 28px Material Symbol inside `--bg-tertiary` circle, Syne 700 title, 400 body; hover lift + `--shadow-md`
- how_it_works: 3 steps with oversized Syne 800 numerals (`01`, `02`, `03`) in `--accent` + Material Symbol; desktop horizontal row joined by CSS pseudo-element dashed connector line, vertical <768px; staggered IntersectionObserver `.is-visible` reveal
- testimonials: 3 cards with `format_quote`, quote copy, `person` avatar circle on `--accent-soft`/`--bg-tertiary`, name (700) + role (`--text-secondary`), 5 filled `star` icons (`FILL 1`); same hover lift as feature cards
- pricing: 3 tiers + Monthly/Yearly segmented toggle (`aria-pressed`, `aria-live="polite"` "Yearly billing selected, 20% saved", "Save 20%" pill chip, brief price-swap fade); middle `.card--featured` ("Most Popular" `--radius-pill` badge, `--accent` border, larger desktop footprint, `.btn--accent`); outer tiers `.btn--ink`/`.btn--ghost`; `check_circle` feature lists
- faq: 5-6 items; full-row `<button aria-expanded>` (min 44px height, Syne 700 question, `keyboard_arrow_down` rotating 180deg); one-open-at-a-time; `grid-template-rows: 0fr -> 1fr` at `--transition-normal`; close with "Still curious? Contact us ->" link
- cta: full-width `--accent` band, `--on-accent` text, Syne 800 headline, inline `.input-group` + `.btn--ink` email capture; loading (`aria-busy`), success (`--text-success` + icon + "You're on the list!"), error (`--border-error`, `priority_high`, `--text-error`) via `aria-live="polite"`
- footer: `--bg-tertiary` warm band; brand + 1-line blurb; 3 columns (Product, Company, Support) with hover underlines; Material Symbol social icons in `--radius-pill` circles (`scale(1.03)` hover); dynamic copyright year

## DO / DONT
- do: keep Sun-Warm Peach as default light theme and Espresso strictly warm-brown; enforce light-on-dark / dark-on-light contrast pairing; use `--on-accent` for normal text on `--accent`; pair every state with Material Symbol + text
- dont: never use `#FFFFFF` (use `#FEFEFE` for near-white, and on accent only for >= 18.66px bold); never use cold/corporate grays in dark mode or footer; never use raster images, inline SVGs, local icons, or emoji-as-icons; never allow horizontal overflow
