# THEME: Studio
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s high-voltage electric design-studio site; near-black canvas with electric yellow as BOTH foreground type and accent; Barlow 900 uppercase display type; loud high-contrast micro-interactions; glow accents; periodic reversals to yellow-paper sections for voltage rhythm
- brand: Fictional design studio (e.g., "VOLTAGE®"); type-driven (zero photography/images anywhere; initial-monogram CSS circles for avatars); realistic English design-studio copy, no lorem ipsum

## TOKENS
- dark: default `:root`: `--primary: #f5d200`; `--secondary: #242422`; `--accent: #f5d200`; `--bg-primary: #1c1c1c`; `--bg-secondary: #242422`; `--bg-inverted: #f5d200`; `--text-on-inverted: #1c1c1c`; `--text-primary: #f5d200`; `--text-secondary: #b8b7ab`; `--text-success: #4ade80`; `--text-error: #ff6b6b`; `--border-default: #3a3a36`; `--border-success: #4ade80`; `--border-error: #ff6b6b`; `--focus-ring: #f5d200`; `--shadow-glow: 0 0 24px rgba(245, 210, 0, 0.35)`
- light: `.paper` yellow-paper reversal (`localStorage` key `studio-theme`, honors `prefers-color-scheme`, default dark): `--bg-primary: #f5d200`; `--bg-secondary: #1c1c1c`; `--bg-inverted: #1c1c1c`; `--text-on-inverted: #f5d200`; `--text-primary: #1c1c1c`; `--text-secondary: #45412c`; `--text-success: #166534`; `--text-error: #b91c1c`; `--border-default: rgba(28, 28, 28, 0.35)`; `--border-success: #166534`; `--border-error: #b91c1c`; `--focus-ring: #1c1c1c`; `--shadow-glow: 0 0 24px rgba(28, 28, 28, 0.25)`
- shape: `--radius-sm: 0.125rem`; `--radius-md: 0.25rem`; `--radius-lg: 0.5rem` (sharp, loud); `--shadow-sm: 0 2px 8px rgba(0, 0, 0, 0.4)`; `--shadow-md: 0 8px 24px rgba(0, 0, 0, 0.5)`; `--spacing-gap: 1rem`; `--z-dropdown: 1000`; `--z-modal: 1100`; `--z-toast: 1200`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; wrap motion in `@media (prefers-reduced-motion: no-preference)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-base: 'Barlow', sans-serif` (weights 500, 700, 900)
- scale: display Barlow 900 uppercase, tight leading `0.95-1.05`; hero `clamp(3rem, 6vw, 6rem)`; section `h2` `clamp(2rem, 5vw, 5rem)`; body Barlow 500 sentence case `1-1.125rem`, `line-height: 1.6`
- icons: Google Material Symbols Outlined; `bolt`, `check`, `check_circle`, `close`, `arrow_forward`, `format_quote`, `dark_mode`, `light_mode`, `menu`, `mail`, `alternate_email`, `error`, `expand_more`, `palette`, `animation`, `devices`, `public`

## COMPONENT OVERRIDES
- btn: uppercase Barlow 700, `--radius-md`; `.btn--primary` accent fill + `--text-on-inverted`; `.btn--ghost` 1px accent border + accent text; `.btn--danger` distinct red in both themes; hover bold color shift (primary inverts to outline, ghost fills) + glow/brightness in 150ms; focus `3px solid var(--focus-ring)`
- card: `.card` `--bg-secondary`, `1px solid var(--border-default)`, `--radius-md`; hover `translateY(-2px)` + `--shadow-glow` (150ms); `:focus-within` border in `--accent`; no skeleton/empty states
- other: Flexbox only (multi-card rows use `flex-wrap` + `flex-basis`, no CSS Grid); Tailwind Play CDN for layout utilities only (no `dark:` variants, no color utilities, no inline tailwind config) + BEM; FAQ via native `<details>`/`<summary>` (`h3` inside `summary`, uppercase Barlow 700, `expand_more` 180deg); no modal; optional IntersectionObserver reveal

## SECTIONS
- header: sticky (`--z-dropdown`); Barlow 900 uppercase wordmark ("VOLTAGE®"); nav (Services, Process, Pricing, FAQ); theme toggle containing both `dark_mode` & `light_mode` icons (CSS-toggled); mobile `menu`/`close` panel
- hero: dark, full-viewport `min-height`; eyebrow; `h1` `clamp(3rem, 6vw, 6rem)` in `--text-primary` ("WE MAKE BRANDS LOUD."); 1-sentence `--text-secondary` subhead; `.btn--primary` "Start a project" (`arrow_forward`) + `.btn--ghost` "See our work"; subtle yellow radial glow behind type
- extra: marquee band (`--bg-inverted` strip), infinite CSS-keyframe ticker of uppercase keywords ("BRANDING", "MOTION", "WEB", "ART DIRECTION", "TYPE") separated by `bolt` icons; duplicate track with `aria-hidden="true"`; `overflow: hidden`; static under reduced motion
- features: dark, eyebrow `01 - SERVICES` + `h2`; 3 `.card`s (1->3 cols `>= 1024px`) with `palette`/`devices`/`animation` icons, uppercase `h3` (Brand Systems, Digital Products, Motion & Interaction), copy, text link with `arrow_forward`
- how_it_works: `.section--paper` reversal (`02 - PROCESS`); 3 steps with oversized Barlow 900 numerals (`01`, `02`, `03`), uppercase titles (Brief it, Build it, Launch it), short copy; auto-flips with theme
- testimonials: dark, `03 - WORD ON THE STREET`; 3 quote `.card`s with `format_quote`, 1-2 sentence quote, CSS monogram avatar circle, name + role/company
- pricing: dark, `04 - PRICING`; 3 tiers (Spark, Studio, Scale) with per-project price, 4-5 `check` lines, CTA; middle `.card--featured` has 2px accent border + `--shadow-glow`, elevation, `.badge` "MOST POPULAR" (accent fill, `--text-on-inverted`), `.btn--primary` (others `.btn--ghost`)
- faq: dark, `05 - FAQ`; 5-6 `<details>` Q&As (timelines, pricing model, revisions, handoff files, process)
- cta: `.section--paper` reversal; giant uppercase headline ("READY TO GET LOUD?") + `.input-group` email capture (validate -> ~1.2s `.btn--loading` -> `.btn--success` "We'll be in touch." -> ~4s reset)
- footer: dark `--bg-secondary`; logo + tagline; columns (Studio: Work, About, Careers, Contact; Legal: Privacy, Terms); generic Material Symbol contact/social links (`mail`, `alternate_email`, `public` with `aria-label`); copyright

## DO / DONT
- do: alternate dark and paper sections; prefix every `h2` with numbered eyebrow (`01`, `02`...); use `#fefefe` only if near-white needed
- dont: never use `#ffffff`, CSS Grid, photography/images, brand logo icons, inline SVGs, skeleton loaders, modals, or uppercase body paragraphs
