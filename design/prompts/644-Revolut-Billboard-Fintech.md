# THEME: Revolut Billboard Fintech
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 digital banking; flat stadium-scale billboard typography (136px max, weight 500), binary near-black (`#191c1f`) and `#ffffff` alternating sections, universal `9999px` pill buttons, ZERO shadows anywhere, `opacity: 0.85` global hover language.
- brand: Text-only wordmark "Revolut" (`--font-display`, 500); concise confident English fintech copy (no lorem ipsum, no external images).

## TOKENS
- light: `color-scheme: light`; `--primary: #494fdf` (Azul accent); `--secondary: #00a87e` (Teal: icons, checks, borders, large text only); `--bg-primary: #ffffff` (A-surface, ONLY permitted `#ffffff` with tinted-section `--bg-card`); `--bg-secondary: #f4f4f4` (B-surface & default card); `--bg-inverse: #191c1f` (Hero, CTA, Footer); `--bg-card: #f4f4f4`; `--text-primary: #191c1f`; `--text-secondary: #545c64` (AA derivative of `#8d969e`; raw `#8d969e` only >=24px/icons/deco); `--text-inverse: #fefefe`; `--text-success: #00805c`; `--text-error: #cc2f3d`; `--text-warning: #9a5b00`; `--border-default: #e5e7e9`; `--border-strong: #191c1f`; `--border-error: #e23b4a`; `--border-success: #00a87e`; `--danger: #e23b4a`; `--warning: #ec7e00`; `--focus-ring: #494fdf`
- dark: `.dark` + `@media (prefers-color-scheme: dark)` (`color-scheme: dark`): `--primary: #737cf6`; `--secondary: #00a87e`; `--bg-primary: #191c1f`; `--bg-secondary: #22262b`; `--bg-inverse: #101215` (deeper near-black so billboard stays distinct); `--bg-card: #22262b`; `--text-primary: #fefefe`; `--text-secondary: #a9b1ba`; `--text-inverse: #fefefe`; `--text-success: #3ddbad`; `--text-error: #ff7080`; `--text-warning: #ffb066`; `--border-default: #31363b`; `--border-strong: #fefefe`; `--border-error: #e23b4a`; `--border-success: #00a87e`; `--danger: #e23b4a`; `--warning: #ec7e00`; `--focus-ring: #737cf6`
- shape: `--radius-sm: 12px`; `--radius-md: 20px`; `--radius-lg: 32px`; `--radius-pill: 9999px` (universal button & toast radius); `--shadow-sm: none`; `--shadow-md: none` (MUST be `none`; zero `box-shadow`, `text-shadow`, or `drop-shadow` anywhere)
- motion: `--spacing-gap: 1.5rem`; `--spacing-section: clamp(4rem, 10vw, 8rem)`; `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `--z-dropdown: 10`; `--z-modal: 100`; `--z-toast: 200`; alias `--rui-accent`, `--rui-success`, `--rui-danger`, `--rui-warning` as `var()` references only; `localStorage` key `rui-theme` (3-5 line inline `<head>` bootstrap permitted to prevent flash)

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Onest', system-ui, sans-serif` (400, 500; Google Fonts substitute for commercial Aeonik Pro); `--font-base: 'Inter', system-ui, sans-serif` (400, 500, 600)
- scale: CSS utility classes with `em` tracking: `.display-hero` (`clamp(3rem, 9.5vw, 8.5rem)` = 136px max, 500, `-0.02em` = -2.72px at 136px, lh `1.00-1.02`); `.display-1` h2 (`clamp(2.5rem, 5.5vw, 4.5rem)`, 500, `-0.02em`, lh `1.05`); `.display-2` h3 (`clamp(1.375rem, 2.5vw, 1.75rem)`, 500, `-0.01em`, lh `1.15`); `.text-lg` (`1.125rem`, 400, `+0.01em`, lh `1.65`); `.text-body` (`1rem`, 400, `+0.015em`, lh `1.6`); `.eyebrow` (`0.8125rem` uppercase, 500, `+0.12em`, lh `1.2`)
- icons: Google `Material Symbols Rounded` (`display=block`, `'FILL' 0, 'wght' 400, 'GRAD' 0, 'opsz' 24`, plus `.icon--fill` `'FILL' 1`): `credit_card`, `bolt`, `verified_user`, `star`, `person`, `check`, `expand_more`, `menu`, `dark_mode`, `light_mode`, `check_circle`, `error`, `close`

