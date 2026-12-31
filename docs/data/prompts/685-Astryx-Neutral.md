# THEME: Astryx Neutral
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2026 Meta neutral minimalist system; muted monochrome corporate-dashboard aesthetic on warm paper-white; ink IS the accent (zero chromatic accents except semantic success/error); calibrated legibility (`>= 7:1` body target, `>= 4.5:1` min); depth via subtle borders, spacing, restrained motion, no heavy shadows
- brand: "Astryx" (fictional calm-workspace SaaS); realistic English copy, no lorem ipsum; zero external images (CSS monochrome panels + monogram circles)

## TOKENS
- light: `:root, html.light`: `--bg-primary: #F8F4ED` (warm paper); `--bg-secondary: #fefefe` (calibrated from `#FFFFFF` per no-pure-white rule); `--primary: #15110C` (ink accent); `--secondary: #4E606F` (muted slate); `--text-primary: #15110C`; `--text-secondary: #4E606F`; `--text-success: #1E6B40`; `--text-error: #B3261E`; `--border-default: rgba(5, 54, 89, 0.10)`; `--border-strong: rgba(21, 17, 12, 0.22)`; `--border-success: var(--text-success)`; `--border-error: var(--text-error)`
- dark: `html.dark` + `@media (prefers-color-scheme: dark) { html:not(.light):not(.dark) }` (`localStorage` key `astryx-theme`): `--bg-primary: #111112`; `--bg-secondary: #1F1F22`; `--primary: #F4F1EA`; `--secondary: #A3ACB6`; `--text-primary: #F4F1EA`; `--text-secondary: #A3ACB6`; `--text-success: #6BC98F`; `--text-error: #F2A2A2`; `--border-default: rgba(244, 241, 234, 0.12)`; `--border-strong: rgba(244, 241, 234, 0.28)`
- shape: `--radius-sm: 8px`; `--radius-md: 12px` (default); `--radius-lg: 20px`; `--shadow-sm: 0 1px 2px rgba(21, 17, 12, 0.05)` (dark `rgba(0,0,0,...)`); `--shadow-md: 0 10px 30px rgba(21, 17, 12, 0.07)` (subtle only); `--spacing-gap: 1.5rem`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; container max-width ~1120px
- motion: `--transition-fast: 175ms`; `--transition-normal: 410ms`; `--ease-standard: cubic-bezier(0.24, 1, 0.4, 1)`; theme cross-fade on surfaces at `410ms`; optional IntersectionObserver 12px fade/translate `.in-view` reveal

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-base: 'Figtree', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif` (weights 400-800; Figtree mandatory primary over system fallback)
- scale: fluid `clamp()` type scale; calibrated contrast for maximum legibility
- icons: Google Material Symbols Outlined variable font (`'FILL' 0, 'wght' 500, 'GRAD' 0, 'opsz' 24`); `tune`, `accessibility_new`, `dashboard`, `link`, `design_services`, `rocket_launch`, `format_quote`, `check`, `expand_more`, `dark_mode`, `light_mode`, `menu`, `close`, `error`, `check_circle`, `progress`

## COMPONENT OVERRIDES
- btn: padding `0.875rem 1.75rem`, `--radius-md`, weight 600, `175ms` transitions; `.btn--primary` `--primary` bg + `--bg-primary` text (auto-inverts); `.btn--secondary` ghost with `1px solid var(--border-default)`; `.btn--icon` 44px square; `.btn--danger` error-driven, distinct in both themes
- card: `--bg-secondary`, `1px solid var(--border-default)`, `--radius-md`, ~1.75rem padding; hover `translateY(-2px)` + `--border-strong` / `--shadow-sm`; `.card--skeleton` (`color-mix` shimmer ~1.4s) + `.card--empty`; `.card--featured` inverted monochrome surface (`#15110C` bg + `#F8F4ED` text in light; inverted in dark) + "Most popular" badge + `--shadow-md`
- other: clean custom CSS in `style.css` using `@layer tokens, reset, layout, components, utilities` (no Tailwind CDN) + BEM + `.container`/`.section`; Flexbox only (`flex: 1 1 280px` wrap, no CSS Grid); `::selection` uses `--primary` bg + `--bg-primary` text; pricing Monthly/Annual switch (`role="switch"`, `aria-checked`, "Annual - save 20%", JS updates existing DOM text + `aria-live`, reserved price width); FAQ `.faq__trigger` (`grid-template-rows: 0fr -> 1fr`, 180deg `expand_more`); no modal

## SECTIONS
- header: sticky translucent `--bg-secondary` + `backdrop-filter: blur(10px)` + hairline `--border-default`; "Astryx" wordmark, nav (Features, How it works, Pricing, FAQ), theme toggle, "Start free" button; mobile `menu` panel `< 768px` (`--z-dropdown`)
- hero: centered flex; eyebrow badge, `h1`, subheadline, "Start free" (`#pricing`) + ghost "See how it works" (`#how-it-works`), meta row ("99.9% uptime · SOC 2 Type II · WCAG 2.2 AA"), optional CSS-only monochrome muted dashboard-card cluster
- features: 3 cards (icon, title, description; 3->1 col)
- how_it_works: 3 numbered steps (`01`, `02`, `03`) with icon, title, description; desktop connector line, mobile stack (`flex-start`/`stretch` justified)
- testimonials: 3 cards with `format_quote`, quote, CSS monogram avatar circle, name, role
- pricing: Monthly/Annual toggle + 3 tiers: Starter (free), Pro (paid, `.card--featured` "Most popular"), Enterprise (custom); `check` feature lists (`flex-start` justified) + CTA per tier
- faq: 5 accordion items (free plan, migration, accessibility, security, team support)
- cta: inverted monochrome band (ink bg + paper text in light; inverted in dark) with headline, inverted-contrast `.input-group` email capture (blur + submit validation, ~1s loading -> `.btn--success` + reset)
- footer: brand blurb col + 3 link cols (Product, Company, Resources) + bottom bar ("© 2026 Astryx" + Privacy, Terms, Status)

## DO / DONT
- do: target `>= 7:1` body contrast (`>= 4.5:1` min) across both themes; toggle classes/text/ARIA on existing DOM nodes only
- dont: never use chromatic accents outside success/error; never use `#FFFFFF` (use `#fefefe`), Tailwind CDN, CSS Grid, inline styles/scripts, SVGs, emojis, or JS-injected DOM nodes
