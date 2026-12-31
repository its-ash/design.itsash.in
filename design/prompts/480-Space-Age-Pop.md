# THEME: Space Age Pop
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1957-1972 retrofuturism; sleek white surfaces with primary color pops, molded plastic, spherical/pod forms, chrome bevels, op-art geometric patterns, astronaut-era optimism (*2001: A Space Odyssey* interiors, Panton furniture)
- brand: fictional Space Age retrofuturistic brand; all copy, class names, file names in English/ASCII; no lorem ipsum

## TOKENS
- light: `:root` default; `--color-bg: #f4f2ec`; `--color-surface: #ffffff` (`#fefefe` if near-white needed beyond `--color-surface`); `--color-surface-strong: #eceae2`; `--color-border: #d8d4c6`; `--color-text: #1c1b17`; `--color-text-muted: #5a564a`; `--color-primary: #e8542a`; `--color-accent: #2f8fd4`; `--color-chrome: #c7ccd1`; `--color-sun: #f2b705`
- dark: `.dark` on `<html>` + `@media (prefers-color-scheme: dark)`; `--color-bg: #14130f`; `--color-surface: #1f1e19`; `--color-text: #f4f2ec`; adjusted primary/accent for contrast; validate both light and dark modes
- shape: pod/orb radii `--radius-sm: 12px`, `--radius-md: 24px`, `--radius-lg: 48px`, `--radius-pill: 999px`; `--shadow-sm`, `--shadow-md`, `--shadow-lg`, `--shadow-chrome: inset 0 1px 0 rgba(255,255,255,0.8), inset 0 -6px 10px rgba(0,0,0,0.08)`; spacing `--space-1`..`--space-24`; `--z-dropdown: 10`, `--z-modal: 100`, `--z-toast: 200`; signature `--starburst: repeating-conic-gradient(from 0deg, var(--color-sun) 0deg 8deg, transparent 8deg 20deg)`; `--chrome-gradient: linear-gradient(135deg, #fdfdfd, #c7ccd1 45%, #fdfdfd 55%, #a9afb5)`
- motion: `--ease-standard: cubic-bezier(0.34, 1.2, 0.64, 1)`, `--ease-entrance`, `--ease-exit`; disable transforms/animations under `prefers-reduced-motion: reduce`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` or `@import`; `--font-sans: 'Poppins', system-ui, sans-serif`; map `--font-display` to Poppins heavy weights (Century Gothic/Cooper Black are not on Google Fonts)
- scale: Poppins across display/body; generous pod/pill proportions
- icons: Google Material Symbols (`dark_mode`, `light_mode`, etc.); no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `--radius-pill`, `--chrome-gradient` background, `--shadow-sm` + `--shadow-chrome`; hover `translateY(-2px) scale(1.02)` + `--shadow-md`; active `translateY(0) scale(1)`; focus-visible `outline: 2px solid var(--color-accent); outline-offset: 2px`; `.btn--primary` (`--color-primary` bg, `#fff` text); `.btn-danger` distinct in both themes
- card: `--color-surface` bg, `--radius-lg` (pod form), `--shadow-md` + `--shadow-chrome`, `1px` `--color-border`; hover `translateY(-2px)` + `--shadow-lg`
- other: pick either Tailwind CSS CDN or custom CSS in `style.css` consistently, mapping utilities to `--color-*` vars and `.btn`, `.btn--primary`, `.card`, `.input`, `.badge`, `.nav`; `.input` with chrome-inset shadow, `--radius-md`, focus `box-shadow: 0 0 0 3px color-mix(...)`; `--starburst` op-art accent used sparingly on badges (e.g., "New", pricing "Popular")

## SECTIONS
- header: `.nav` repeating pod radius + chrome bevel; theme toggle (`aria-label="Toggle dark mode"`, `dark_mode`/`light_mode`)
- hero: pure CSS decorative pod/sphere shapes (circles with `--chrome-gradient`), primary color pops, CTAs
- features: 3 `.card`s with pod radius, collapses to 1 column on mobile
- how_it_works: 3 steps
- testimonials: 3 cards with real names, roles, quotes
- pricing: 3 tiers with real plan names, prices, feature lists; "Popular" tier badge using `--starburst` sparingly
- faq: >=4 real Q&As; CSS-animated accordion (`--ease-standard`)
- cta: newsletter signup in Final CTA / Footer with `.input` + error feedback
- footer: secondary links + optional newsletter signup

## DO / DONT
- do: repeat pod radius + chrome bevel across nav, buttons, and cards; use `--starburst` sparingly on badges; validate contrast in both light and dark modes
- dont: no image assets (use pure CSS spheres/pods); no inline SVGs; no Century Gothic/Cooper Black (use Poppins heavy); no overusing `--starburst`