## COMPONENT OVERRIDES
- btn: `--radius-pill: 9999px`, `14px 32px` padding, Inter 500 `1rem` `+0.01em`, min-height 48px; `.btn--primary` (`--bg-inverse`/`--text-inverse`), `.btn--inverse` (`#fefefe`/`#191c1f`), `.btn--secondary` (`#f4f4f4`/`#191c1f`), `.btn--outline` (`2px solid --border-strong`), `.btn--accent` (`#494fdf`, white), `.btn--danger` (`#cc2f3d`, white, `1px solid #e23b4a`); hover `opacity: 0.85`; focus `outline: 2px solid var(--focus-ring); outline-offset: 3px` (never `box-shadow`); loading 18px CSS border spinner
- card: `--radius-lg: 32px`, `padding: clamp(1.5rem, 3vw, 2rem)`, `--bg-card`, `1px solid --border-default`, zero shadow; overrides: `--bg-card: #ffffff` on tinted (`--bg-secondary`) light sections; `rgba(254,254,254,0.05)` + `border-color: rgba(254,254,254,0.14)` on inverse sections; hover `translateY(-2px)` + border `-> --primary`
- other: `.toast` fixed bottom-center pill (`--radius-pill`, `--z-toast: 200`, `--bg-inverse`/`--text-inverse` light, `#fefefe`/`#191c1f` dark, 4s auto-dismiss, `close` icon); container `max-width: 75rem`; strict BEM; optional IntersectionObserver `.reveal` (`translateY(8px)` -> 0, disabled on reduced motion); no modals in scope

## SECTIONS
- header: `--bg-primary`, flat 72px sticky (`--z-dropdown: 10`), `1px solid --border-default` bottom (no blur, no shadow); "Revolut" wordmark, links, theme toggle, CTA pill; `<768px` `menu` dropdown; `scroll-padding-top: 88px`
- hero: `--bg-inverse`; centered column, `.eyebrow` ("The global money app"), `h1.display-hero` ("Your money, without borders."), `.text-lg` subcopy (~34ch), `.btn--inverse` "Get started" + `.btn--outline` "See how it works", 3 display-font stats ("45+ currencies", "35M+ customers", "160+ countries")
- features: `--bg-primary`; `.eyebrow` + `h2.display-1` ("Everything your money does. One app."); 3 `.card`s with 48px pill icon badge (`credit_card`, `bolt`, `verified_user`) + `h3.display-2` + `.text-body`
- how_it_works: `--bg-secondary`; 3 `.step`s with 56px circle badges (`2px solid --border-strong`, display font `01`/`02`/`03`), desktop `1px` pseudo-element connector line (hidden `<768px`), non-interactive (no hover)
- testimonials: `--bg-primary`; 3 `<figure>` `.testimonial` cards, 5 `.icon--fill` `star`s + sr-only "Rated 5 out of 5 stars", 48px circle avatar (`person` icon), quotes by Amara Chen (Singapore), Daniel Okafor (Lagos), Sofia Marques (Lisbon)
- pricing: `--bg-secondary`; 3 `.tier` cards (`Standard $0/month`, `Premium $9.99/month`, `Metal $16.99/month`), `check` lists (`--secondary` teal; `--primary` blue inside featured); `.tier--featured` uses `--bg-inverse`, `--text-inverse`, `2px solid var(--primary)` border, `--radius-pill` "Most popular" badge (`#494fdf`, white), `.btn--inverse`; outer tiers `.btn--outline`
- faq: `--bg-primary`; 6 `.faq-item`s, `grid-template-rows: 0fr -> 1fr`, rotating `expand_more`, one open at a time
- cta: `--bg-inverse`; `h2.display-1` ("Ready to live without borders?") + `.text-lg` + stretched email capture (`align-items: stretch`, stacked `<640px`) + `.btn--inverse` "Get early access" -> `.is-loading` -> `.is-success` + `.toast`
- footer: `--bg-inverse` + `1px` divider; wordmark + tagline, 4 link columns (Product, Company, Resources, Legal), text-pill social links ("X", "Instagram", "LinkedIn"), `© 2026 Revolut concept`

## DO / DONT
- do: keep `--shadow-sm: none; --shadow-md: none`; use `opacity: 0.85` as universal hover feedback; use `2px` `--primary` border or surface contrast for depth; preserve alternating section rhythm across both modes
- dont: zero `box-shadow`, `text-shadow`, `drop-shadow`, or header `backdrop-filter` blur anywhere; never use Material Symbols for social brand logos (use text pills); never use `#8d969e` for small body text; never self-host Aeonik Pro or add modals
