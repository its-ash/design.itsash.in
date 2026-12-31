# THEME: Bento Grid Tech Minimalist
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Modern, grid, geometric, organized, modular, clean; Apple-style bento-box aesthetic with squircle corners, oversized typographic metrics, minimalist iconography, smooth matte finish; Modern Tech era
- brand: Invented coherent SaaS product (e.g. modular workspace or analytics tool); polished realistic English copy

## TOKENS
- light: default; `--primary: #9562E3`; `--secondary: #0071e3` (soft blue); `--bg-primary: #fefefe` (substitutes `#FFFFFF`); `--bg-secondary: #F5F5F7`; `--text-primary: #1D1D1F`; `--text-secondary: #86868b`; `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` on `<html>`/`<body>` (`localStorage` + `prefers-color-scheme` fallback); `--bg-primary: #1d1d1f`; `--bg-secondary: #2c2c2e`; `--text-primary: #f5f5f7`; `--text-secondary: #a1a1a6`; `--primary: #a78bfa`; `--secondary: #2997ff`
- shape: `--radius-sm: 12px`; `--radius-md: 18px`; `--radius-lg: 28px` (squircle); `--shadow-sm`, `--shadow-md` (soft, diffuse matte elevation, never harsh); `--spacing-gap: 20px`; `--z-dropdown`; `--z-modal`; `--z-toast`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `prefers-reduced-motion` disables transforms, shimmer, and accordion animations

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` or `@import` for `Inter` (body) and optional `Space Grotesk` (display metrics) bound to `--font-base`; Apple system stack (`-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif`) allowed ONLY as fallback after Google Font
- scale: oversized fluid `clamp()` typographic metrics on hero stats, step numbers (`01`/`02`/`03`), and pricing figures
- icons: Google Material Symbols exclusively (no inline SVGs or local icon files)

## COMPONENT OVERRIDES
- btn: `.btn` radius `var(--radius-md)` or pill; variants `.btn-primary` (`--primary`), `.btn-secondary` (`--secondary`), `.btn-ghost`, `.btn-danger` (distinct in both themes)
- card: bento tiles as grid children on `--bg-secondary` over `--bg-primary`, subtle `--border-default`, `--radius-lg` (large tiles) / `--radius-md` (small tiles), soft `--shadow-sm`; hover `translateY(-2px)` + shadow shift; `.card--empty` CSS fallback defined even if unused
- other: `.bento-grid` (`display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: var(--spacing-gap);`) permitted ONLY for bento module containers (all other layouts/internals use Flexbox); BEM naming (`.card__title`, `.btn--primary`) alongside `.btn`, `.card`, `.input-group`, `.bento-grid`, `.accordion`; no modals in this build

## SECTIONS
- header: sticky; logo, nav links, visible theme toggle (`aria-pressed`, `aria-label`, sun/moon Material icons), compact CTA button
- hero: oversized headline, subcopy, primary + secondary CTAs, >=1 bento stat tile with large typographic metric
- features: 3 bento cards, each with Google Material icon, title, description
- how_it_works: 3 numbered steps (`01` / `02` / `03` as large typographic metrics), collapsing to vertical flow on mobile
- testimonials: 3 quote cards with CSS initial avatars (no external images), quote, name, role
- pricing: 3 tiers; middle tier emphasized (accent border + "Most Popular" badge); large price metric, `check` icon feature list, CTA per tier
- faq: accessible `<button aria-expanded aria-controls>` accordion with >=6 real Q&A pairs, `grid-template-rows` transition, rotating chevron Material icon
- cta: high-contrast bento band with headline, email `.input-group`, submit button
- footer: 4 secondary link columns (Product, Company, Resources, Legal), copyright line, Material icon links

## DO / DONT
- do: restrict CSS Grid strictly to `.bento-grid` containers and use Flexbox everywhere else; keep shadows soft and diffuse; define `.btn-danger` and empty-state card CSS even if unused
- dont: do NOT add a modal/popup; never use `#ffffff` (`#fefefe`); never place system fonts before Google Fonts in `--font-base`; no inline SVGs or local icon files
