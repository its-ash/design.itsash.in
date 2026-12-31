# THEME: Analytics Metric Flow
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Minimal Analytics Flow; continuous off-white vertical scroll, generous whitespace, oversized KPI numerals, 1px-bordered functional cards, integrations grid, alternating-row transactions table, green as single action color
- brand: "MetricFlow" analytics SaaS; English marketing copy with verbatim headlines/metrics; no lorem ipsum

## TOKENS
- light: `--primary:#16A34A` (icons/links/rings/badges/hover accents only); `--primary-strong:#15803D` (solid CTA bg for 5.0:1 AA with `#FEFEFE` text); `--secondary:#14532D`; `--bg-primary:#F7F8F3`; `--bg-secondary:#FEFEFE` (never `#ffffff`); `--bg-table:#FEFEFE`; `--bg-table-alt:#F3F4F6`; `--accent-tint:#DCFCE7` (pairs with `--secondary`); `--text-primary:#111827`; `--text-secondary:#6B7280`; `--text-on-primary:#FEFEFE`; `--text-success:#15803D`; `--text-error:#DC2626`; `--border-default:#E5E7EB`; `--border-success:#16A34A`; `--border-error:#DC2626`
- dark: `@media (prefers-color-scheme:dark)` + `.dark` on `<html>`, `localStorage` key `metricflow-theme`; `--primary:#22C55E`; `--primary-strong:#15803D`; `--secondary:#DCFCE7`; `--bg-primary:#0B100D`; `--bg-secondary:#121A15`; `--bg-table:#121A15`; `--bg-table-alt:#18221B`; `--accent-tint:#14532D`; `--text-primary:#F7F8F3`; `--text-secondary:#9CA3AF`; `--text-on-primary:#FEFEFE`; `--text-success:#4ADE80`; `--text-error:#F87171`; `--border-default:#233029`; `--border-success:#22C55E`; `--border-error:#F87171`; shadows `rgba(0,0,0,0.4)` / `rgba(0,0,0,0.45)`
- shape: `--radius-sm:8px`; `--radius-md:14px`; `--radius-lg:24px`; `--shadow-sm:0 1px 2px rgba(15,23,42,0.05)`; `--shadow-md:0 18px 45px rgba(15,23,42,0.04)`; `--spacing-gap:1.5rem`; `--spacing-section:clamp(2rem,8vw,6rem)`; `--container-max:1120px`; `--z-dropdown:100`; `--z-modal:1000`; `--z-toast:1100`; use `color-mix()` for translucency (no raw hex/rgb/rgba outside token blocks)
- motion: `--transition-fast:150ms`; `--transition-normal:250ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; hero dot-cloud staggered `translateY(+-6px)` float disabled under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Font `Inter` (`400..800`) bound to `--font-base`, system-UI stack (`system-ui,-apple-system,'SF Pro Text','Segoe UI'`) strictly as fallbacks after Inter; Tailwind CSS (CDN or `@layer`/`@apply` discipline) driving token-mapped BEM classes
- scale: global `letter-spacing:-0.02em`; hero `h1` `clamp(2.5rem,6vw,4.5rem)`; fluid `clamp()` KPI numerals in `--primary-strong`
- icons: `Material Symbols Rounded` (no inline SVGs, local files, or emoji icons); glyphs: `monitoring`, `menu`, `dark_mode`/`light_mode`, `event_repeat`, `verified_user`, `payments`, `storefront`, `forum`, `description`, `hub`, `cloud_sync`, `bolt`, `ads_click`, `star`, `check`, `check_circle`, `schedule`, `undo`, `error`, `close`

## COMPONENT OVERRIDES
- btn: `.btn--primary` uses `--primary-strong` (`#15803D`) + `--text-on-primary` (`#FEFEFE`); `.btn--secondary` bordered/ghost; `.btn-danger` distinct in both themes; focus `outline:2px solid var(--primary); outline-offset:2px`
- card: `--bg-secondary`, `1px solid var(--border-default)`, `--radius-md`, `--shadow-sm`; hover lift (`translateY(-2px)` + `--shadow-md`) + `:focus-within` ONLY on interactive cards (pricing tiers, integration cards); `.skeleton` keyframes defined (not rendered on first paint)
- other: semantic `<table>` with `<caption>` "Recent transactions", `<th scope="col">`, `nth-child` `--bg-table`/`--bg-table-alt`, status badges (`check_circle` Paid, `schedule` Pending, `undo` Refunded), `overflow-x:auto` wrapper or `<640px` stacked `data-label` rows; CSS-only hero dot-cloud (`nth-child` dots or layered `radial-gradient`s, 6-28px, `--primary`/`--accent-tint`/`--secondary` greens, `aria-hidden="true"`); BEM throughout (`.nav`, `.nav__link`, `.btn--primary`, `.card__title`, `.pricing-card--featured`, `.faq__panel`)

