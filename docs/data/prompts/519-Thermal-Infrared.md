# THEME: Thermal / Infrared
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Thermal / Infrared; heatmap aesthetic, thermal-camera color mapping, glowing edges, body-heat blobs, sci-fi surveillance, high-tech, eerie
- brand: Fictional high-tech/surveillance product; realistic English copy; mono surveillance micro-labels (e.g. `IR-04 // SIGNAL ACTIVE`); no lorem ipsum

## TOKENS
- light: secondary inverted palette (`.light` + `@media (prefers-color-scheme: light)`); near-white `#fefefe` bg (never pure `#ffffff`), light surfaces keeping purple/orange heat-ramp accents and dark text pairing; heat-gradient surfaces always pair with `#170003` text
- dark: default palette; `--color-bg: #0a0014`, `--color-surface: #1a0a2e`, `--color-surface-strong: #26123f`, `--color-border: #5b1a6b`, `--color-text: #f5f0e8`, `--color-text-muted: #c9a8d9`, `--color-primary: #ff6a1a`, `--color-accent: #ffd23f`, `--color-heat-cold: #3a0ca3`; gradients `--heat-ramp: linear-gradient(90deg, #0a0014 0%, #3a0ca3 30%, #ff1a4a 55%, #ff6a1a 75%, #ffd23f 90%, #fff8e7 100%)`, `--heat-glow-edge: linear-gradient(90deg, var(--color-heat-cold), var(--color-primary), var(--color-accent))`; define `--text-success`, `--text-error` in `:root`
- shape: `--radius-sm: 4px`, `--radius-md: 8px`, `--radius-lg: 14px`, `--radius-pill: 999px`; heat-glow shadows `--shadow-sm: 0 0 8px rgba(255,106,26,0.25)`, `--shadow-md: 0 0 24px rgba(255,106,26,0.35)`, `--shadow-lg: 0 0 48px rgba(255,106,26,0.45)`; `--space-1`..`--space-24` (4/8/12/16/24/32/48/64/96px); `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--ease-standard: cubic-bezier(0.2, 0, 0, 1)`, `--transition-fast: 150ms`, `--transition-normal: 250ms`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Rajdhani` (`--font-sans: 'Rajdhani', 'Barlow Condensed', system-ui, sans-serif`, `--font-display: 'Rajdhani', 'Oswald', sans-serif`) + `JetBrains Mono` (`--font-mono: 'JetBrains Mono', ui-monospace, monospace` for surveillance readouts)
- scale: full `--text-xs` through `--text-5xl` scale
- icons: Google Material Symbols (`sensors`, `visibility`, `thermostat`, `radar`, `warning`, `dark_mode`, `light_mode`); inline SVGs and local icon files forbidden

## COMPONENT OVERRIDES
- btn: BEM `.btn`, `.btn--primary`, `.btn--danger`; primary uses `--heat-glow-edge` background with `#170003` text; hover escalates glow (`--shadow-sm` -> `--shadow-md`) + `translateY(-1px)`; `:focus-visible` uses `--color-accent` outline; `.btn-danger` / `.btn--danger` distinct in both themes
- card: `--color-surface` bg, `--radius-lg`, `--shadow-md`, 3px top border using `--heat-ramp` via `border-image`; hover shifts to `--shadow-lg` + `translateY(-2px)`
- other: `.input-group`, `.input` (focus glow `--shadow-sm` + `--color-primary` border), `.badge`, `.nav`; `--heat-ramp` / `--heat-glow-edge` glowing edges/underlines on nav border, card tops, buttons, badges; pure-CSS radial-gradient "body-heat blob" glows (no images)

## SECTIONS
- header: nav with `--heat-ramp` glowing border + theme toggle (`dark_mode`/`light_mode`)
- hero: thermal headline, surveillance micro-label (e.g. `IR-04 // SIGNAL ACTIVE`), pure-CSS radial body-heat blob glows, primary CTA
- features: 3 cards with `--heat-ramp` 3px top border + Material Symbols
- how_it_works: 3 numbered steps
- testimonials: customer quote cards
- pricing: 3 tiers with explicit prices
- faq: Q&A accordion (inline expand)
- cta: final CTA + newsletter signup form (`.input-group` + `.input`)
- footer: secondary links

## DO / DONT
- do: pair `#170003` dark text on `--heat-ramp` / `--heat-glow-edge` surfaces; use strict BEM (`.btn--primary`, `.card__title`, `.faq__item`); use pure-CSS radial gradients for body-heat blobs and mono micro-labels for sci-fi surveillance feel
- dont: use pure `#ffffff` in light mode; use image files or inline SVGs for heat blobs or icons; let thermal textures degrade text contrast or readability
