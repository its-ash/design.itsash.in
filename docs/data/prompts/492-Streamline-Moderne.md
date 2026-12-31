# THEME: Streamline Moderne
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1930s Art Moderne; aerodynamic curves, horizontal speed lines, rounded locomotive/ocean-liner silhouettes, silver/cream/chrome accents, sleek machine-age futurism.
- brand: Confident 1930s machine-age English copy (e.g., "Streamlined from bow to stern", "Built for speed, engineered for tomorrow"); zero lorem ipsum.

## TOKENS
- light: `--primary:#16414d` (deep petrol); `--accent:#c9a34b` (brass/gold); `--chrome:#9aa7ac`; `--bg-primary:#f2efe9`; `--bg-secondary:#e6e2d8`; `--color-surface:#fefefe` (never pure white); `--text-primary:#1c2226`; `--text-muted:#52605f`; `--border-default:#b9c1c6`; map semantic aliases `--secondary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-error`, `--border-success` with WCAG AA contrast; `--speed-lines` (repeating horizontal chrome stripes) & `--chrome-band` (vertical chrome gradient)
- dark: `@media (prefers-color-scheme: dark)` + `.dark`; suggested: `--bg-primary:#0d1b20`; surface `#12242b`; text `#eef1f0`; muted `#9aa7ac`; `--primary:#3d7a8a`; `--accent:#d4b06a` (verify WCAG AA in both modes)
- shape: aerodynamic radii `--radius-sm:10px`; `--radius-md:20px`; `--radius-lg:40px`; `--radius-pill:999px`; `--shadow-sm/md/lg`; `--space-*` scale; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`; rounded "hull" curve section dividers
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.16,1,0.3,1)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Poppins` (`--font-sans`) + `Bebas Neue` (`--font-display`, condensed 1930s display headlines)
- scale: condensed display headlines paired with clean geometric sans body
- icons: Google Material Symbols only (`dark_mode`, `light_mode`, etc.); zero inline SVG, local files, or emoji icons

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--danger`, `.btn--chrome`; `--radius-pill`; hover signature `transform:translateX(3px)` + `--shadow-md`; `:focus-visible` `--color-accent` ring (`outline-offset:2px`); `:active` `scale(0.97)`; `.is-loading` swaps label icon for spinning Material Symbol (`animation:spin`) without dimension shift
- card: `.card` `--radius-lg` (`40px`), `--shadow-md`, subtle border, left speed-line band via `::before`; hover `translateY(-2px)` + `--shadow-lg`; `:focus-within` `--color-accent` border; `.card--skeleton` shimmer; empty state
- other: `.input`/`.input-group` with primary `box-shadow` + `color-mix` focus ring; `.badge` & `.nav` styled with `--speed-lines` / `--chrome-band`

## SECTIONS
- header: `.nav` with `--speed-lines`/`--chrome-band`, wordmark, anchor links, `dark_mode`/`light_mode` toggle
- hero: headline, subcopy, primary + secondary CTA, decorative speed-line motif, aerodynamic rounded ends
- features: 3 `.card` items with Material Symbols and left `::before` speed-line band
- how_it_works: 3 numbered steps as horizontal "assembly line" with chrome connectors (collapses to column on mobile)
- testimonials: 3 quotes
- pricing: 3 tiers; middle `.card--featured` with `.badge`
- faq: 5-6 Q&As via CSS-styled `<details>/<summary>` (or accessible accordion/modal)
- cta: full-width band with `--chrome-band` or `--primary` background + form feedback
- footer: brand, secondary links, legal line, `--speed-lines`/`--chrome-band` motif

## DO / DONT
- do: apply `--speed-lines`, `--chrome-band`, rounded aerodynamic ends, and rounded "hull" dividers consistently; use custom BEM CSS (Tailwind optional via `@layer`/`@apply` mapped to vars)
- dont: use `#ffffff` pure white (`#fefefe` max); use inline SVGs, local icon files, or emoji icons; omit dark mode or `prefers-reduced-motion` guard
