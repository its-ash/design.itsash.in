# THEME: Comparative Analysis Dashboard
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: BI/Analytics comparative dashboard aesthetic; showcases side-by-side metric comparison and data delta visual language
- brand: Fictional BI/comparison analytics product (e.g., "Compare any two periods side by side"); realistic English copy; no lorem ipsum

## TOKENS
- light: `--primary` (blue); `--secondary` (orange/purple comparison accent); `--bg-primary` (cool analytics-grey e.g. `#f6f8fb`, never pure white); `--bg-secondary` (`#fefefe` where near-white needed); `--text-primary`, `--text-secondary` (dark text paired on light bg); `--text-success` (green, winning/up); `--text-error` (red, losing/down); `--border-default`, `--border-success`, `--border-error`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` on `html`/`body`; light text on dark surfaces; AA contrast in both modes
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; bar-grow CSS keyframe animation (`width`) on load, delta badges fade/slide in; disable bar-grow & shimmer under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` (body, bound to `--font-base`) + `Roboto Mono` (or similar mono font for metric numbers)
- scale: fluid responsive hierarchy; tabular/mono metric emphasis
- icons: Google Material Symbols exclusively (`trending_up`, `trending_down`, sun/moon); no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-primary`, `.btn-outline`, `.btn-danger`; `44x44px` min; `.btn.is-loading` CSS spinner + dim; active `scale(0.97)`
- card: `--bg-secondary`, `--border-default`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md`; `:focus-within` border highlights `--primary`; `.card.is-loading` shimmer skeleton
- other: clean custom CSS (no Tailwind); consistent BEM (`.hero__title`, `.pricing-card__badge`); comparison table rules with `nth-child(even)` zebra striping, `.diff-up`/`.diff-down` diff highlighting, benchmark line via CSS border/dashed pseudo-element; delta badges always pair color with arrow icon + `+`/`-` sign

## SECTIONS
- header: theme toggle (sun/moon Google Icon) with `aria-pressed` & `aria-label`
- hero: headline, subcopy, CTA + mock comparison widget: 2 side-by-side metric cards ("This Month" vs "Last Month") with delta badges (`+12.4%` green + `trending_up`, `-3.1%` red + `trending_down`) + comparison bar chart growing to value on load
- features: 3 cards, each with a pure-CSS mini comparison visual (A/B badge, benchmark line, or delta badge)
- how_it_works: 3 numbered steps (flex row -> col on mobile)
- testimonials: cards with quote, name, role + small "result delta" badge (e.g. `+38% conversion`)
- pricing: 3 tiers, middle tier highlighted as "Most Popular" (distinct border + elevation)
- faq: `<details>`/`<summary>` styled via CSS, keyboard accessible, animated open state
- cta: full-width panel with primary button
- footer: flex layout, secondary links, subtle top border, muted text (optional newsletter form)

## DO / DONT
- do: always pair green/red delta indicators with `trending_up`/`trending_down` icons and `+`/`-` signs; animate bar widths on load; use BEM consistently
- dont: no pure white light-mode background; no Tailwind; no color-only state communication; no inline SVGs or lorem ipsum
