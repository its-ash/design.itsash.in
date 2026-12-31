# THEME: Financial Dashboard
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Modern BI/Analytics; precise, trustworthy, metric-forward, data-dense yet breathable; revenue metrics, P&L visualization, budget tracking, financial ratios, portfolio performance, cash flow, audit trail, period comparisons
- brand: "LedgerPulse" (fictional financial analytics & BI platform); realistic English fintech copy with real numbers, labels, and feature names; zero lorem ipsum

## TOKENS
- light: `:root`; `--primary: #003366` (trust dark blue); `--primary-contrast` (light text on `--primary`); `--secondary`; `--bg-primary: #F4F6FA` (cool grey-blue, never pure white); `--bg-secondary: #FEFEFE` (cards/preview, never `#ffffff`); `--text-primary`; `--text-secondary`; `--profit: #22C55E` (chart bars/fills); `--loss: #EF4444` (chart bars/fills); `--variance-warning: #F59E0B`; `--text-success` / `--border-success: #15803D` (darkened for AA text); `--text-error` / `--border-error: #DC2626`; `--border-default`
- dark: `.dark` and `@media (prefers-color-scheme: dark)`; `--bg-primary: #0B1220` (deep navy-charcoal); `--bg-secondary: #111C2E`; `--primary: #3B82F6` (lighter trust blue); `--primary-contrast` flips; `--text-success` / `--border-success: #4ADE80`; `--text-error` / `--border-error: #F87171`; profit/loss/variance tokens remain for charts
- shape: `--radius-sm: 4px`, `--radius-md: 8px`, `--radius-lg: 16px`; `--shadow-sm`, `--shadow-md` (subtle, crisp); `--spacing-gap`; `--z-dropdown: 1000`, `--z-modal: 2000`, `--z-toast: 3000` (sticky header below `--z-dropdown`)
- motion: `--transition-fast: 150ms`, `--transition-normal: 300ms`, `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `IntersectionObserver` + `requestAnimationFrame` count-up (`Intl.NumberFormat` `en-US` USD/percent); scroll-triggered waterfall bar height animation; `prefers-reduced-motion` renders final values instantly and skips transforms/shimmer

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`; `--font-base: 'Inter'`; `--font-display: 'Space Grotesk'` (wordmark, headlines, KPI values, feature titles); `font-variant-numeric: tabular-nums` on all metric values, prices, and table cells
- scale: Tailwind layout/spacing/typography utilities mapped back to CSS vars
- icons: Google Material Symbols (Outlined); `trending_up`, `trending_down`, `trending_flat`, `monitoring`, `account_balance_wallet`, `verified`, `sync`, `dashboard`, `fact_check`, `star` (filled via `font-variation-settings`), `check`, `expand_more`, `close`, `menu`, `light_mode`/`dark_mode`, `progress`, `error`

## COMPONENT OVERRIDES
- btn: `.btn--primary`, `.btn--outline`, `.btn--ghost`, `.btn-danger`; `.is-loading` CSS spinner or rotating `progress` icon; `.is-success`/`.is-error`
- card: `1px solid --border-default`, `--radius-lg`, `--shadow-sm`, `--bg-secondary`; `.card--skeleton` shimmer used in demo modal loading state
- other: `.kpi-tile`; `.badge-trend` pill (icon + text + `--text-success`/`--text-error`/`--text-secondary`); CSS-only div waterfall chart (per-bar `--bar-value` in `style.css`); CSS-only div mini bar sparklines (`aria-hidden="true"`, nth-child/modifier heights); audit trail `<table>` with sticky `<thead>` (`--bg-secondary`), `<tfoot>` totals row, `overflow-x: auto` mobile wrapper

## SECTIONS
- header: Sticky blur (`--bg-primary` reduced opacity + `--border-default` bottom hairline, `< --z-dropdown`); "LedgerPulse" `--font-display` wordmark; smooth-scroll links (Features, How It Works, Pricing, FAQ); `light_mode`/`dark_mode` toggle; `.btn--primary` "Start Free Trial"; mobile `menu` drawer
- hero: Left: headline ("Every dollar, accounted for - in real time"), subheadline, dual CTAs ("Start Free Trial" primary + "View Live Demo" opening demo modal), 3-stat count-up trust strip ("$4.2B tracked annually", "12,000 finance teams", "99.98% audit accuracy"); Right: `--bg-secondary` `--radius-lg` `--shadow-md` mock dashboard preview card with (1) 3 KPI tiles (Net Revenue, Operating Margin, Free Cash Flow) with `Intl.NumberFormat` count-up, `.badge-trend` ("vs Q3"), div sparkline, (2) CSS waterfall chart (Opening Balance -> Revenue (+) -> Expenses (-) -> Taxes (-) -> Net Position) with baseline, tabular labels, legend, (3) 3 Budget vs Actual variance items ("Marketing - under budget 8%", "Payroll - over budget 3%") using `--variance-warning` / `--border-success` + icon + text, (4) 4-row + totals compact audit trail table
- features: 3 `.card`s: "Profit & Loss, Visualized" (`monitoring`), "Budgets That Flag Themselves" (`account_balance_wallet`), "Audit-Ready by Default" (`verified`); tinted icon badge, `--font-display` title, 2-3 sentence copy, focusable "Learn more" link
- how_it_works: `01 / 02 / 03` (`--font-display`) connected by horizontal rule (vertical <768px): 01 Connect your ledger (`sync`), 02 Build live dashboards (`dashboard`), 03 Monitor & audit (`fact_check`)
- testimonials: 3 `.card` quotes with concrete metric ("We closed month-end 5 days faster"), 5 filled `star`s, CSS-styled colored initials avatar circle, name, role + company (e.g., "CFO, Northwind Capital")
- pricing: Monthly/Annual toggle (`aria-pressed`, "Save 20%" badge, `aria-live="polite"`, animated `Intl.NumberFormat` price update); Starter $29, Growth $79 (featured `--primary` border, "Most Popular" pill, slight scale, `.btn--primary`), Enterprise "Custom" ("Contact Sales" `.btn--outline`); 4-5 `check` features each
- faq: 5 Q&As (security, integrations, audit export, limits, cancellation) in `<details>`/`<summary>` or ARIA button+region, rotating `expand_more`, CSS `grid-template-rows` transition
- cta: Full-bleed `--primary` band with `--primary-contrast` light text; headline + 1-line copy + email `.input-group` (loading -> inline `aria-live` success "You're on the list - check your inbox.")
- footer: Brand wordmark + 1-line desc + 3-4 text link columns (Product, Company, Resources, Legal; no brand/social SVGs); bottom bar with `© 2025 LedgerPulse`, theme toggle/note, legal links
- extra: Demo Modal (triggered by Hero "View Live Demo"): opening/open/loading (`.card--skeleton`)/success/error/closing states, `close` icon, focus trap & return

## DO / DONT
- do: Permit only a single minimal inline `<script>` in `<head>` for pre-paint `.dark` bootstrap (all else in `script.js`); format all JS-rendered numbers via `Intl.NumberFormat`; pair every profit/loss/variance color with icon, `+`/`-` sign, or text label
- dont: Use inline `style="..."` (even for chart/sparkline heights); use SVG, canvas, external images, or emoji-as-icons; hardcode hex values in Tailwind utilities; communicate financial status by color alone
