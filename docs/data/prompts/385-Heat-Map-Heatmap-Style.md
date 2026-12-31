# THEME: Heat Map & Heatmap Style
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: BI/analytics data visualization aesthetic; confident, technical, metric-driven, luminous divergent & thermal heat matrices
- brand: "HeatLens", a BI/analytics platform for heat map visualization targeting data & engineering teams; realistic English copy, zero lorem ipsum

## TOKENS
- light: `--primary: #0080FF`; `--secondary: #FF0000`; `--bg-primary: #F4F7FA` (cool off-white, never `#ffffff`); `--bg-secondary: #FEFEFE`; `--text-primary: #10202E`; `--text-secondary: #51637A`; `--border-default: #D8E1EA`; `--text-success: #0E8345`; `--text-error: #C81E1E`; `--border-error`, `--border-success`; `--heat-cool: #0080FF`, `--heat-mid: #FEFEFE`, `--heat-hot: #FF0000`; `--heat-gradient: linear-gradient(90deg, #0080FF 0%, #FEFEFE 50%, #FF0000 100%)`; `--heat-gradient-sequential: linear-gradient(90deg, #FEFEFE 0%, #FFD34D 50%, #FF0000 100%)`; `--heat-gradient-mono` (shades of `--primary`)
- dark: `.dark` on `<html>` + `@media (prefers-color-scheme: dark)` (`localStorage` key `heatlens-theme`): `--bg-primary: #0B1421`; `--bg-secondary: #121E30`; `--text-primary: #E7EEF6`; `--text-secondary: #93A4B8`; adjusted borders; `--heat-mid: #2E3E55` (avoids white glare), `--heat-cool: #3D9BFF`, `--heat-hot: #FF4D42`
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`; `--z-dropdown` (cell tooltips, mobile nav panel), `--z-modal`, `--z-toast`
- motion: `--transition-fast` (hover feedback), `--transition-normal` (state changes & cell `background-color` cascade), `--ease-standard`; reduced-motion disables transforms, cascade waves, and shimmer for instant updates

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Space Grotesk` (headings, `--font-display`), `Inter` (body, `--font-base`), `IBM Plex Mono` (numeric data, axis labels, legend ticks, prices, metrics, `--font-mono`); Tailwind CSS (Play CDN allowed) via `@layer components`/`@apply` mapped to tokens; BEM naming
- scale: fluid `clamp()` headings; Flexbox for sections/cards, CSS Grid reserved for heat map matrix, axis labels, and legend tick row
- icons: Google Material Symbols Outlined (`grid_on`, `map`, `palette`, `storage`, `tune`, `insights`, `check_circle`, `close`, `menu`, `dark_mode`, `light_mode`, `progress_activity`, `bolt`, `error`); raw inline SVGs forbidden EXCEPT Feature 2's compact geographic SVG map; `<canvas>` forbidden on this page

## COMPONENT OVERRIDES
- btn: `.btn--primary` (solid `--primary`, white text), `.btn--secondary` (outlined), `.btn--ghost`, `.btn--danger` (distinct in both themes, for reset/clear demo controls); `.is-loading` rotates `progress_activity` (`aria-busy="true"`)
- card: `--bg-secondary`, `--border-default`, `--radius-lg`, `--shadow-sm`; hover `--shadow-md` + `translateY(-2px)`; `.skeleton` shimmer (used in demo modal loading state); `.card--empty`
- other: `.modal` ("Watch demo" from Hero: centered flex dialog, `--z-modal`, opacity+scale transitions, `.skeleton` loading -> CSS-animated mini heat map or illustrated preview, success/error message area, `close` button); cell tooltip (`--z-dropdown`, click/Enter/Space trigger, shows metric + exact value + delta vs baseline in `--font-mono`, positioned ONLY via `.tooltip--flip`/`.tooltip--shift` classes, `Esc`/outside-click dismiss, `aria-live`); toast (bottom-center mobile / bottom-right desktop, `--z-toast`, `role="status"`, ~4s auto-dismiss); custom `<button>` FAQ accordion (`aria-expanded`, `aria-controls`); Pricing Monthly/Annual `role="group"` segmented toggle (`aria-pressed`, "Save 20%")

