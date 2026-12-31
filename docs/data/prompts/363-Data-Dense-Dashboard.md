# THEME: Data-Dense Dashboard
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: BI/Analytics, 2020s Modern, full Light + Dark; multiple chart widgets, KPI cards, data tables, minimal padding (8-12px), space-efficient 12-col grid, dense readable type (12-14px), max info density; landing page feels like the product itself.
- brand: Fictional BI/analytics platform for Data & Engineering teams; concise plausible product name; technically credible English copy specific to data pipelines, query performance, and dashboards.

## TOKENS
- light: `--primary: #2563EB`; `--primary-hover: #1D4ED8`; `--secondary: #6B7280`; `--bg-primary: #F5F5F5`; `--bg-secondary: #FEFEFE`; `--bg-subtle: #EBEDF1` (hover rows, chips); `--text-primary: #333333`; `--text-secondary: #6B7280`; `--text-success: #15803D`; `--text-error: #DC2626`; `--border-default: #E2E4E8`; `--border-error: #DC2626`; `--border-success: #15803D`; chart tokens: `--chart-blue: #2563EB`, `--chart-green: #22C55E`, `--chart-amber: #F59E0B`, `--chart-red: #EF4444`, `--chart-grey: #9CA3AF` (`#22C55E`/`#EF4444` chart fills only, never small text); never `#ffffff`.
- dark: `.dark` on `<html>` + `@media (prefers-color-scheme: dark)` fallback; `--primary: #60A5FA`; `--primary-hover: #3B82F6`; `--secondary: #9CA3AF`; `--bg-primary: #0F1117`; `--bg-secondary: #181C24`; `--bg-subtle: #21262F`; `--text-primary: #E6E8EB`; `--text-secondary: #9CA3AF`; `--text-success: #4ADE80`; `--text-error: #F87171`; `--border-default: #2A2F3A`; `--border-error: #F87171`; `--border-success: #4ADE80`; lighten amber/red chart variants for dark-mode contrast; apply stored theme before first paint (no FOUC).
- shape: `--radius-sm: 4px`; `--radius-md: 6px`; `--radius-lg: 8px`; subtle `--shadow-sm`, `--shadow-md`; `--spacing-gap: 8px`; 12px canvas padding; 12-col CSS Grid (`repeat(12, 1fr)`, gap 8px; KPI span 3, charts span 4-8, table span 12; reflows 12 -> 6 -> 1 across ~640/768/1024/1280px); `--z-sticky: 40`; `--z-dropdown: 100`; `--z-modal: 1000`; `--z-toast: 1100`.
- motion: `--transition-fast: 120ms`; `--transition-normal: 200ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `prefers-reduced-motion` disables transforms, shimmer, and spinners while keeping opacity fades.

## TYPOGRAPHY & ICONS
- fonts: Inter (400/500/600/700) on `--font-base`; JetBrains Mono (500/700) on `--font-mono` for KPI values, prices, table figures, IDs (`font-variant-numeric: tabular-nums`).
- scale: base 14px; secondary/data 12-13px; KPI values 20-24px; H1 32-40px; compact line-height 1.3-1.45.
- icons: Google Material Symbols (Outlined); glyphs: `light_mode`, `dark_mode`, `check`, `close`, `trending_up`, `trending_down`; no raw inline SVGs (charts use CSS or CDN `<canvas>`).

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--primary`), `.btn--secondary` (bordered), `.btn--danger` (distinct red both themes); success state flips CTA to `check` icon + "Request sent" (~2s, `aria-live`).
- card: `.card` / `.widget` / `.kpi-card` compact flexbox (`--bg-secondary`, 1px `--border-default`, `--radius-md`, `--shadow-sm`, 12px padding); `.is-skeleton` shimmer during ~600ms initial/refresh load; empty state with Material icon + 1-line guidance.
- other: Tailwind CDN for structural primitives only + native `@layer` (tokens -> base -> layout -> components) + BEM (`.hero__title`, `.kpi-card__value`, `.pricing-card--featured`, `.widget--chart`); CSS-only charts (grid/flex bars with `--chart-*`, `conic-gradient` donut + legend, or CDN `<canvas>` library); hover+focus tooltips (`--bg-secondary`, border, `--shadow-md`, `--z-dropdown`, `aria-describedby`); Chart Zoom Modal on chart click (enlarged chart, title, caption, data summary, loading spinner while rendering, `role="dialog"`, focus trap, `Esc`/backdrop close, focus return); semantic `<table>` "Recent jobs" (mono job ID, source, status chip icon+label Success/Running/Failed, duration, rows; sticky `<thead>` in `overflow: auto` max-height ~320px; sortable button headers updating `aria-sort`; row hover highlight; `tabular-nums`); slim filter sidebar (status chips + source `<select>`, animated row fade/height filter, live count in `aria-live`, empty state); widget toolbar (title, time-range `<select>`, refresh button triggering spinner + skeleton->data cycle); native `<details>/<summary>` FAQ with rotating chevron.

## SECTIONS
- header: sticky `<=56px` at `--z-sticky`; logo, anchor nav (Features, How It Works, Pricing, FAQ) with `scroll-margin-top`, theme toggle, primary CTA.
- hero: compact two-zone; left: headline (every metric on one screen), subhead, `.btn--primary` "Start free trial" + `.btn--secondary` "Book a demo", trust strip (mono stats or text logos); right/below: live dashboard preview (4 KPI cards with mono value, `trending_up`/`trending_down` delta chip, mini CSS sparkline + bar/donut charts + "Recent jobs" table + filter sidebar + toolbar) loading with ~600ms `.is-skeleton` shimmer then populating (`aria-live`).
- features: 3 cards in 12-col grid (span 4 -> 12 mobile); Material Symbol, title, 2-3 lines copy, "Learn more" link (real-time pipelines, query engine performance, governed self-service).
- how_it_works: 3 numbered step cards (01 Connect sources -> 02 Model metrics -> 03 Share dashboards), icons, desktop connecting rule, span 4 -> 12 mobile.
- testimonials: 3 quote cards with CSS initials-avatar circles, name, role (data-engineer personas), mono metric highlight (e.g. "-38% query latency").
- pricing: 3 tiers: Free / Pro (featured: `--primary` border, "Most popular" badge, slight elevation, CTA demos loading->success) / Enterprise; mono price, 4-6 feature rows with `check` icons, CTA.
- faq: 5-6 compact `<details>/<summary>` rows, rotating chevron, smooth open/close.
- cta: full-width band; headline + email capture with validation + loading -> success/error states (`aria-live`).
- footer: 4-col secondary links (Product, Resources, Company, Legal), social Material Symbols, copyright; stacks on mobile.

## DO / DONT
- do: keep Flexbox internal alignment inside CSS Grid macro dashboard; pair icons/labels with colors on all statuses/deltas; support chart zoom modal, table sort/filter, and refresh skeleton cycle.
- dont: use `#ffffff`; use `#22C55E`/`#EF4444` on small text; write raw inline SVGs for icons or charts; mix Tailwind color utilities with CSS variables; use inline styles or inline scripts.
