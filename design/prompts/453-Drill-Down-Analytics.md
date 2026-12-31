# THEME: Drill-Down Analytics
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s modern BI/analytics dashboard expressed as a marketing site; hierarchical data exploration, interactive drill-down paths, summary-to-detail flow, context preservation
- brand: Invent one coherent fictional BI/analytics product name; all copy in real English (zero lorem ipsum)

## TOKENS
- light: cool analytical neutral bg (e.g., `#f4f6fa`; near-white `#fefefe` max, never `#ffffff`); core vars `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; hierarchy vars `--drill-level-1`, `--drill-level-2`, `--drill-level-3` (perceptually ordered ramp lightest to deepest), `--breadcrumb-active`, `--path-indicator`, `--level-highlight`
- dark: mandatory via `@media (prefers-color-scheme: dark)` and `.dark`; redefine all core and `--drill-level-1/2/3` tokens for AA contrast (4.5:1 text, 3:1 borders and level bars); persist in `localStorage` with `prefers-color-scheme` fallback
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`; stacking `--z-dropdown` (sticky breadcrumb bar, below modal/toast), `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; drill-down expand, crumb click press (`--transition-fast`), detail reveal (`--transition-normal`), `.is-reloading` shimmer/pulse on metric values and chart bars (removed after cycle; disabled under `prefers-reduced-motion`)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` (`--font-base`), `IBM Plex Mono` or `Roboto Mono` (`--font-mono`) for KPI values, prices, and metric numbers
- scale: fluid responsive sizing via `clamp()`; monospace alignment for numeric metrics
- icons: Google Material Symbols exclusively (`chevron_right` breadcrumb separators `aria-hidden="true"`, `expand_more` accordion, `arrow_back` back button, `insights`, `layers`, `check`, `close`, `light_mode`, `dark_mode`)

## COMPONENT OVERRIDES
- btn: `.btn--primary`, `.btn--secondary`, `.btn--ghost`, `.btn--danger` (distinct both themes); prominent `.btn--back` (`arrow_back` + "Back" label) scrolling to previous section or page top
- card: feature cards contain `<details>` "Drill deeper" control revealing hierarchical detail list with level-colored markers; hero KPI tiles click-to-scroll to detail panel (`scroll-margin-top` = sticky bar height)
- other: Sticky Breadcrumb Bar (`position: sticky; top: 0; z-index: var(--z-dropdown)`, `--bg-primary`, `--border-default` bottom) with logo, `<nav aria-label="Breadcrumb">` `<ol>`, `.btn--back`, theme toggle (`aria-pressed`, `aria-label="Toggle dark mode"`); current crumb is non-link `aria-current="page"` styled `--breadcrumb-active`; level indicators (`--drill-level-1/2/3` bars/dots) always paired with text labels ("Level 1 · Summary"); `<details>/<summary>` animated via CSS (`grid-template-rows: 0fr -> 1fr` wrapper, `expand_more` rotates 180deg via `[open]`, min-height 44px)

## SECTIONS
- header: Sticky breadcrumb bar collapsing on mobile to logo + current crumb + back button (zero horizontal overflow); `IntersectionObserver` syncs `aria-current` on scroll
- hero: 2-col (stacks mobile); left copy + primary/secondary CTAs; right pure HTML/CSS interactive dashboard mock: mini breadcrumb ("Overview / Revenue / Q4"), 3 clickable KPI tiles, CSS bar chart via nested grid of `div`s, clickable level chips (`Level 1 · Summary`, `Level 2 · Category`, `Level 3 · Detail`) swapping dataset, triggering `.is-reloading`, and announcing via `aria-live` ("Now viewing: Category level")
- features: Exactly 3 cards; Material Symbol icon, title, summary, `<details>` "Drill deeper" with level-colored hierarchy list
- how_it_works: Exactly 3 steps visualizing drill path (Summary -> Category -> Detail) with numbered level indicators connected by `--path-indicator` line and level-specific colors; references back button and breadcrumb context cues
- testimonials: 3 cards with quote, pure CSS circle initials avatar (no external images), name, role, company
- pricing: Exactly 3 tiers in pricing grid; middle tier highlighted as selected level (border `--level-highlight`, "Most popular" badge, elevated shadow); `check` icons; per-tier CTA
- faq: 5-6 native `<details>/<summary>` items with animated expand
- cta: Centered panel, headline, email `.input-group` + submit button (loading -> success/error, `aria-live="polite"`, `--text-success`/check and `--text-error`/error icon)
- footer: Secondary link columns (Product, Resources, Company), social icons, copyright, small "You are here: Home" breadcrumb-style context cue

## DO / DONT
- do: Custom CSS-variable-driven CSS (no framework, no build step); strict BEM (`block__element--modifier`); Flexbox (`align-items: center`) for layout except Grid on data-display containers (hero chart, KPI tiles, pricing grid)
- dont: No pure `#ffffff`; no inline SVGs, local icon files, emoji icons, external images, or chart libraries; no Grid outside data-display containers; no color-only level or feedback cues