## SECTIONS
- header: sticky; "HeatLens" + `grid_on`; smooth-scroll links (Features, How it works, Testimonials, Pricing, FAQ) with focus transfer; theme toggle (both icons rendered, CSS-switched); "Start free" `.btn--primary`; mobile `menu` panel (`--z-dropdown`)
- hero: "See your data glow." + subheadline (warehouses, spreadsheets, APIs); "Start free trial" `.btn--primary` + "Watch demo" `.btn--secondary`; interactive 7x12 CSS Grid weekly activity matrix (Mon-Sun x 2-hr blocks, `<button class="heat-cell" data-intensity="0..10">` with descriptive `aria-label`, pre-populated in HTML for no-JS render, colored ONLY via `.heat-cell[data-intensity="0"]`..`[data-intensity="10"]` CSS rules); `--heat-gradient` legend bar with mono ticks (`-100% · Below baseline`, `0 · Baseline`, `+100% · Above baseline`); "Colorblind-friendly mode" toggle (`aria-pressed` -> `.heat-grid--accessible` showing signed mono values with contrast-safe text); "Simulate live data" (`bolt`, ~800ms loading -> column-staggered wave cascade, `aria-live` "Heat map updated"); optional "Reset demo" `.btn--danger`; trust line + 4-5 text-only company wordmarks
- features: 3 cards: (1) Matrix & correlation heat maps (`grid_on`: cluster/sort/annotate, reference correlation matrices & cell representation); (2) Geographic heat maps (`map`: compact inline-SVG map shaded via `data-intensity` + `--heat-gradient-sequential`, click->tooltip, `role="img"` + `aria-label` + visually hidden `<table>` of region values); (3) Accessible divergent scales (`palette`: colorblind-safe, value labels, divergent/sequential/monochromatic)
- how_it_works: 3 steps with heat-gradient numbered chips & desktop connector line: (1) Connect your data (`storage`), (2) Choose your scale (`tune`), (3) Watch patterns emerge (`insights`)
- testimonials: 3 static cards (no auto-carousel): quote, initials avatar circle, name, role, company, 1 highlighted mono metric (e.g. `-38% time-to-insight`, `3x faster incident triage`)
- pricing: Monthly/Annual toggle + 3 tiers (`check_circle` lists): Explorer ($0: 1 dashboard, 10K cells/map, community support), Analyst ($29/user/mo, $23 annual: featured, "Most popular" badge, heat-gradient accent border, unlimited dashboards, 5M cells, geo maps, exports, priority support, `.btn--primary`), Scale (Custom: SSO/SAML, on-prem, 99.9% SLA, audit logs, "Talk to sales" `.btn--secondary`)
- faq: 5-6 items covering data sources, colorblind accessibility, cell/performance limits, exports (PNG/SVG/CSV), data security, plan limits
- cta: full-width low-opacity heat-gradient wash (verify contrast in both modes), headline, subcopy, email `.input-group` + "Get started" button + toast
- footer: `--bg-secondary` with top border; 4 link columns (`href="#"`): Product (Features, Pricing, Changelog, Roadmap), Resources (Documentation, API reference, Guides, Status), Company (About, Careers, Blog, Contact), Legal (Privacy, Terms, Security, DPA); Material social icons, wordmark, dynamic-year copyright

## DO / DONT
- do: drive all cell/region colors solely via CSS `[data-intensity="0..10"]` attribute selectors; expose heat values as text in tooltips, accessible mode, and hidden geo `<table>`
- dont: set `element.style.*` in JS, use `<canvas>`, use inline SVGs anywhere except Feature 2's geographic map, or keep `#FEFEFE` as `--heat-mid` in dark mode (must shift to `#2E3E55`)
