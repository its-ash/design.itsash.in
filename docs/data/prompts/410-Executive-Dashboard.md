# THEME: Executive Dashboard
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s modern BI / Analytics aesthetic; clean, high-trust, data-forward; professional blue/grey/white base with blue KPI highlights and traffic-light trend semantics (green positive, red alert/negative, grey neutral).
- brand: Executive Dashboard BI/Analytics product; realistic English executive-BI copy (KPIs: Revenue, Churn, NPS, Pipeline); no lorem ipsum.

## TOKENS
- light: Soft blue-grey `--bg-primary` (e.g., `#f4f6fa`, never `#ffffff`; `#fefefe` max if near-white needed); `--bg-secondary`; `--primary` blue accent; `--secondary`; `--text-primary` dark text; `--text-secondary`; `--text-success` green; `--text-error` red; `--border-default`, `--border-success`, `--border-error`.
- dark: `@media (prefers-color-scheme: dark)` + `.dark` class; deep blue-grey backgrounds with light text (no pure black); semantic contrast-paired tokens matching light set.
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`; `--shadow-sm`, `--shadow-md`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; KPI count-up on load; directional slide/fade trend arrows; concern-card red `border-left` subtle pulse; shimmer skeleton; `prefers-reduced-motion` respected on all animations.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts **Inter** (`--font-base`) with numeric-friendly display weight for 24-48px KPI values.
- scale: KPI metric numbers 24-48px.
- icons: Google Material Symbols; exception: inline SVG permitted *solely* for KPI sparklines (all other icons must be Material Symbols; no local icon files).

## COMPONENT OVERRIDES
- btn: `.btn` + `.btn-danger` visually distinct in both themes; loading state CSS spinner or animated Material icon.
- card: `.card` + `.kpi-card` (`--bg-secondary`, `--shadow-sm`, traffic-light `border-left` green/yellow/red, 24-48px metric, label, trend delta, inline sparkline SVG; hover `translateY(-2px)` + shadow shift; concern cards use red `border-left` + subtle pulse; shimmer skeleton; empty state with Material icon).
- other: Tailwind CSS (or `@layer`/`@apply` custom CSS) mapped to CSS variables using one naming convention (BEM or fixed utility set); `localStorage` persisted theme toggle (`aria-pressed`/`aria-label`); vanilla JS (`theme toggle`, `count-up`, `accordion`, `button loading demo`, `scroll-reveal`).

## SECTIONS
- header: theme toggle control in top navigation; sections flow from Hero through Footer.
- hero: headline, subheadline, primary CTA, preview strip of 4 KPI mini-cards (24-48px count-up values, directional animated trend arrows, inline SVG sparklines).
- features: 3 `.card`s with subtle borders, hover elevation, focus-within highlight.
- how_it_works: 3 steps in responsive flex row with numbered badges and Material icons.
- testimonials: cards with avatar placeholders, quote, attribution.
- pricing: 3 `.card` tiers; middle tier visually elevated (`--shadow-md`, accent border); price, Material checkmarks, CTA.
- faq: semantic `<details>`/`<summary>` or ARIA-compliant disclosure with CSS open/close transitions.
- cta: full-width CTA band with primary button.
- footer: brand, secondary link columns, Material Symbol social icons, copyright.

## DO / DONT
- do: pair traffic-light colors with icons/text labels (e.g., "Up 12%", "At risk") so state never relies on color alone; restrict inline SVGs to KPI sparklines only.
- dont: use `#ffffff` or pure black; use inline SVGs for UI icons; mix BEM and utility naming conventions.
