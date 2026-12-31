# THEME: Sales Intelligence Dashboard
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Modern BI/Analytics SaaS aesthetic; clean data-dense marketing page showcasing live CSS/HTML animated previews of sales widgets (pipeline funnel, kanban, quota gauges, leaderboard, territory map, win/loss, forecast, timeline)
- brand: one consistent fictional Sales Intelligence Dashboard SaaS (e.g., "PipelineIQ"); realistic sales-intelligence English copy and sample data (rep names, deal names, amounts, percentages); no lorem ipsum, no external images/libraries/API keys

## TOKENS
- light: `--bg-primary: #f6f8fb` (cool BI off-white, never `#ffffff`); `--bg-secondary: #fefefe`; `--primary: #2563eb` (analytics blue); `--secondary`; `--text-on-primary` (white in light, dark navy in dark); `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`, `--overlay`; sales status `--status-won: #16a34a`, `--status-lost: #dc2626`, `--status-progress: #2563eb`, `--status-blocked: #ea580c`, `--quota-met: #ca8a04`, `--quota-missed: #64748b`; analytics tokens `--stage-1`..`--stage-5`, `--perf-high`/`med`/`low`, `--forecast-high`/`med`/`low`
- dark: `.dark` on `<html>` + `@media (prefers-color-scheme: dark)` fallback; `--primary: #60a5fa` (`--text-on-primary` flips to dark navy); lighter contrast-safe sales status tints `--status-won: #4ade80`, `--status-lost: #f87171`, `--status-progress: #60a5fa`, `--status-blocked: #fb923c`, `--quota-met: #facc15`, `--quota-missed: #94a3b8`
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`; breakpoints `>=768px`, `>=1024px` (no horizontal scroll >=320px; kanban stacks vertically <768px)
- motion: `--transition-fast: 150ms`, `--transition-normal: 300ms`, `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `IntersectionObserver` `.reveal -> .is-visible` + count-ups (~1.2s eased from `data-target`, final value in HTML); `prefers-reduced-motion` disables/snaps all loops, count-ups, needles, deal cycles, and reveals

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `preconnect` + `<link>` for `--font-base: 'Inter'` (400/500/600/700/800) + optional `--font-display` (e.g., Sora or Space Grotesk); `font-variant-numeric: tabular-nums` on all metrics, amounts, and prices
- icons: Google Material Symbols Outlined (`sync`, `monitoring`, `insights`, `check`, `expand_more`, `light_mode`, `dark_mode`, etc.); inline `<svg>` forbidden for icons, permitted ONLY for `.gauge` quota arcs and needles

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--secondary`, `.btn--ghost` (`--radius-md`, weight 600); no destructive/danger actions on this page (do not invent any)
- card: `.card` (`--bg-secondary`, 1px `--border-default`, `--radius-lg`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md`); `.skeleton` shimmer briefly applied via JS on hero preview tiles; `.empty-state` used in kanban "Blocked" column ("No blocked deals - keep it up"); `.deal-card` 3-4px left status border, status chip (color dot + text + icon), deal name, `tabular-nums` amount, CSS initials avatar, stage tag, status-change pulse keyframe
- other: hand-written CSS in `style.css` organized with `@layer` (no Tailwind/frameworks); strict BEM only (`.btn--primary`, `.card--featured`, `.faq__question`, `.kanban__column`, `.input-group__error`, `.container`, `.section`); `.modal` via `<dialog>`/`showModal()` (or `role="dialog"` + focus trap) for "Book a demo" (name, work email, company); `.reveal` never hides content without JS; `script.js` deferred applies `.dark` at top

## SECTIONS
- header: sticky (shadow on scroll), Material logo mark + brand name, anchor links (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, "Start free trial" CTA, mobile hamburger (`--z-dropdown`, body scroll lock)
- hero: 2-col flex (stacks mobile); Left: eyebrow chip ("Sales Intelligence Platform"), display H1, subcopy, primary CTA (anchors to Final CTA) + secondary "Book a demo" (opens `.modal`), micro-trust ("Free 14-day trial · No credit card required"); Right: browser-chrome dashboard preview with 2-3 count-up `.metric` tiles (Total Pipeline $4.2M, Win Rate 34%, Quota Attainment 112%), animated `.gauge`, 3-row mini `.leaderboard` with rank changes, win/loss ratio bar, 1 status-cycling `.deal-card` (brief `.skeleton` shimmer on load)
- features: 3 `.card`s (row -> col), each pairing tinted Material icon tile + live CSS mini-widget + copy: (1) "Visual pipeline & Kanban" (mini `.kanban`), (2) "Quota tracking & forecast accuracy" (mini `.gauge` + forecast meter), (3) "Leaderboards & territory performance" (mini `.leaderboard` + `.territory-map` heat blocks)
- how_it_works: 3 steps reusing vertical `.timeline` (connector line draws on scroll, dot markers, numbered badges, Material icons): 1) Connect your CRM (`sync`), 2) Track deals & quotas in real time (`monitoring`), 3) Forecast & coach with win/loss insights (`insights`)
- testimonials: 3 `.card`s; quote icon, 5-star rating (`aria-label="Rated 5 out of 5"`), quote, CSS initials avatar, name/role/company, metric chip (e.g., "Win rate +38%")
- pricing: Monthly/Annual segmented toggle (`aria-pressed`, "Save 20%" badge, `--transition-fast` fade/slide) + 3 tiers: Starter, Growth (`.card--featured`, "Most popular" badge, elevated shadow, `.btn--primary`), Enterprise (`.btn--secondary`, "Contact sales"); 4-6 differentiated features with `check` icons; trial CTAs anchor to Final CTA
- faq: 5-6 `.faq__item` accordions (CRM integrations, SOC 2/security, forecast methodology, mobile access, migration/onboarding, trial terms); multiple open allowed; `grid-template-rows: 0fr/1fr`, 180deg chevron
- cta: full-width primary-tinted contrast-paired band; `<h2>`, subcopy, email `.input-group` (loading -> success/error via `aria-live`), reassurance copy
- footer: `--bg-secondary`, top border, brand + tagline, 3-4 columns (Product, Company, Resources, Legal), social Material icons (`aria-label`), dynamic copyright year, legal line
- extra: showcase widgets (pure CSS/HTML): `.funnel` (5 stacked bars `--stage-1`..`--stage-5`, scroll-width animation); `.kanban` (3-4 cols stacking <768px, 1 deal cycling `--status-progress` -> `--status-won` every 6-8s paused offscreen/reduced-motion, "Blocked" `.empty-state`); `.gauge` (inline SVG arc `stroke-dashoffset` + CSS needle, `--quota-met` >=100% e.g. 112%, forecast 94%); `.leaderboard` (periodic 2-row `translateY` swap + arrow icon + text e.g. "▲2"); `.territory-map` (pure CSS varied-radius/heat-grid regions, NO Mapbox/Google Maps); win/loss split bar & linear forecast accuracy meter (with %/zone text labels); `.timeline`; `.metric` count-up tiles

## DO / DONT
- do: build all widgets/maps/avatars/logos in pure CSS/HTML (inline SVG only for `.gauge` arcs/needles); pair every status color with icon + text label; apply `tabular-nums` to all KPI/money/percent numbers; pause offscreen loops via `IntersectionObserver`
- dont: integrate Mapbox/Google Maps or any external library/API/image; invent a destructive/danger button; use `#ffffff`; let `.kanban` overflow horizontally `<768px`
