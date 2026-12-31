# THEME: Talavera
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: hand-painted Mexican majolica ceramic tradition (Puebla, Mexico, 16th century-present); maximalist edge-to-edge ornament with clean readable text areas
- brand: fictional Talavera ceramics studio landing page in English; no lorem ipsum

## TOKENS
- light: `--color-bg: #f5f2ea`; `--color-surface: #ffffff`; `--color-surface-2: #e7edf2`; `--color-text: #0b2f52`; `--color-text-muted: #3d5a75`; `--color-primary: #0b2f52`; `--color-accent: #d94f2b`; `--color-yellow: #f2b705`; `--color-green: #3f7d4c`; `--text-success: #3f7d4c`; `--text-error: #d94f2b`; `--border-default`, `--border-error`, `--border-success`. Contrast pairing: light bg pairs with `#0b2f52`, dark bg pairs with `#fefefe`/`#ffffff`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` class; deep cobalt palette (`#081f36` bg, `#0b2f52` surface, `#123a5e` surface-2), `#f5f2ea` light text; `--color-accent: #d94f2b`, `--color-yellow: #f2b705`, `--color-green: #3f7d4c` contrast-adjusted
- shape: `--radius-sm: 8px`, `--radius-md: 16px`, `--radius-lg: 28px`, `--radius-pill: 999px`; `--shadow-glaze`, `--shadow-glaze-sm`; `--space-1` through `--space-24`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`; signature `--glaze-sheen` (glossy diagonal highlight overlay on cards/buttons) and `--tile-border` (repeating multicolor cobalt/yellow/orange/green stripe)
- motion: `--ease-standard: cubic-bezier(0.34, 1.2, 0.4, 1)`; `--transition-fast: 150ms`; `--transition-normal: 250ms`; `prefers-reduced-motion: reduce` disables transforms/transitions globally

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Playfair Display` (`--font-display`) + `Fraunces` (`--font-sans`)
- scale: fluid responsive sizing across breakpoints
- icons: Google Material Symbols only (`dark_mode`/`light_mode`, `progress`, `check`, `error`, close); no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--danger` (`--color-accent` bg, light text); `2px` cobalt border; `--glaze-sheen` on primary; hover `box-shadow: var(--shadow-glaze-sm)` + `translateY(-1px)`; focus `3px solid var(--color-accent)` offset `3px`; active `scale(0.97)`; disabled `opacity: 0.45`; `.btn--loading` rotating Material Symbol `progress`
- card: `.card` with `3px` cobalt border, `8px` accent top border, `--shadow-glaze`, `--glaze-sheen` overlay; hover `translateY(-2px)` + shadow elevation shift
- other: plain CSS + BEM (`.btn--primary`, `.card__title`, `.pricing__tier`, `.input`, `.badge`, `.nav`); input focus uses accent border + `--shadow-glaze-sm`

## SECTIONS
- header: `.nav` with studio brand, anchor links, theme toggle (`aria-label="Toggle dark mode"`)
- hero: framed with `--tile-border` edges, ceramics studio headline, CTA
- features: 3 `.card`s with glaze sheen
- how_it_works: 3 steps, `--tile-border` section divider
- testimonials: customer quote cards
- pricing: 3 tiers
- faq: `<details>`/`<summary>` or ARIA buttons with CSS transition open/close
- cta: Final CTA section
- footer: `--tile-border` top border, secondary links, copyright

## DO / DONT
- do: apply `--tile-border` edge-to-edge (section dividers, hero frame, footer top) and `--glaze-sheen` while keeping text zones clean and readable; validate light and dark modes
- dont: use Tailwind unless requested; use inline SVGs or local icon files; mix non-BEM naming conventions
