# THEME: AER - climate dial
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Neumorphism (softneum) with gradients, 2020s Digital; physical-feeling soft circular dial, dual box-shadow extrusions on `#E8EEF2`, soft gradients and CSS masks; keywords: softneum, dial, climate, neumorphism, gradient; Light-first default with full dark mode
- brand: AER (fictional smart home climate control dial); English marketing copy only

## TOKENS
- light: default; `--primary:#4db8e8` (non-text accents only: dial arc, gradient fills, icon fills); `--primary-strong:#1f7fb0` (darker derived shade for accent text, links, focus rings; `#4db8e8` fails contrast on `#E8EEF2`); `--secondary:#4a5a66`; `--bg-primary:#E8EEF2` (canvas, never `#ffffff`); `--bg-secondary:#ffffff` (card surfaces / shadow highlights; `#fefefe` where near-white surface needed); `--text-primary:#4a5a66`; `--text-secondary:#8a99a5`; `--neu-light:#ffffff`; `--neu-dark:#c3ccd4`; `--shadow-neu-out:8px 8px 16px var(--neu-dark), -8px -8px 16px var(--neu-light)`; `--shadow-neu-in` (inverted inset pair); `--shadow-neu-flat`; `--gradient-accent` (soft `#4db8e8` into `#E8EEF2`/`#c3ccd4`); `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` (`localStorage` persistence + `prefers-color-scheme` fallback); `--bg-primary:#232a30` (derived from `#4a5a66`); `--neu-light:#2c343b`; `--neu-dark:#171c21` so extrusions stay visible; high-contrast light text + dark-safe `--primary-strong`
- shape: generous `--radius-lg`/`50%` for dial and pills; `--radius-sm`, `--radius-md`; `--shadow-sm`, `--shadow-md`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; slow ambient gradient-arc rotation on hero dial (disabled under `prefers-reduced-motion`); CSS filters (`drop-shadow`, slight `saturate()`) where performant

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Sora'` (headings, fluid `clamp()` hero H1); `--font-base:'Inter'` (body); Google Fonts `<link>`
- scale: fluid `clamp()` on hero headline; softneum generous radii
- icons: Google Material Symbols Rounded (`settings`, `thermostat`, `bolt`, `savings`, `arrow_forward`, `check_circle`, `expand_more`, `star`, `star_half`, `error`, `dark_mode`, `light_mode`); zero SVGs anywhere (even hero dial is pure CSS + Material Symbols)

## COMPONENT OVERRIDES
- btn: `.btn`/`.neu-btn` raised `--shadow-neu-out`; `.btn--primary` uses `--gradient-accent` fill + white text; hover lift/shadow deepen + `filter: brightness()`; focus uses `--primary-strong` `box-shadow` ring avoiding neu shadow collision; active `--shadow-neu-in` + `scale(0.97)`; `.btn--danger` distinct in both themes
- card: `.neu-card` (`--bg-secondary` on `--bg-primary`, `--shadow-neu-out`, soft `--border-default`); hover `translateY(-2px)` + deepened shadow; focus-within highlights border via `--primary`; `.neu-card--skeleton` shimmer; empty state uses Material Symbol inside neumorphic inset circle
- other: Tailwind CSS utility base with `@layer`/`@apply` + semantic reusable classes (`.neu-card`, `.neu-btn`, `.neu-input`, `.neu-inset`, `.section`, `.container`, `.dial`); BEM exclusively; `.neu-input` uses `--shadow-neu-in`; FAQ uses `<button aria-expanded aria-controls>` + `role="region"` (`grid-template-rows: 0fr -> 1fr` or `max-height`, `expand_more` rotates 180deg)

## SECTIONS
- header: sticky neumorphic bar; wordmark "AER"; section anchors; visible neumorphic theme toggle (`aria-pressed`, dynamic `aria-label` "Switch to dark mode"/"Switch to light mode", Material icon); primary CTA; mobile collapses to neumorphic icon button + dropdown (`--z-dropdown`, `Esc` closes, managed focus)
- hero: flex layout pairing headline, subheadline, dual CTAs ("Get AER", "See it in action" ghost) with interactive **Climate Dial**: pure CSS nested circular divs (outer raised `--shadow-neu-out` ring, inner `--shadow-neu-in` well, `conic-gradient` progress arc from `--gradient-accent`, `repeating-conic-gradient` tick marks, CSS Mask arc fade, `transform: rotate()` needle, center `thermostat` icon + temp readout); `role="slider"` (`aria-valuemin="16"`, `aria-valuemax="28"`, `aria-valuenow`, `aria-label="Target temperature"`), pointer drag + Arrow keys adjust by 0.5 deg
- features: 3 neumorphic cards with icon in inset circle, title, copy (precision comfort, adaptive learning, energy insight)
- how_it_works: 3 steps with numbered neumorphic markers connected by thin `--gradient-accent` line (no mobile overflow)
- testimonials: 3 cards with quote, `star`/`star_half` rating, initials avatar in `--gradient-accent` circle
- pricing: 3 tiers (middle featured: larger padding, `--gradient-accent` border/glow, "Most Popular" badge); neumorphic Monthly/Yearly segmented toggle (`aria-pressed`, `data-` price swap, `aria-live` announcement)
- faq: 5-6 items in button + `role="region"` accordion
- cta: full-width panel tinted with `--gradient-accent` (masked soft fade), headline, email `.neu-input` form (loading -> success feedback)
- footer: brand block; secondary link columns (Product, Company, Support, Legal) with real anchor `href`s where possible; social links as neumorphic icon-only buttons with accessible names; copyright line

## DO / DONT
- do: use `--primary-strong` (`#1f7fb0` in light) for accent text/links/focus rings; pair every inset/pressed shadow state with a border, icon, or color shift; keep all gradients inside source palette
- dont: use `#4db8e8` for text on `#E8EEF2`; rely on shadow/elevation alone to communicate state; use `#ffffff` as page background; use SVGs anywhere (including hero dial); scatter one-off utility soup for component states
