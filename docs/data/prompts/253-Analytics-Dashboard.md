# THEME: Analytics Dashboard
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: flat-platform Data & Engineering UI (Stripe Dashboard / Vercel Analytics / modern admin); dense, scannable, function-first legibility; 1px `--hairline` borders on every surface, uppercase letter-spaced KPI labels, tabular numerals; flat surfaces with subtle shadows only
- brand: fictional B2B data/engineering analytics product (consistent invented English name across all sections; technical copy on metrics, events, pipelines, SQL, funnels; zero lorem ipsum)

## TOKENS
- light: default in `:root`; canvas `#f5f6f8` (`#ffffff` permitted ONLY for card surfaces on `#f5f6f8`, use `#fefefe` elsewhere); `--color-bg:#f5f6f8`; `--color-surface:#ffffff`; `--color-surface-strong:#eef0f4`; `--color-border:#e2e5eb`; `--color-text:#1b2130`; `--color-text-muted:#5b6274`; `--color-primary:#4f46e5` (indigo); `--color-accent:#16a34a` (green positive/accent); `--color-negative:#dc2626` (errors, negative deltas, destructive ONLY); `--hairline:1px solid var(--color-border)`; `--shadow-sm:0 1px 2px rgba(16,24,40,0.06)`; `--shadow-md:0 2px 8px rgba(16,24,40,0.08)`; `--shadow-lg:0 8px 24px rgba(16,24,40,0.10)`; aliases: `--primary:var(--color-primary)`, `--secondary:var(--color-accent)`, `--bg-primary:var(--color-bg)`, `--bg-secondary:var(--color-surface)`, `--text-primary:var(--color-text)`, `--text-secondary:var(--color-text-muted)`, `--text-success:var(--color-accent)`, `--text-error:var(--color-negative)`, `--border-default:var(--color-border)`, `--border-error:var(--color-negative)`, `--border-success:var(--color-accent)`
- dark: mandatory under `@media (prefers-color-scheme: dark)` then `.dark` class; `--color-bg:#0f1218`; `--color-surface:#161b24`; `--color-surface-strong:#1e2430`; `--color-border:#2a3140`; `--color-text:#e9edf4`; `--color-text-muted:#98a1b3`; `--color-primary:#818cf8`; `--color-accent:#4ade80`; `--color-negative:#f87171`; reduced shadow opacity (rely on hairlines for elevation); `color-mix()` tints mix against `var(--color-surface)` or `transparent` (never `white`)
- shape: `--radius-sm:6px`; `--radius-md:10px`; `--radius-lg:14px`; `--radius-pill:999px`; `--space-1:4px`; `--space-2:8px`; `--space-3:12px`; `--space-4:16px`; `--space-6:24px`; `--space-8:32px`; `--space-12:48px`; `--space-16:64px`; `--space-24:96px`; `--spacing-gap:var(--space-4)`; ordered `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--ease-standard:cubic-bezier(0.2, 0, 0, 1)`; `--transition-fast:150ms var(--ease-standard)`; `--transition-normal:300ms var(--ease-standard)`

## TYPOGRAPHY & ICONS
- fonts: `--font-sans:'Inter', 'Helvetica Neue', system-ui, sans-serif` (400, 500, 600, 700); `--font-mono:'IBM Plex Mono', ui-monospace, monospace` (400, 500, 600; for numbers, badges, step indicators, KPI deltas); `--tabular:'tnum' 1, 'lnum' 1` (`font-feature-settings`)
- scale: `--text-xs:0.75rem`; `--text-sm:0.875rem`; `--text-base:1rem`; `--text-lg:1.125rem`; `--text-xl:1.375rem`; `--text-2xl:1.75rem`; `--text-3xl:2.25rem`; `--text-4xl:3rem`
- icons: Google Material Symbols (Outlined) only (`light_mode`, `dark_mode`, `menu`, `arrow_upward`, `arrow_downward`, `check`, `close`); no SVGs, local files, or emoji icons

## COMPONENT OVERRIDES
- btn: `--radius-md`, `--hairline` border, `--transition-fast`, hover `--color-surface-strong`; `.btn--primary`, `.btn--danger`, `.btn--loading` (CSS border spinner or animated Material Symbol), `.btn--success`, `.btn--error`
- card: `--color-surface`, `--hairline`, `--radius-lg`, `--shadow-sm`; hover `--shadow-md` + `translateY(-2px)` on interactive cards; `.skeleton` (~600ms hero preview simulated load + modal buffering); `.empty-state` (demo modal failure fallback)
- other: custom CSS only (no Tailwind) with `@layer tokens, base, components, sections, utilities`; strict BEM (`.pricing__tier--featured`); pure-CSS charts only (flex `div` bars, no SVG/canvas/chart libs, with `aria-label` + visible text summary); `.input` focus 3px `color-mix` ring; toast at `--z-toast`; FAQ accordion (`button[aria-expanded]` or styled `details`/`summary`)

## SECTIONS
- header: sticky `--color-surface`, bottom `--hairline`; Material Symbol mark + wordmark, anchors (Features, How It Works, Pricing, FAQ), `light_mode`/`dark_mode` toggle, `.btn--primary` "Start free"; mobile `menu` opens `--z-dropdown` flex-column dropdown
- hero: 2-col flex; left: mono uppercase badge ("Real-time event analytics"), technical `h1`, subcopy, `.btn--primary` "Start free trial" + `.btn` "Watch demo" (opens skeleton-buffered demo modal), muted trust line; right: mock dashboard `.card` with mini topbar, 3 KPI tiles (uppercase spaced labels, tabular numerals, green/red deltas + `arrow_upward`/`arrow_downward`), CSS-only 12-bar chart (`div` bars); renders `.skeleton` shimmer ~600ms then reveals
- features: 3 flex-wrap `.card`s (real-time dashboards, flexible funnels/segmentation, warehouse-native SQL); `--color-surface-strong` Material Symbol tile, uppercase KPI label, `h3`, concrete copy
- how_it_works: horizontal 3-step row desktop (stacked mobile) with `--hairline` connectors, mono `01`/`02`/`03` indicators, Material Symbol, title, copy
- testimonials: 3 quote `.card`s; quote, `--hairline` divider, CSS initials circle avatar, believable data-engineering persona name, muted role/company
- pricing: 3 tiers: Starter (free), Pro (featured: `--color-surface-strong` or primary border, "Recommended" badge, `.btn--primary`), Enterprise; tabular-numeral prices, `check` lists, Monthly/Annual segmented toggle (`aria-pressed` + `aria-live` price announcement + annual-savings badge)
- faq: 5-6 realistic technical Q&As in accessible accordion; first item open by default
- cta: full-width `--color-surface-strong` (or `color-mix` primary tint) band, headline, subcopy, email `.input-group` + `.btn--primary` (loading spinner -> success + confirmation toast)
- footer: top `--hairline`; brand + tagline, 4 link columns (Product, Company, Resources, Legal) with real resolvable anchors, bottom muted JS copyright + legal links

## DO / DONT
- do: apply 1px `--hairline` across every surface, uppercase spaced KPI labels, tabular numerals (`--tabular`), CSS-only charts, `color-mix()` against `var(--color-surface)` or `transparent`
- dont: use gradients, glassmorphism, decorative noise, decorative red (`#dc2626` strictly errors/negative deltas/destructive), SVG/canvas charts, `#ffffff` outside light-mode cards, or Tailwind
