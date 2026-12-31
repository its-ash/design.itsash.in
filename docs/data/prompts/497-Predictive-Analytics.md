# THEME: Predictive Analytics
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s modern BI / AI forecasting product; forecast lines, confidence intervals, trend projections, scenario modeling, AI insight cards, anomaly detection visuals
- brand: fictional AI forecasting platform; realistic professional English SaaS copy (no placeholder names or lorem ipsum)

## TOKENS
- light: cool analytics near-white `--bg-primary` (e.g. `#f4f7fb`, never `#ffffff`; `#fefefe` where white surface needed); `--primary`, `--secondary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; analytics tokens: `--actual-line` (solid historical), `--forecast-line` (distinct from actual), `--confidence-band` (`fill-opacity:0.10-0.18`), `--confidence-high` (darker/saturated), `--confidence-low` (lighter), `--anomaly` (alert red), `--trend-positive` (green), `--trend-negative` (red/orange), `--probability-gradient` (`linear-gradient` value)
- dark: `.dark` + `@media (prefers-color-scheme:dark)`; deep blue-charcoal `--bg-primary` (e.g. `#0b1220` family) + elevated `--bg-secondary` panel; redefine all core + chart tokens (`--forecast-line`, `--confidence-band` `fill-opacity:0.15-0.25`, `--anomaly`, etc.) so visualization stays legible
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; SVG line-draw (`stroke-dashoffset` -> 0), confidence band `fill-opacity` fade-in, continuous anomaly ring pulse, probability bar width animation (disable/instant under `prefers-reduced-motion`)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-base:'Inter'`, `--font-heading:'Space Grotesk'`, `--font-mono:'JetBrains Mono'` (prices, stats, chart labels)
- scale: fluid sizing; collapse rows <=768px
- icons: Google Material Symbols ligatures (`query_stats`, `menu`, `insights`, `warning`, `tune`, `storage`, `model_training`, `bolt`, `star`, `check`, `progress_activity`, `cloud_off`, `error`, `close`, `expand_more`, `dark_mode`, `light_mode`); inline `<svg>` forbidden as UI icons, permitted EXCLUSIVELY for data-visualization graphics

## COMPONENT OVERRIDES
- btn: `.btn--primary`, `.btn--secondary`, `.btn--danger` (distinct in both modes); focus ring via `--primary`; `.is-loading` CSS spinner or animated `progress_activity`
- card: `--bg-secondary`; hover `translateY(-2px)` / `--shadow-md`; `.card--skeleton` shimmer demonstrated on hero chart panel initial load; empty state (`cloud_off` + "No forecast data yet - connect a data source")
- other: segmented 3-pill scenario control (Base / Optimistic / Pessimistic, `aria-pressed`, selected uses bold + icon/underline, never color-only) + `role="switch"` "Show confidence interval" toggle; inline `<svg>` forecast chart (`viewBox`, `width:100%`, `role="img"`, focusable `tabindex="0"` points with `aria-label` + CSS `:hover`/`:focus-visible` tooltips at `--z-dropdown`, solid `--actual-line`, dashed `--forecast-line`, `--confidence-band` polygon, pulsing `--anomaly` circles + `warning` icon/text, solid-vs-dashed legend); `.probability-bar` using `--probability-gradient` + visible % label; "Book a Demo" modal (`--z-modal`, opacity+scale transitions, name/work email/company form); `.accordion__item` single-open FAQ; Tailwind for layout utilities + custom token CSS

## SECTIONS
- header: sticky solid/blurred `--bg-primary` + `--border-default` bottom border; `query_stats` + wordmark, anchor links, theme toggle, "Start Free Trial" button; mobile `menu` toggle
- hero: 2-col flex; Left: eyebrow badge ("AI-Driven Forecasting"), H1, subheadline, `.btn--primary` "Start Forecasting Free" + `.btn--secondary` "Book a Demo" (opens modal), stat-chip trust row ("94% forecast accuracy", "12M+ predictions daily"); Right: SVG forecast visualization centerpiece + overlaid AI insight card (e.g. "Q3 Revenue projected +18.4% - confidence 87%" + probability gradient bar) + scenario control & confidence toggle
- features: 3 cards with "Learn more" link (demonstrates `:focus-within`): AI-Driven Insights (`insights`), Anomaly Detection (`warning` + pulsing anomaly dot motif), Scenario Modeling (`tune`)
- how_it_works: 3 numbered steps connected by trend-line motif: Connect Your Data (`storage`), Train & Forecast (`model_training`), Act on AI Insights (`bolt`)
- testimonials: 3 cards with quote, 5 `star` icons + sr-only "Rated 5 out of 5", CSS initials circle avatar, realistic name/role/company (VP of Data, Head of Ops, CFO)
- pricing: 3 tiers Starter / Growth / Enterprise; middle tier "Most Popular" badge + distinct border + primary CTA; others secondary (Enterprise = "Contact Sales"); `check` icon feature lists
- faq: 5-6 accordion Q&As (model accuracy, data security, integrations, confidence intervals, pricing)
- cta: full-width gradient/band panel, headline, email `.input-group` with loading -> success feedback
- footer: brand + 1-line desc, 3-4 link groups (Product, Company, Resources, Legal), dynamic year copyright, top border

## DO / DONT
- do: reinforce `--actual-line` vs `--forecast-line` with dash pattern + legend and anomalies with `warning` icon + text; use `fill-opacity` 0.10-0.18 (light) and 0.15-0.25 (dark) on confidence bands so grid lines stay legible
- dont: never use `#ffffff` (`#fefefe` max); never use inline `<svg>` for UI icons (data-viz charts only); never rely on color alone for scenario selection or anomaly alerts
