# THEME: Shopify Polaris
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: `claude-artisan/flat-platform` (2017-present); merchant-admin focused, calm, legible, restrained color, flat card-based layout with "quiet affordance" (single thin 1px border repeated identically on nav, card, and input; no heavy shadow)
- brand: coherent fictional merchant product (e.g., order and inventory analytics dashboard for independent merchants); English copy following Polaris content guidelines: sentence case, verb-first button labels ("Start free trial"), plain language, no exclamation marks, no hype

## TOKENS
- light: `--color-bg:#f1f2f4`; `--color-surface:#ffffff` (explicit spec exception to near-white `#fefefe` rule); `--color-surface-strong:#f6f6f7`; `--color-border:#d2d5d9`; `--color-text:#1a1c1d`; `--color-text-muted:#5c5f62`; `--color-primary:#008060` (`.btn--primary:hover` `#006e52`); `--color-accent:#2c6ecb`; `--color-critical:#d82c0d`; required aliases: `--primary`->`--color-primary`, `--secondary`->`--color-accent`, `--bg-primary`->`--color-bg`, `--bg-secondary`->`--color-surface-strong`, `--text-primary`->`--color-text`, `--text-secondary`->`--color-text-muted`, `--text-success` & `--border-success` (from Polaris green), `--text-error` & `--border-error` (from `--color-critical`), `--border-default`->`--color-border`
- dark: mandatory (`@media (prefers-color-scheme:dark)` + `.dark` on `<html>`, `localStorage` persistence, validate WCAG AA); `--color-bg:#1a1c1d`; `--color-surface:#232527`; `--color-surface-strong:#2c2f31`; `--color-border:#45484a`; `--color-text:#e3e5e7`; `--color-text-muted:#a4a8ab`; `--color-primary:#008060` (filled buttons w/ white text); `--color-primary-strong:#4cd0ab` (primary text/links on dark); `--color-accent:#7cb1f2`; `--color-critical:#ff5c40`; adjust `--focus-ring` and `.badge` colors for dark surfaces
- shape: radii `--radius-sm:6px`, `--radius-md:8px`, `--radius-lg:12px`, `--radius-pill:999px`; shadows `--shadow-sm`, `--shadow-md`, `--shadow-lg`; `--spacing-gap`, `--space-6` card padding, `--card-divider`, `--focus-ring`; container max-width 1120px; `--z-dropdown:1000`, `--z-modal:1100`, `--z-toast:1200`
- motion: `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; `--transition-fast:120ms`; `--transition-normal:200ms`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` via `<link>`; `--font-sans:'Inter', -apple-system, 'Segoe UI', 'Helvetica Neue', system-ui, sans-serif` (retains native Polaris system fallback stack)
- scale: Polaris `--text-*` scale tokens; single `h1` in hero with logical `h2`/`h3` hierarchy
- icons: Google Material Symbols (Outlined) via ligatures (`storefront`, `insights`, `inventory_2`, `trending_up`, `verified`, `support_agent`, `check`, `close`, `expand_more`, `arrow_forward`, `progress`, `light_mode`, `dark_mode`)

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--critical`; `.btn:hover`->`--color-surface-strong`; `.btn--primary:hover`->`#006e52`; `:focus-visible` uses `--focus-ring`; `.is-loading` uses CSS spinner or rotating `progress` icon
- card: `.card` with `--color-surface`, 1px `--color-border`, `--radius-lg`, `--shadow-md`, `--space-6` padding; interactive hover shifts to `--shadow-lg` and/or `translateY(-2px)`; `.card--skeleton` shimmer; `.card--empty` centered flex with Material icon
- other: Tailwind CSS via `@layer`/`@apply` inside BEM component classes (never scattered utility classes in HTML); preserve base `.nav`, `.btn`, `.btn--primary`, `.card`, `.input`, `.input-group`, `.badge`; `.input` focus uses accent border + `--focus-ring`; no modal on page (if requested later, use `--z-modal` and centered flex backdrop)

## SECTIONS
- header: `.nav` (1px border); `storefront` icon + wordmark, section anchor links, theme toggle (`light_mode`/`dark_mode`, `aria-pressed`, `aria-label` "Switch to dark theme"/"Switch to light theme"), primary CTA; collapses to stacked column on mobile
- hero: `.badge` eyebrow (e.g., "New"), single `h1`, muted subcopy, `.btn--primary` + secondary `.btn`, CSS-built Polaris product preview card (stat rows, badges, bars; no external images)
- features: 3 `.card`s in 3-col->1-col flex grid; Material icon in `--color-surface-strong` tile, `h3` title, muted description, hover elevation
- how_it_works: 3 steps with numbered `.badge` (01/02/03), `h3` title, short copy; vertical stack on mobile
- testimonials: 3 quote `.card`s with quote text, CSS initials-circle avatar, name, merchant role, optional Material star rating
- pricing: 3 `.card` tiers; middle tier `.card--highlight` with primary border, "Most popular" `.badge`, `.btn--primary` (default `.btn` on others); realistic price + `check` feature list; optional monthly/annual toggle with `aria-pressed`
- faq: 5-6 questions using native `<details>`/`<summary>` styled to Polaris (1px border, `--radius-md`, `expand_more` rotating via CSS on `[open]`)
- cta: full-width `.card`, headline, supporting copy, email `.input-group` (label + `.input` + `.btn--primary` submit) resolving `.is-loading` -> `.is-success`/`.is-error` with icon + `aria-live` message
- footer: `footer` > `nav[aria-label="Footer"]` with labeled link columns (Product, Company, Support, Legal) to real section anchors, copyright line, icon-only links with `aria-label`s

## DO / DONT
- do: preserve all Polaris `:root` tokens unchanged alongside alias tokens; repeat thin 1px border identically across nav, card, and input; validate every section in both light and dark modes
- dont: no exclamation marks, no hype, no lorem ipsum, no external images, no modals on initial page, no raw inline SVGs or local icon files, no utility classes in HTML