## SECTIONS
- header: sticky navbar with `color-mix()` translucent backdrop; wordmark "MetricFlow" + `monitoring`; links Features, How it works, Pricing, FAQ; theme toggle (`aria-label` "Switch to dark mode"/"Switch to light mode"); "Get started" primary button; mobile `menu` panel
- hero: ~90vh 2-column flex + bottom KPI strip; Left: eyebrow badge "Analytics, simplified", verbatim `h1` "Every number that matters. All in one place.", subheadline on pulling every stack metric into one clean real-time view (no dashboards to build, no data to wrangle), "Start free trial" + "See how it works" (`#how-it-works`); Right: CSS-only ascending dot-cloud; KPI strip: `1,845` "Teams onboarded", `$125K` "Revenue tracked monthly", `92%` "Reporting accuracy"
- features: 3 cards ("Live dashboards" `monitoring`, "Automated reports" `event_repeat`, "Privacy-first analytics" `verified_user`) + integrations sub-block: verbatim heading "Connects with every tool." + supporting line + 8-card grid using Material Symbols only (Stripe `payments`, Shopify `storefront`, Slack `forum`, Notion `description`, HubSpot `hub`, Salesforce `cloud_sync`, Zapier `bolt`, Google Ads `ads_click`; no brand logos)
- how_it_works: 3 steps (01 "Connect your tools", 02 "Watch metrics flow", 03 "Share insights") + preview card containing "Recent transactions" table (Mar 14 Northwind Labs $2,400.00 Paid; Mar 13 Bright & Co $1,150.50 Pending; Mar 12 Vertex Studio $890.00 Paid; Mar 11 Helio Health $3,720.25 Paid; Mar 10 Kite Digital $460.00 Refunded)
- testimonials: 3 cards with quote, 5 `star` icons, CSS initials-avatar circle, name, role/company (e.g. Ana Ribeiro, Head of Growth, Loopwise)
- pricing: Starter `$0`, Growth `$29/mo` (highlighted `.pricing-card--featured`, "Most popular" badge, tinted border, primary CTA), Scale `$99/mo`; `check` lists; secondary CTAs on Starter/Scale
- faq: 5-6 Q&As (free plan limits, setup time, integrations, GDPR/CCPA compliance, cancellation), `grid-template-rows:0fr->1fr`, 180deg chevron
- cta: full-bleed `--secondary` deep-green panel; verbatim heading "Your data is waiting."; 5-min setup/no-card subcopy; email form + "Start free trial" (`aria-live` -> "You're on the list")
- footer: brand block + 1-line description; 4 columns (Product: Features, Integrations, Pricing, Changelog; Company: About, Blog, Careers, Contact; Resources: Docs, Help center, API reference, Status; Legal: Privacy, Terms, Security, Cookies); copyright

## DO / DONT
- do: use `--primary-strong` (`#15803D`) for solid CTA backgrounds so `#FEFEFE` labels pass AA (5.0:1); use `color-mix()` for translucency; keep table scrollable inside card or stacked at `<640px`
- dont: use `#16A34A` as a solid button bg with white text (3.3:1 fails AA); hardcode hex/rgb/rgba outside `:root`/`.dark`; use `#FFFFFF`, brand SVG logos, or emoji icons
