# THEME: Weirdcore
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Weirdcore eerie, dream-logic, nostalgic-dread aesthetic styled like a scanned, slightly-wrong photograph; aged-paper surfaces, 2px sharp corners, negative card/panel tilt, contrast/desaturate grain filter, crimson/cobalt/sickly-olive accents
- brand: original Weirdcore product/landing experience in comprehensible, accessible English copy (e.g., "you were always here", "the signal remembers"); Tailwind CSS (`@layer`/`@apply`) or custom CSS with BEM; `localStorage` theme persistence

## TOKENS
- light: default aged-paper palette (`--color-bg` / `--bg-primary: #d8d3c4`, never pure `#ffffff`; use `#fefefe` if near-white needed); `--color-surface` / `--bg-secondary: #eae5d6`; `--color-surface-strong: #f4f0e4`; `--color-border` / `--border-default: #6b6558`; `--color-text` / `--text-primary: #201f1a`; `--color-text-muted` / `--text-secondary: #55523f`; `--color-primary` / `--primary: #c23b3b`; `--color-accent` / `--secondary: #3b6fc2`; `--color-sickly: #a8b23f`; plus semantic `--text-success`, `--text-error`, `--border-error`, `--border-success`
- dark: `@media (prefers-color-scheme: dark)` and `.dark`; `--color-bg: #1a1913`; `--color-surface: #24221b`; `--color-surface-strong: #2e2b22`; `--color-border: #6b6558`; `--color-text: #e8e3d2`; `--color-text-muted: #a39d86`; `--color-primary: #c23b3b` (lighten to `#d95252` if contrast fails); `--color-accent: #6b9ae0`; `--color-sickly: #b8c24f`; pair dark surfaces with `#f4f0e4` / `#e8e3d2` light text
- shape: `--radius-sm: 2px`; `--radius-md: 2px`; `--radius-lg: 2px`; `--radius-pill: 999px`; `--shadow-sm: 0 1px 0 rgba(0,0,0,0.3)`; `--shadow-md: 0 3px 0 rgba(0,0,0,0.3)`; `--shadow-lg: 0 6px 10px rgba(0,0,0,0.35)`; `--grain-filter: contrast(1.05) saturate(0.75) brightness(0.98)`; `--tilt-off: rotate(-0.6deg)`; `--arrow-overlay: "→"`
- motion: `--ease-standard: cubic-bezier(0.6, 0, 0.4, 1)`; `--transition-fast`, `--transition-normal`; `prefers-reduced-motion: reduce` disables tilts, transforms, and shimmer

## TYPOGRAPHY & ICONS
- fonts: Google Fonts weirdcore display/mono face **VT323** or **Special Elite** bound to `--font-display` / `--font-mono` (fallbacks `Cutive Mono`, `Courier Prime`, `'Impact', 'Arial Narrow', sans-serif`, `'Courier New', monospace`); body `--font-sans: 'Times New Roman', 'Georgia', serif`
- scale: fluid `clamp()` sizing; BEM classes `.btn`, `.card`, `.input`, `.badge`, `.nav`
- icons: Google Material Symbols only (`dark_mode`, `light_mode`, `check`, `error`, `close`, etc.)

## COMPONENT OVERRIDES
- btn: `.btn--primary` uses `--color-primary` bg with `#f4f0e4` text; hover `rotate(0.8deg) translateY(-1px)`; focus-visible `2px dashed var(--color-primary)` with `3px` offset; active `rotate(-0.4deg)`; raised tilt/grain applied; `.btn-danger` distinct in both themes
- card: `--color-surface` bg, 1px `--color-border`, `--shadow-lg`, `transform: var(--tilt-off)`, `filter: var(--grain-filter)`; optional `::after` arrow overlay (`content: var(--arrow-overlay)`) in `--color-primary` at ~50% opacity; hover shadow shift or `translateY(-2px)`
- other: raised surfaces (nav, badges) also carry `transform: var(--tilt-off)` and `filter: var(--grain-filter)`; optional placeholder photos from `https://picsum.photos` styled with `--grain-filter`

## SECTIONS
- header: tilted/grain nav with brand, anchor links, visible theme toggle (`aria-pressed`, `aria-label` "Switch to dark mode" / "Switch to light mode"), mobile collapse
- hero: weirdcore dream-logic English headline, subcopy, primary CTA, eerie tilted/grain visuals
- features: 3 tilted `.card`s with `::after` `→` overlay and weirdcore-themed English copy
- how_it_works: 3 steps in responsive flex layout
- testimonials: eerie/nostalgic English quotes in tilted `.card`s
- pricing: 3 tiers in `.card`s
- faq: accessible accordion
- cta: Final CTA with newsletter `.input-group` (`aria-live` feedback)
- footer: secondary link groups + copyright

## DO / DONT
- do: apply `--tilt-off` and `--grain-filter` to raised surfaces (nav, cards, buttons, badges); validate both `#d8d3c4` aged-paper light and `#1a1913` dark modes for contrast and visible borders; keep `2px` sharp radii
- dont: use pure `#ffffff` anywhere; forget to disable tilts/transforms under `prefers-reduced-motion: reduce`; sacrifice English comprehensibility or a11y for aesthetic
