# THEME: Teslapunk
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: dark-native retro-futuristic industrial electricity; crackling blue-white arc-lightning glow (`--shadow-arc`, `--arc-gradient`) paired with polished brass/copper coil trim (`--brass-trim`) across hero, cards, pricing, CTA
- brand: English Teslapunk landing page ("Wireless Age, Est. 1899"); wireless electricity optimism, coil demonstrations, "the future is already humming"; no lorem ipsum

## TOKENS
- light: `@media (prefers-color-scheme:light)` and `.light` class override; light surfaces `#fefefe` (never `#ffffff`) tinted toward midnight-blue mood (e.g. `#f2f6fb`); preserve contrast pairing in both modes
- dark: default `:root` dark-native midnight-blue palette; `--primary:#4fd8ff`; `--secondary:#d98a3d`; `--bg-primary:#060b1a`; `--bg-secondary:#0d1830`; `--color-surface-2:#142544`; `--text-primary:#eaf4ff`; `--text-secondary:#9fb8d9`; `--border-default:#a8622f`; `--color-brass:#c9a24b`; `--color-copper:#a8622f`; plus `--text-success`, `--text-error`, `--border-error`, `--border-success`; signature `--arc-gradient`, `--brass-trim`, `--bg-image`
- shape: `--radius-sm:3px`; `--radius-md:10px`; `--radius-lg:22px`; `--radius-pill:999px`; `--shadow-sm`, `--shadow-md`, `--shadow-arc`, `--shadow-brass`; `--spacing-gap:24px`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`
- motion: `--transition-fast:.15s`; `--transition-normal:.25s`; `--ease-standard:cubic-bezier(0.2,0.8,0.3,1)`; subtle CSS-animated "arc crackle" pulse on hero primary CTA and filament-glow text-shadow on display headings, disabled under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Cinzel` (display headings), `Cormorant` (body serif), `JetBrains Mono` (labels, step numbers, pricing figures); clean custom CSS
- scale: fluid sizing; filament-glow text-shadow on display headings
- icons: Google Material Symbols (`dark_mode`/`light_mode`, feature/FAQ/modal glyphs); no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn-danger` (distinct in both themes, e.g. "Cancel subscription" in pricing); hover arc glow (`--shadow-arc`) + `translateY(-1px)`; focus ring `--color-primary`; active `scale(0.97)`; disabled `opacity:.45`
- card: `--color-surface` + `--arc-gradient` overlay, brass-trim top border (`border-image:var(--brass-trim) 1`), `--shadow-brass`; hover `translateY(-2px)` + intensified arc shadow; `:focus-within` brass/primary border highlight
- other: `.nav`, `.input` (arc focus ring), `.badge` + BEM for new components (never mix conventions); inline FAQ expansion requires no modal (if added, use `--z-modal`)

## SECTIONS
- header: `.nav` with links + theme toggle (`dark_mode`/`light_mode`)
- hero: `.badge` ("Wireless Age, Est. 1899"), Cinzel display headline with filament-glow, subcopy, `.btn--primary` (arc-crackle pulse) + secondary `.btn`, `--arc-gradient` backdrop
- features: 3 `.card` components with Material icons, headings, copy, brass-trim + arc gradient
- how_it_works: 3 numbered steps with `--font-mono` (`JetBrains Mono`) numerals and brass-trim connectors
- testimonials: 3 quote cards with attributed names/roles
- pricing: 3 tier cards; middle tier highlighted with arc glow + "Most Popular" `.badge`; each with CTA (`.btn-danger` themed for destructive actions)
- faq: accessible accordion (`<details>`/`<summary>` or ARIA pattern), animated open/close
- cta: full-width Final CTA with email `.input` + `.btn--primary` + inline `aria-live` validation
- footer: secondary links, theme toggle, copyright

## DO / DONT
- do: default `:root` to midnight-blue dark palette and override light via `@media (prefers-color-scheme:light)` + `.light`; validate AA contrast in both themes; repeat `--arc-gradient` and `--brass-trim` across surfaces
- dont: use `#ffffff` in light mode (use `#fefefe` or `#f2f6fb`); keep arc-crackle/filament animations under `prefers-reduced-motion`; mix naming conventions or use inline SVGs
