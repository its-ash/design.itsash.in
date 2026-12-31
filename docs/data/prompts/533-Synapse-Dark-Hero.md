# THEME: Synapse Dark Hero
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 dark-first SaaS premium landing; pure `#000000` background, full-opacity floating HLS hero video behind text with zero overlay, frosted glassmorphism navbar and badges, silver-gradient featured pricing border, staggered CSS fade-in-up entrances
- brand: realistic English SaaS copy; no lorem ipsum, no unrequested placeholders

## TOKENS
- light: optional toggled light mode (`#fefefe` near-white bg, black text, inverted glass/border tokens with AA contrast); persisted in `localStorage` with `prefers-color-scheme` fallback
- dark: default theme: `--bg-primary:#000000` (pure black); `--bg-secondary:#0a0a0a`; `--text-primary:#ffffff`; `--text-secondary:#888888`; `--muted:#6B7280`; `--glass-badge:rgba(255,255,255,0.1)`; `--glass-border:rgba(255,255,255,0.2)`; `--gradient-border:rgba(255,255,255,0.3)`; plus semantic `--primary`, `--secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast` (fixed navbar sits below modals/toasts)
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; pure CSS staggered fade-in-up `@keyframes` with per-element `animation-delay` (in place of Framer Motion for static HTML/CSS/JS); disabled under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` bound to `--font-base` (e.g. `Inter` or `Space Grotesk` for SaaS headline)
- scale: massive hero H1 `clamp(2.5rem,8vw,80px)` white; Tailwind CSS via CDN or `@layer`/`@apply` custom CSS mapped to tokens with reusable classes (`.btn`, `.card`, `.badge-glass`, `.input-group`, `.navbar`, `.marquee`)
- icons: Google Material Symbols/Icons only; no raw inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: primary solid `#000000` fill with white border; secondary transparent glass (`--glass-badge`, blur, white border); global `.btn-danger` distinct in both themes
- card: `background:var(--bg-secondary)` (`#0a0a0a`), `1px solid var(--glass-border)`, `--radius-md`; hover `translateY(-2px)` + shadow shift
- other: `.badge-glass` `background:var(--glass-badge); backdrop-filter:blur(12px); 1px solid var(--glass-border)`; FAQ uses native `<details>`/`<summary>` glass panels with rotating `expand_more` on `[open]`

## SECTIONS
- header: fixed full-width glassmorphism `.navbar` (`backdrop-filter:blur(12px)`, `background:rgba(255,255,255,0.1)`, `1px solid rgba(255,255,255,0.2)`, light-mode adjusted, below `--z-modal`/`--z-toast`) + theme toggle (`aria-pressed`/`aria-label`)
- hero: flex row of 3 `.badge-glass` pills (Material Icon + label); ~80px (`clamp(2.5rem,8vw,80px)`) white headline with fade-in-up stagger; `--text-secondary` subhead; solid-black/white-border primary CTA + transparent-glass secondary CTA; behind text (`pointer-events:none`, lower z-index): ~5s looping ~16:9 HLS abstract geometric/particle video via `hls.js` CDN + poster fallback (known public Mux/Apple demo stream or local loop with HLS `<source>`), `height:80vh; position:absolute; bottom:35vh; opacity:1` with NO overlay
- features: 3-column -> 1-column flex grid of `.card`s with Material Icon, title, description
- how_it_works: 3-step vertical/horizontal flow with numbered glass badges, CSS border/pseudo-element connector lines (no decorative DOM bloat), staggered entrance animation
- testimonials: 3 glass quote cards (flex row -> column) with Material Icon or initials avatar, quote, author + role
- pricing: 3 tiers; middle tier elevated with gradient border (`1px solid transparent` + `linear-gradient` `rgba(255,255,255,0.3)` -> `#888888`) and "Most Popular" glass badge; check icons + CTA
- faq: 5-6 native `<details>`/`<summary>` glass items with CSS transition + rotating `expand_more`
- cta: full-width glass panel, headline + solid-black/white-border CTA (plus optional form/email capture with success/error feedback)
- footer: multi-column flex layout with brand block + 3 secondary link columns (Product, Company, Legal) + copyright

## DO / DONT
- do: default to `#000000` dark theme while shipping functional light-mode inversion; use CSS stagger animations instead of Framer Motion; guarantee working HLS or poster fallback
- dont: add any overlay/scrim on the HLS hero video, use raw inline SVGs/local icon files, or mix naming conventions
