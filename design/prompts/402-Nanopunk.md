# THEME: Nanopunk
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: nanotech futurism, swarming particle/grey-goo motifs, clinical near-future tech, molecular grid overlays, smart-material morphing surfaces, retrofuturism (200s-present)
- brand: Fictional English nanotech product (e.g. molecular fabrication / smart-material platform); clinical futuristic voice; no lorem ipsum

## TOKENS
- dark: default theme (`@media (prefers-color-scheme: dark)` + `.dark` on `<html>`); `--primary: #33f2c0`; `--secondary: #a6ff3d`; `--bg-primary: #050a09`; `--bg-secondary: #0d1917`; `--text-primary: #e6fff8`; `--text-secondary: #8fc9bc`; `--text-error: #ff4f6d`; `--text-success`; `--border-default: rgba(180,255,232,0.22)`; `--border-error`; `--border-success`; `--color-surface-strong: #142622`; `--color-swarm: #5ad1ff`; `--color-danger: #ff4f6d`; `--molecular-grid`: radial dot-lattice, 14px grid, `rgba(51,242,192,0.28)` dots; `--scan-rule`: thin glowing horizontal gradient line
- light: clinical cool near-white (`#fefefe`, never `#ffffff`); `--bg-primary: #eef4f2`; `--bg-secondary: #fefefe`; `--text-primary: #0a1512`; `--text-secondary: #3f6b5e`; `--primary`/`--secondary`/`--swarm` contrast-adjusted for light surfaces
- shape: `--radius-sm: 2px; --radius-md: 6px; --radius-lg: 12px; --radius-pill: 999px`; `--shadow-sm`/`--shadow-md`/`--shadow-lg` using `rgba(51,242,192,...)` glow values; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard: cubic-bezier(0.16, 1, 0.3, 1)`; subtle pure-CSS swarming ambient drift of `--molecular-grid` `background-position` on hero or pulsing dot-lattice keyframes (reduced-motion safe, preserves readability)

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Orbitron', sans-serif` (display); `--font-mono: 'Share Tech Mono', monospace` (mono/labels); `--font-sans: 'Inter', sans-serif` (body sans, replacing Eurostile)
- scale: fluid `--text-*` scale + `clamp()` where appropriate; uppercase letter-spaced clinical `.btn` labels
- icons: Google Material Symbols only (`check`, chevron, error, theme toggle); no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: clinical uppercase letter-spaced; hover border shifts to `--primary` + `--shadow-sm` glow; `:focus-visible` ring uses `--secondary`; disabled `opacity: 0.45`, grayscale; `.btn--primary` layers `--molecular-grid` under surface + `--scan-rule` glow edge; `.btn--danger` uses `--color-danger` distinct in both themes
- card: `--bg-secondary` with `--molecular-grid` overlay, `--border-default`, `--radius-lg`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md`; focus-within border `--primary`
- other: `.nav` layered with `--molecular-grid` and `--scan-rule`; `.input` focus primary ring, `--border-success`+`check` / `--border-error`+error icon; plain CSS base classes (`.nav`, `.btn`, `.btn--primary`, `.card`, `.input`, `.badge`) extended with consistent BEM (`.hero__title`, `.pricing__card`, `.faq__item`)

## SECTIONS
- header: `.nav` with `--molecular-grid` + `--scan-rule`, brand, nav links, Material Symbol theme toggle (`aria-pressed`, `aria-label`)
- hero: ambient drifting `--molecular-grid` or pulsing dot-lattice background; Orbitron `<h1>`, Share Tech Mono labels, Inter copy, primary/secondary CTAs
- features: 3 `.card`s with `--molecular-grid` surface, Material Symbols, clinical nanotech copy
- how_it_works: 3 steps detailing molecular fabrication/workflow
- testimonials: 3 cards with on-theme quotes
- pricing: 3 tiers; middle tier featured with `.badge` ("Most Popular") and stronger glow border (not color-only)
- faq: `<details>`/`<summary>` or ARIA accordion with rotating Material Symbol chevron and on-theme Q&A
- cta: Final CTA with newsletter `<label>`, `.input`, `.btn--primary` `.is-loading` support, `aria-live="polite"` error/status feedback
- footer: secondary links and copyright

## DO / DONT
- do: layer `--molecular-grid` and `--scan-rule` under nav, primary buttons, and cards; validate contrast in both dark default and clinical light mode
- dont: use `#ffffff` (use `#fefefe`), inline SVGs, local icon files, or unreadable swarming animations
