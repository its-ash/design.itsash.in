# THEME: Ant Design
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: flat enterprise platform (2015-present, Ant Group/Alibaba); dense, component-rich enterprise UI, blue primary, subtle shadows, 6px default radius, comprehensive form/table components, pragmatic, information-heavy
- brand: coherent fictional enterprise operations/analytics console (e.g., `"AntOps"`) with realistic English copy, specific numbers, roles, and feature claims; no fake brand logos in footer

## TOKENS
- light: `:root` (`color-scheme: light`); `--primary: #1677ff`; `--primary-hover: #4096ff`; `--primary-active: #0958d9`; `--secondary: #13c2c2`; `--bg-primary: #f5f5f5`; `--bg-secondary: #fefefe` (pure `#ffffff` banned); `--bg-surface-strong: #fafafa`; `--text-primary: #1f1f1f`; `--text-secondary: #595959`; `--text-success: #52c41a`; `--text-error: #ff4d4f`; `--border-default: #d9d9d9`; `--border-subtle: #f0f0f0`; `--border-success: #52c41a`; `--border-error: #ff4d4f`; `--primary-tint-bg: #e6f4ff`; `--primary-tint-border: #91caff`; `--success-bg: #f6ffed`; `--error-bg: #fff1f0`; `--focus-ring: 0 0 0 3px rgba(22,119,255,0.16)`
- dark: `.dark` on `<html>` + `@media (prefers-color-scheme: dark)` fallback (`color-scheme: dark`; 1-line `<head>` inline `<script>` permitted to apply stored theme before paint); `--primary: #1677ff`; `--primary-hover: #69b1ff`; `--primary-active: #0958d9`; `--secondary: #13c2c2`; `--bg-primary: #0f0f0f`; `--bg-secondary: #141414`; `--bg-surface-strong: #1f1f1f`; `--text-primary: rgba(255,255,255,0.88)`; `--text-secondary: rgba(255,255,255,0.65)`; `--text-success: #49aa61`; `--text-error: #dc4446`; `--border-default: #424242`; `--border-subtle: #303030`; `--border-success: #49aa61`; `--border-error: #dc4446`; `--primary-tint-bg: #111a2c`; `--primary-tint-border: #15325b`; `--success-bg: #162312`; `--error-bg: #2a1215`; `--focus-ring: 0 0 0 3px rgba(22,119,255,0.35)`; shadows deepened to ~0.4-0.5 alpha black
- shape: `--radius-sm: 4px; --radius-md: 6px; --radius-lg: 8px; --radius-pill: 999px`; `--shadow-sm: 0 1px 2px rgba(0,0,0,0.05); --shadow-md: 0 2px 8px rgba(0,0,0,0.08); --shadow-lg: 0 6px 16px rgba(0,0,0,0.1)`; `.container { max-width: 1152px; }`; `--space-1`..`--space-24`, `--spacing-gap: 1rem`; `--z-header: 900; --z-dropdown: 1000; --z-modal: 1050; --z-toast: 1100`
- motion: `--ease-standard: cubic-bezier(0.645, 0.045, 0.355, 1); --transition-fast: 0.15s var(--ease-standard); --transition-normal: 0.25s var(--ease-standard)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` (400/500/600/700) + `JetBrains Mono` (400/500) bound to `--font-base`, `--font-display`, `--font-mono`, keeping Ant system/CJK fallbacks (`-apple-system, 'Segoe UI', 'PingFang SC', 'Microsoft YaHei'`) after Inter/JetBrains Mono
- scale: `--text-xs` through `--text-5xl` (14px base density); `clamp()` on H1
- icons: Material Symbols Outlined (`light_mode`/`dark_mode`, `menu`, `progress_activity`, `inbox`, `check_circle`, `error`, `expand_more`, `table_chart`, `bolt`, `verified_user`, `arrow_forward`, `format_quote`, `person`, `mail`, `language`)

