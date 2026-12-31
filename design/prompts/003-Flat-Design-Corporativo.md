# THEME: Flat Design Corporativo
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: clean, professional, modern, corporate, minimalist, vibrant, structured, efficient; flat design with solid colors, sharp corners, generous whitespace, grid-based section rhythm
- brand: Corporate & SaaS landing page; real professional English copy (no lorem ipsum)

## TOKENS
- light: `--primary: #007BFF`; `--secondary: #343A40`; `--bg-primary: #F8F9FA`; `--bg-secondary: #FFFFFF` (near-white `#fefefe` if needed); `--text-primary: #343A40`; `--text-secondary: #495057`; `--text-success: #28A745`; `--text-error: #DC3545`; `--text-warning: #FFC107`; `--text-info: #17A2B8`; `--border-default: #DEE2E6`; pair light bg with dark text and dark bg with light text
- dark: `.dark` class + `prefers-color-scheme: dark` fallback (overrides "Full Light / No Dark" spec); bg `#212529`/`#343A40`, text `#F8F9FA`
- shape: `--radius-sm: 2px`; `--radius-md: 4px` (max component radius for flat corners); `--radius-lg: 8px`; `--shadow-sm: 0 2px 4px rgba(0,0,0,0.1)`; `--shadow-md: 0 4px 8px rgba(0,0,0,0.12)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 10`; `--z-modal: 100`; `--z-toast: 1000`
- motion: `--transition-fast: 0.15s ease-out`; `--transition-normal: 0.2s ease-out`; `--ease-standard: ease-out`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Lato` via `<link>`; `--font-base: 'Lato', sans-serif`
- scale: clear visual hierarchy; no extra scale/tracking tokens specified
- icons: Google Material Symbols for all icons (features, steps, FAQ chevrons, footer socials, empty state, modal close)

## COMPONENT OVERRIDES
- btn: `border-radius: var(--radius-md)`; `transition: var(--transition-normal)`; `.btn-primary` (`background: var(--primary); color: #FFFFFF`); `.btn-danger` visually distinct in both themes (pricing downgrade links)
- card: `background: var(--bg-secondary)`; `border: none`; `box-shadow: var(--shadow-sm)`; `border-radius: var(--radius-md)`; hover `transform: translateY(-2px)` + elevation shift; `:focus-within` border using `--primary`
- other: custom CSS only (no CSS framework), utilities map to tokens; `.card__title` / `.card--featured` pattern; testimonials empty-state fallback (Material Symbol + guidance text)

## SECTIONS
- header: nav + dark mode toggle (`aria-pressed`, `aria-label="Toggle dark mode"`)
- hero: headline, subheadline, primary CTA (`.btn-primary`) + secondary CTA, trust indicator row
- features: 3 feature cards with Material Symbols icons and SaaS copy
- how_it_works: 3 steps with Material Symbols icons and step descriptions
- testimonials: customer quote cards + empty-state fallback pattern
- pricing: 3 tiers with feature lists; middle tier featured via `--primary` (`.card--featured`); plan details modal; `.btn-danger` downgrade links
- faq: Q&As (`<details>`/`<summary>` or ARIA buttons) with Material Symbols chevrons + FAQ search input
- cta: Final CTA section (action CTA or newsletter signup)
- footer: brand block, secondary navigation links, newsletter signup (footer or CTA), social icons (Material Symbols), copyright

## DO / DONT
- do: use solid flat surfaces, max `--radius-md: 4px` corners, strict light/dark contrast pairing, grid-based section rhythm
- dont: use gradients, glassmorphism, CSS frameworks, raw inline SVGs, local icon files, or lorem ipsum
