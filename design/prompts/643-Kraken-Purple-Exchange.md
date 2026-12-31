# THEME: Kraken Purple Exchange
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 crypto exchange; crisp white canvas with commanding Kraken Purple (`#7132f5`) accent, cool blue-gray neutral scale, whisper shadows (`0 4px 24px rgba(0,0,0,0.03)`), 12px rounded (never pill) buttons, purple-subtle chips, Verde green success badges. Overrides source "Not Recommended" dark mode flag.
- brand: Wordmark "Kraken" in brand font 700 with Material Symbol in `--primary-subtle` chip; realistic English exchange copy (plausible fee %, asset counts, uptime, support hours); no external/local images or inline SVGs (CSS initial-circle avatars + optional CSS-composed hero stat card).

## TOKENS
- light: `color-scheme: light`; `--primary: #7132f5`; `--primary-hover: #5741d8` (Purple Dark); `--primary-deep: #5b1ecf`; `--primary-lift: #855bfb`; `--secondary: #5741d8`; `--primary-subtle: rgba(133, 91, 251, 0.16)`; `--primary-subtle-strong: rgba(133, 91, 251, 0.24)`; `--bg-primary: #ffffff` (ONLY sanctioned `#ffffff` canvas); `--bg-secondary: #f7f7fa`; `--bg-subtle: #fefefe`; `--text-primary: #101114`; `--text-secondary: #686b82`; `--text-muted: #9497a9` (Silver Blue: >=18px/600, meta, or dark secondary only); `--text-inverse: #ffffff`; `--text-success: #149e61` (Verde); `--text-error: #d92d20`; `--border-default: #dedee5`; `--border-strong: #c9cbd6`; `--border-success: #149e61`; `--border-error: #d92d20`; `--success-subtle: rgba(20, 158, 97, 0.16)`; `--error-subtle: rgba(217, 45, 32, 0.12)`
- dark: `.dark` + `@media (prefers-color-scheme: dark)` (`color-scheme: dark`): `--bg-primary: #101114`; `--bg-secondary: #171921`; `--bg-subtle: #1c1e28`; `--text-primary: #f4f4f7`; `--text-secondary: #9497a9`; `--text-inverse: #101114`; `--primary-hover: #855bfb`; `--primary-subtle: rgba(133,91,251,0.22)`; `--primary-subtle-strong: rgba(133,91,251,0.30)`; `--success-subtle: rgba(20,158,97,0.20)`; `--text-success: #3ecf8e`; `--text-error: #ff7a70`; `--border-default: #272a36`; `--border-strong: #3a3d4c`; `--shadow-sm: 0 4px 24px rgba(0,0,0,0.45)`; `--shadow-md: 0 8px 32px rgba(0,0,0,0.55)`
- shape: `--radius-sm: 8px`; `--radius-md: 12px` (signature buttons & cards; `999px` pill forbidden on buttons); `--radius-lg: 16px`; `--shadow-sm: 0 4px 24px rgba(0, 0, 0, 0.03)`; `--shadow-md: 0 8px 32px rgba(0, 0, 0, 0.06)`
- motion: `--spacing-gap: 1.5rem`; `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `--z-dropdown: 100`; `--z-modal: 1000`; `--z-toast: 2000`

## TYPOGRAPHY & ICONS
- fonts: `--font-brand: "Space Grotesk", system-ui, sans-serif` (500, 700); `--font-product: "Inter", system-ui, sans-serif` (400, 500, 600; `system-ui` fallback only)
- scale: Hero h1 `--font-brand` `48px` (`clamp(2rem, 4vw + 1rem, 3rem)`), weight `700`, `letter-spacing: -1px` (`-0.5px` below 48px), lh `1.2`; section h2 `32-40px`, weight `700`, `-0.5px` tracking; body `--font-product` `16px` base (>=14px essential), weight `400-600`, lh `1.6`, `--text-secondary` (no negative tracking on body)
- icons: Google `Material Symbols Outlined`: `currency_exchange`, `trending_up`, `lock`, `account_balance_wallet`, `bolt`, `verified`, `support_agent`, `check_circle`, `expand_more`, `menu`, `close`, `dark_mode`, `light_mode`, `progress_activity`

## COMPONENT OVERRIDES
- btn: `--radius-md: 12px` (NEVER pill `999px`), `--font-product` 600, `0.75rem 1.5rem`; `.btn--primary` (`--primary` bg, white text -> hover `--primary-hover` + `--shadow-md`); `.btn--subtle` (`--primary-subtle` bg, `--primary` text in light / `--primary-lift` in dark -> hover `--primary-subtle-strong`); `.btn--ghost` (transparent, `1px solid --border-default`); `.btn--danger` (`--text-error` bg, white text); focus `outline: 2px solid var(--primary)` (`--primary-lift` dark), `outline-offset: 2px`
- card: `--bg-primary` (or `--bg-subtle` on tinted sections), `1px solid var(--border-default)`, `--radius-md: 12px`, `--shadow-sm` whisper; hover `translateY(-2px)` + `--shadow-md`; `focus-within` shifts border to `--primary`
- other: `.badge--success` (`--radius-sm: 8px`, 12px/600, `--success-subtle` bg, `--text-success` text, leading `check_circle`); `.input` uses 12px radius + `0 0 0 3px var(--primary-subtle)` focus ring; `.billing-toggle` segmented `--bg-secondary` track (`12px` outer radius, active `--bg-primary` + `--shadow-sm`); BEM only; `.container` max-width ~`72rem`, breakpoints `48em`/`64em`

## SECTIONS
- header: sticky (`--z-dropdown: 100`), translucent (`rgba(255,255,255,0.9)` / dark `rgba(16,17,20,0.9)`) + `backdrop-filter: blur`, `1px solid --border-default` bottom; "Kraken" wordmark + chip, nav links, theme toggle, "Get Started" `.btn--primary`; `<48em` drawer with focus management
- hero: `.badge--success` trust marker ("Licensed · ISO 27001 certified"), 48px/700/-1px h1 ("Trade crypto with institutional-grade confidence"), 16-18px `--text-secondary` subcopy, `.btn--primary` "Create Free Account" + `.btn--subtle` "Explore Markets", optional CSS-composed BTC/USD stat card with green delta
- features: 3 cards (Deep liquidity 200+ pairs, Institutional-grade security 95% cold storage, Pro-grade trading tools) with Material Symbol in `--primary-subtle` rounded chip
- how_it_works: 3 steps (`01` Create & verify -> `02` Deposit fiat/crypto -> `03` Trade & track), numbered markers in `--font-brand` with purple accents
- testimonials: 3 cards, CSS initial avatars (`--primary-subtle` bg, `--primary` initials), name, trader role, `.badge--success` with `verified` icon
- pricing: 3 tiers (Starter free; Trader "Most Popular" with `.badge--success` + `--primary` border or `--primary-subtle` fill; Pro custom) + Monthly/Annual `.billing-toggle` (green "Save 20%" badge, `aria-live="polite"`); CTAs `.btn--subtle` / `.btn--primary` / `.btn--primary`
- faq: 5-6 items (security, fees, withdrawal times, KYC, regions, 24/7 support), 12px card triggers, `grid-template-rows: 0fr -> 1fr`, rotating `expand_more`
- cta: full-width `--primary-subtle` tinted band or whisper-shadow card; `--font-brand` h2; email capture -> loading spinner -> `.badge--success` confirmation
- footer: brand line, 4 columns (Product, Company, Legal, Support), Material Symbol social links, copyright, small-print crypto risk disclosure

## DO / DONT
- do: keep `12px` (`--radius-md`) on all buttons; pair `--primary-subtle` with `--primary` text (light) / `--primary-lift` (dark); limit `#ffffff` strictly to light `--bg-primary`; ship full dark mode
- dont: never use `999px` pill radius on buttons; never use Silver Blue (`#9497a9`) for small essential text on light backgrounds; never use external/local images or inline SVGs; never apply negative tracking to body copy