## COMPONENT OVERRIDES
- btn: `--radius-md` (6px), weight 400, min 44x44px touch target (supersedes native 32px; keep density via 14px type + compact padding); default hover shifts text/border to `--primary`, primary hover shifts bg to `--primary-hover`; `:focus-visible { outline: none; box-shadow: var(--focus-ring); }`; `:active { transform: scale(0.97); }`; `.btn--loading` rotates `progress_activity`; `.btn--danger` uses error tokens; `.btn--success`/`.btn--error` use `--text-success`/`--text-error`
- card: `bg: var(--bg-secondary); border: 1px solid var(--border-default); border-radius: var(--radius-lg); box-shadow: var(--shadow-sm); padding: var(--space-6)`; `.card--interactive:hover` -> `--shadow-md` + `translateY(-2px)`; `:focus-within` highlights border with `--primary` + `--focus-ring`; `.card--featured` uses primary border + `"Most popular"` badge + elevation
- other: `.badge` (`--primary-tint-bg`, `--success-bg`, `--error-bg` tint tokens instead of hardcoded white, `::before` status dot + text); hero table (`border-collapse: collapse; font-size: var(--text-sm)`; `th` left-aligned, weight 500, `--text-secondary`, `--bg-surface-strong`, `border-bottom: var(--border-default)`; `td` padding `var(--space-2) var(--space-3)`, `--border-subtle` row borders, `tbody tr:hover { background: var(--bg-surface-strong); }`); custom BEM CSS ordered tokens -> base/reset -> layout -> components -> section-specific -> utilities -> reduced-motion (Tailwind CDN optional if mapped to tokens)

## SECTIONS
- header: sticky (`--z-header`), `.nav` with Material Symbol + wordmark, Features/How It Works/Pricing/FAQ links, theme toggle, `.btn--primary` `"Get started"`; mobile `menu` button opens `--z-dropdown` panel with shadow/border + Esc close
- hero: left col `.badge` pill (`"New · v2.0"`), H1, 1-sentence subcopy, `"Start free trial"` (primary) + `"Book a demo"` (default), trust line (`"No credit card · 14-day trial · SOC 2 Type II"`); right col static HTML/CSS product console card (header + `.badge`, toolbar with search `.input`, compact table with `.badge--success`/`.badge--error` status column, non-interactive presentation)
- features: 3 `.card--interactive` cards with icon in tinted square (`table_chart`, `bolt`, `verified_user`), H3, dense copy, `"Learn more"` + `arrow_forward`
- how_it_works: 3 steps with numbered tinted circles (1-3) + Material Symbol + H3 + short text, horizontal CSS connector line on desktop
- testimonials: 3 cards with `format_quote`, quote, divider, author row (tinted circle avatar with `person`, name, role/company in `--text-secondary`)
- pricing: 3 tiers (Starter free, Business `$29/user/mo` `.card--featured` `"Most popular"`, Enterprise `"Contact sales"`); `check_circle` feature lists; full-width CTAs; optional monthly/annual segmented toggle (`aria-checked`, `aria-live`)
- faq: 6 enterprise Q&As (SSO/SAML, data residency, migration, support SLA, uptime, billing) in `<details>/<summary>` with `expand_more` rotating 180deg
- cta: full-width `--primary-tint-bg` band, surface card with `.input-group` + `.btn--primary` (1-1.5s loading -> `"Check your inbox for your workspace link"` or error)
- footer: top border, brand blurb + 3-4 link columns (Product, Company, Resources, Legal), bottom copyright + neutral links (`mail`, `language`)

## DO / DONT
- do: use tint tokens (`--primary-tint-bg`, `--success-bg`, `--error-bg`) so badges/banners flip cleanly in dark mode; apply 1px borders + subtle shadows on every surface; allow 1-line `<head>` theme script before paint
- dont: use pure `#ffffff` as a token value (use `#fefefe`), hardcode `#4096ff`/`#0958d9`/`white` in component rules, or make the static hero console table look interactive without working
