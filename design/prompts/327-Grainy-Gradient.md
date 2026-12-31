# THEME: Grainy Gradient
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: dark-first atmospheric radial gradient layered with tactile fractal-noise grain, warm coral primary, and violet accents
- brand: realistic English copy for a premium product; no lorem ipsum

## TOKENS
- dark: default `:root` palette; `--color-bg: #1c1626`; `--color-surface: #241d31`; `--color-surface-strong: #2e2540`; `--color-border: rgba(255,255,255,0.10)`; `--color-text: #f4f1f8`; `--color-text-muted: #b8aec7`; `--color-primary: #ff8a5c`; `--color-accent: #7c6cf0`; `--color-grad-a: #2a1b3d`; `--color-grad-b: #6b3fa0`; `--color-grad-c: #ff8a5c`; `--bg-image: radial-gradient(120% 90% at 15% -10%, var(--color-grad-c) 0%, var(--color-grad-b) 45%, var(--color-grad-a) 100%)`; `--grain-svg` (SVG fractal-noise data-URI: `feTurbulence baseFrequency='0.85' numOctaves='2'`, desaturated, opacity 0.35); expose generic aliases `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`
- light: `@media (prefers-color-scheme: light)` and `.light` class override; `#fefefe` / soft lavender surfaces paired with `#241d31` dark text; preserve gradient/grain character and high contrast pairing
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`; `--shadow-sm`, `--shadow-md`, `--shadow-lg`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` (`--font-sans`, `--font-display`) + `JetBrains Mono` (`--font-mono` for code/eyebrow accents)
- scale: fluid `clamp()` sizing; hero display headline starts at `--text-5xl` and clamps down
- icons: Google Material Symbols only; no inline SVGs anywhere in HTML (sole permitted SVG is `--grain-svg` data-URI in CSS)

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, ghost secondary, `.btn--danger` (distinct in both themes), `.btn--loading` (CSS spinner preserving button dimensions); hover `translateY(-1px)` + `--shadow-md`; focus-visible `outline: 2px solid var(--color-primary)`; active `scale(0.97)`
- card: `.card` grain surface (`--grain-svg` via `background-blend-mode: overlay`) + `--shadow-md`; hover `translateY(-2px)` + shadow shift; `:focus-within` border highlight
- other: `body::before` full-page grain overlay (`mix-blend-mode: overlay; opacity: 0.5; pointer-events: none`); repeat `--grain-svg` at low opacity via `background-blend-mode: overlay` on `.nav`, `.card`, `.badge`; `.input` focus ring via `color-mix` with primary and `--text-error` invalid state; BEM classes (`.btn`, `.btn--primary`, `.card`, `.nav`, `.input`, `.badge`)

## SECTIONS
- header: sticky pill-shaped `.nav` with grain surface, logo text, links to all sections, Material Symbols theme toggle (`aria-pressed`, `aria-label`, `localStorage` + `prefers-color-scheme`), `.btn--primary` CTA
- hero: full-viewport grainy gradient field, mono eyebrow `.badge`, `--text-5xl` display headline, muted subcopy, dual CTAs (`.btn--primary` + ghost), scroll cue
- features: 3 `.card`s (`flex-direction: column; align-items: flex-start`), Material Symbol icon inside gradient chip, title, description
- how_it_works: 3 numbered steps in flex row (collapses to column `<768px`); step numbers styled with primary-to-accent gradient text
- testimonials: 3 quote cards with avatar initials circle, quote, muted name/role
- pricing: 3 tiers; middle tier visually elevated (gradient border or `--color-surface-strong`, "Most Popular" `.badge`); check-icon feature list + CTA per tier
- faq: `<details>`/`<summary>` accordion styled as cards with CSS open/close transitions and focus-visible rings (no JS)
- cta: full-width gradient panel with grain overlay, headline, email `.input` + `.btn--primary` in flex row (column `<768px`), JS email validation with `aria-live` feedback
- footer: logo, secondary link columns, social icon links, copyright, back-to-top link

## DO / DONT
- do: default `:root` to the dark palette; apply `body::before` grain overlay and surface `--grain-svg` blend overlays; honor `prefers-reduced-motion` on all transitions; use consistent BEM classes
- dont: omit `--grain-svg` or `body::before` overlay; embed inline `<svg>` in HTML; mix class naming conventions; use placeholder copy
