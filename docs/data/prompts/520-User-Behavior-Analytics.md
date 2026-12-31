# THEME: User Behavior Analytics
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Modern BI aesthetic; funnel visualization, Sankey user flow diagrams, conversion tracking, engagement metrics, user journey mapping, cohort analysis
- brand: user behavior analytics product; realistic English BI copy, real metric numbers, funnel labels (e.g., "Visited -> Signed Up -> Activated -> Converted"); no lorem ipsum

## TOKENS
- light: `--bg-primary:#f7f9fc` (cool analytics off-white, never pure white), `--bg-secondary:#fefefe`; `--primary` (conversion blue), `--secondary`, `--text-primary`, `--text-secondary` (flow arrows grey), `--text-success` (high engagement / stage completion green), `--text-error` (drop-off red), `--text-warning` (abandonment), `--border-default`, `--border-error`, `--border-success`; secondary engagement gradients, cohort colors; dark text on light bg pairing
- dark: deep slate/navy BI dashboard background (`@media (prefers-color-scheme: dark)` + `.dark`); funnel stage, engagement, and text tokens adjusted for contrast pairing
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; CSS-only (`prefers-reduced-motion` guarded): sequential Hero funnel fill-down on scroll/entry, Sankey stroke-draw path animation, conversion metric scale+glow pulse on viewport entry, engagement bar width fill from 0 to value on scroll

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` (`--font-base`, body/UI) and `Space Grotesk` or `Poppins` (`--font-heading`, headings)
- scale: bold BI headings paired with crisp metric counters and percentage labels
- icons: Google Material Symbols only; SVG exception solely for CSS-styled `<svg>` with `<defs>` gradient fills in Hero funnel, How It Works Sankey flow, and analytics data-viz graphics

## COMPONENT OVERRIDES
- btn: `.btn-danger` distinct destructive style (e.g., "Cancel plan" in pricing) visible in both themes
- card: `.card` with `--bg-secondary` elevation, subtle border, shadow tokens, hover `translateY(-2px)`
- other: "Watch demo" modal; analytics visuals via CSS/data-viz SVG: gradient-filled funnel with % labels, Sankey user flow diagram, conversion counters, engagement heatmap grid, cohort table cells, retention curve (line/area chart), session timeline strip; if using Tailwind CDN, map utilities to `:root` vars or `.btn`/`.card`/`.input-group`

## SECTIONS
- header: nav with visible light/dark theme toggle
- hero: headline (e.g., "See exactly where users drop off"), subheadline, primary CTA ("Start free trial"), secondary CTA ("Watch demo"), stacked funnel `<svg>` (`<defs>` gradients, sequential fill-down, stage & % labels), pulsing conversion counter
- features: 3 cards (e.g., Funnel Analysis, Session Replay, Cohort Retention) with engagement heatmap grid, cohort table cells, retention curve, session timeline strip, animated engagement bars
- how_it_works: 3 numbered steps with Sankey-style user flow `<svg>` (`<defs>` gradients, grey arrow flows, stroke-draw animation)
- testimonials: 3 testimonials with names, roles, and companies
- pricing: 3 tiers (Free, Growth, Enterprise), highlighted "Most Popular" tier, `.btn-danger` cancel action
- faq: inline-expanding accordion (5-6 questions)
- cta: final CTA section with email capture form
- footer: secondary link columns (product, company, resources, legal)

## DO / DONT
- do: pair funnel stage colors with percentage labels and Material Symbols icons (never color alone); enforce light-bg/dark-text contrast pairing in both modes
- dont: use pure white in light mode; use raw inline SVGs outside the data-viz exception, local icon files, or emoji-as-icons; use lorem ipsum
