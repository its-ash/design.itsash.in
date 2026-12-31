# THEME: Laserwave / Darksynth
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Dark Tech & Cyber retrofuturism (Perturbator / Carpenter Brut visuals); cinematic, ominous, aggressive neon on black; fixed dual radial-glow backdrop + global 1px/3px VHS scanlines
- brand: English darksynth-flavored tech product (e.g., synth/audio platform or cyber product); cinematic, ominous tone; no lorem ipsum

## TOKENS
- dark: **default aesthetic**; `--color-bg: #0a0014`; `--color-surface: #170a2e`; `--color-surface-strong: #23103f`; `--color-border: rgba(255,43,109,0.35)`; `--color-text: #f5e9ff`; `--color-text-muted: #b48ecf`; `--color-primary: #ff2b53`; `--color-accent: #9b30ff`; `--color-glow-2: #ff2b6d`; `--bg-image`: dual radial gradients (purple top glow `rgba(155,48,255,0.35)`, red bottom glow `rgba(255,43,83,0.25)` over `--color-bg`); `--scanlines`: repeating 1px/3px horizontal VHS scanlines `rgba(255,255,255,0.03)`
- light: mandatory (`@media (prefers-color-scheme: light)` + `.light` class); near-white `#fefefe` bg (never `#ffffff`), light lavender surfaces, dark `#170a2e` / `#0a0014` text, contrast-adjusted red/purple accents (e.g., darker red `#c9163a` for text-on-light); preserve scanline/glow legibility
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px`; `--radius-pill: 999px`; neon glow shadows `--shadow-sm: 0 0 8px rgba(255,43,83,0.45)`, `--shadow-md: 0 0 20px rgba(255,43,83,0.5), 0 0 40px rgba(155,48,255,0.25)`, `--shadow-lg: 0 0 32px rgba(255,43,83,0.6), 0 0 64px rgba(155,48,255,0.35)`; `--space-1: 4px`..`--space-24: 96px` (4/8/12/16/24/32/48/64/96); `--z-dropdown: 1000`, `--z-modal: 1100`, `--z-toast: 1200`
- motion: `--ease-standard: cubic-bezier(0.2, 0, 0, 1)`; `--transition-fast: 150ms`; `--transition-normal: 250ms`; subtle hero glow pulse; `prefers-reduced-motion: reduce` disables all transforms, transitions, pulses

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Orbitron', 'Rajdhani', system-ui, sans-serif` (headings); `--font-sans: 'Rajdhani', 'Barlow Condensed', system-ui, sans-serif` (body); `--font-mono: 'Share Tech Mono', ui-monospace, monospace` (labels/eyebrows/step numbers/copyright); Google Fonts `<link>`
- scale: `--text-xs: 0.75rem` to `--text-5xl: 4rem` + fluid `clamp()`
- icons: Google Material Symbols only; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: bold Rajdhani, `letter-spacing: .04em`, `padding: var(--space-3) var(--space-6)`, `--radius-md`, `--color-surface-strong` bg, `1px solid var(--color-primary)`, `--shadow-sm`; hover `--shadow-md` + `translateY(-1px)`; `:focus-visible` `outline: 2px solid var(--color-accent); outline-offset: 2px`; active `translateY(0)` + `--shadow-sm`; disabled `opacity: .45`, `box-shadow: none`; `.btn--primary` `linear-gradient(90deg, var(--color-primary), var(--color-accent))`, `#fff` text, transparent border, `--shadow-md`; `.btn--danger` distinct in both modes
- card: `--color-surface`, `--radius-lg`, `1px solid var(--color-border)`, `--shadow-sm`, `padding: var(--space-6)`; hover `translateY(-2px)` + `--shadow-md`; `:focus-within` border highlight
- other: `body` sets `background: var(--scanlines), var(--bg-image); background-attachment: fixed; min-height: 100vh`; `.nav` `gap: var(--space-4)`, `padding: var(--space-3) var(--space-6)`, `--color-surface`, `1px solid var(--color-border)`, `--radius-lg`, `--shadow-sm`, sticky + backdrop blur on desktop; `.badge` inline-flex pill, `--text-xs`, bold, `--color-surface-strong` bg, `--color-primary` text & border, `text-shadow: 0 0 6px rgba(255,43,83,0.6)`; `.input` `--color-surface-strong`, `1px solid var(--color-border)`, focus `--color-primary` + `--shadow-sm` glow, valid/invalid with Material icons

## SECTIONS
- header: `.nav` sticky with backdrop blur; visible theme toggle (`aria-pressed`, `aria-label` "Toggle dark mode") + `aria-live` feedback
- hero: full-viewport flex column; Orbitron `h1` with red/purple dual `text-shadow` glow; `.badge` eyebrow in Share Tech Mono; primary + secondary `.btn` pair; subtle animated glow pulse
- features: 3 `.card`s in wrapping flex row; Material Symbol icon in glowing circular container, title, copy
- how_it_works: 3 numbered steps, `--font-mono` step numbers with neon glow, connected by glowing horizontal rule on desktop
- testimonials: 3 `.card`s with quote, name in `--color-primary` glow, Material icon avatar (no external images)
- pricing: 3 tier `.card`s; middle tier marked "Most Popular" with `.badge`, stronger border, `--shadow-md`, `.btn--primary`; Orbitron price, `check` feature list
- faq: `<details>`/`<summary>` or accessible accordion with Material expand icons + CSS transitions
- cta: centered flex section, gradient glow backdrop, headline + `.btn--primary`
- footer: flex, secondary links (About, Contact, Privacy, Terms, Social), muted text, small logo, `--font-mono` copyright

## DO / DONT
- do: keep `--scanlines` and neon glows subtle enough to maintain AA contrast in both modes; keep `script.js` scoped strictly to theme toggle `localStorage` persistence + `prefers-color-scheme` fallback unless requested; use BEM naming
- dont: use `#ffffff` in light mode; use inline `<style>`, inline `style="..."`, inline SVGs, local icon files, or inline `<script>`
