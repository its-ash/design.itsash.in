# THEME: Dynamic Data Constructivism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2026+ Data Intelligence; Data & Engineering; precise, analytical, structured; animated geometric data visualizations, asymmetrical information-flow layouts, filter/drill-down micro-interactions, fluid data transitions, deep blue and teal accents
- brand: single fictional BI/analytics platform (e.g., "Metrica"); English metric-driven copy (real numbers, feature names, credible enterprise testimonials); zero lorem ipsum

## TOKENS
- light: `--primary: #005691` (Deep Blue); `--secondary: #20B2AA` (Teal); `--accent-orange: #FF8C00`; `--accent-purple: #8A2BE2`; `--accent-yellow: #FFD700`; `--bg-primary: #FEFEFE` (pure `#FFFFFF` reserved ONLY for card surfaces and chart canvases); `--bg-secondary: #ECF0F1`; `--text-primary: #2C3E50`; `--text-secondary: #5D6D7E`; `--text-success: #0F8A73`; `--text-error: #C0392B`; `--border-default: #DDE3E5`; `--border-error` (error red family); `--border-success` (teal-green family); `--border-accent: #20B2AA`
- dark: mandatory "midnight analytics" variant (overrides source opt-out); `@media (prefers-color-scheme: dark)` + `.dark` on `<html>`; `--bg-primary: #0F1C26`; `--bg-secondary: #1B2A37`; `--text-primary: #ECF0F1`; `--text-secondary: #A4B0BA`; brightened `--primary: #3FA0DC`; `--secondary: #2DD4CB`; adjusted error/success tokens for dark contrast; deepened `--shadow-sm`/`--shadow-md`
- shape: `--radius-sm: 2px`; `--radius-md: 6px`; `--radius-lg: 12px` (angular constructivist); `--shadow-sm`; `--shadow-md`; `--spacing-gap: 1.5rem` + modular scale; signature `border-right: 3px solid var(--border-accent)` on panels, eyebrows, featured cards; `--z-header: 100`; `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`
- motion: `--transition-fast: 150ms ease-in-out`; `--transition-normal: all 0.3s ease-in-out`; `--ease-standard: ease-in-out`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Inter', sans-serif` (body); `--font-mono: 'Roboto Mono', monospace` (metrics, data labels, eyebrows, prices, step numbers); Google Fonts `<link>`
- scale: sans + mono technical contrast; monospace highlights numeric KPIs, eyebrows, pricing, and step indices
- icons: Google Material Symbols (Outlined or Rounded) via `<link>`; suggested: `query_stats`, `insights`, `monitoring`, `hub`, `bolt`, `filter_alt`, `check`, `expand_more`, `menu`, `close`, `arrow_forward`, `dark_mode`, `light_mode`

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--secondary`, `.btn--ghost`; state classes `.is-loading`, `.is-disabled`, `.is-success`, `.is-error`
- card: `.card`, `.card--featured` (with `border-right: 3px solid var(--border-accent)`), `.card--skeleton`, `.card--empty`; `--bg-secondary` or `#FFFFFF` surface
- other: `.input-group`, `.chip`; reserved mandatory classes in `style.css`: `.data-chart-animated`, `.asymmetrical-layout`, `.filter-interaction`; pure CSS/HTML charts (no SVG): flex bar charts via height classes (`.bar--25`, `.bar--50`, `.bar--75`, `.bar--100`), `conic-gradient` donuts/gauges, gradient/clip-path sparklines, JS count-up numbers; Tailwind CDN or `@layer tokens/base/components/utilities` CSS

## SECTIONS
- header: sticky nav (`--z-header: 100`), theme toggle (`dark_mode`/`light_mode`, `aria-pressed`, `aria-label`, `localStorage`)
- hero: `.asymmetrical-layout` flex-basis split (e.g., 58% / 42%), offset margins, overlapping geometric accents (no fixed px widths); `.data-chart-animated` hero data panel with `transform: rotate(1deg)` (contained, no overflow) and `border-right: 3px solid var(--border-accent)`
- features: 3 cards with `.filter-interaction` drill-down micro-interactions and `border-right: 3px solid var(--border-accent)` accents
- how_it_works: 3 steps; step numbers in `--font-mono`
- testimonials: credible metric-driven enterprise testimonials
- pricing: 3 tiers; prices in `--font-mono`
- faq: accordion with `expand_more`
- cta: Final CTA
- footer: secondary links

## DO / DONT
- do: enforce >= 4.5:1 contrast in both themes; apply `transform: rotate(1deg)` to hero data panel and select accent blocks without overflow; toggle dynamic chart/filter states via CSS classes only; justify any non-`center` flex `align-items` in a CSS comment
- dont: never use `--accent-yellow` (`#FFD700`) or `--accent-orange` (`#FF8C00`) as text on light backgrounds (fills, borders, or dark surfaces with dark text only); no `element.style.*` writes in JS; no inline SVGs or SVG charts; never set `--bg-primary` to `#FFFFFF` (use `#FEFEFE`)
