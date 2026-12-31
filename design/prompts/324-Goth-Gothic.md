# THEME: Goth / Gothic
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1980s-present post-punk goth subculture, The Cure-era visuals; black-dominant, deep reds/purples, ornate Victorian/ecclesiastical motifs, crosses, roses; romantic, dark, dramatic, shadowed
- brand: 1 coherent fictional brand (e.g., gothic fashion atelier, dark-aesthetic music community, or occult-styled digital product); dramatic, romantic English copy; zero lorem ipsum

## TOKENS
- dark: default in `:root`; `--color-bg: #0a0508`; `--color-surface: #150c11`; `--color-surface-strong: #1f1218`; `--color-border: #4a1f2e`; `--color-text: #ece3e6`; `--color-text-muted: #b79aa5`; `--color-primary: #7a1128`; `--color-accent: #9c6b3f`; `--color-blood: #5c0e1f`; `--color-rose: #b83a52`; aliases: `--primary: var(--color-primary)`, `--secondary: var(--color-accent)`, `--bg-primary: var(--color-bg)`, `--bg-secondary: var(--color-surface)`, `--text-primary: var(--color-text)`, `--text-secondary: var(--color-text-muted)`, `--border-default: var(--color-border)`, `--text-success: #8fae8b`, `--text-error: #ff6b7a` (distinct from `--color-rose`), `--border-success: rgba(143,174,139,0.6)`, `--border-error: rgba(255,107,122,0.6)`; `--bg-image: radial-gradient(90% 60% at 50% -10%, #1f0c14 0%, #0a0508 60%)`; `--border-filigree: 1px solid var(--color-border)`; `--hairline-gradient: linear-gradient(90deg, transparent, var(--color-accent) 50%, transparent)`
- light: mandatory "daylight goth" via `html.light` + `@media (prefers-color-scheme: light)` + `localStorage` (`"theme"`): `--color-bg: #efe6ea`; `--color-surface: #f6eff1`; `--color-surface-strong: #fefefe` (never `#ffffff`); `--color-border: #a98a96`; `--color-text: #1f1218`; `--color-text-muted: #6b5560`; keep `--color-primary` & `--color-blood`; darken `--color-accent: #7a5330` and `--color-rose: #9c2c42`; light radial `--bg-image`; lighter shadows (`rgba(31,18,24,0.12)`); verify `>= 4.5:1` on muted/rose/accent text
- shape: `--radius-sm: 2px`, `--radius-md: 4px`, `--radius-lg: 6px`, `--radius-pill: 999px`; `--shadow-sm: 0 2px 8px rgba(0,0,0,0.6)`, `--shadow-md: 0 6px 20px rgba(0,0,0,0.7)`, `--shadow-lg: 0 14px 40px rgba(0,0,0,0.8)`, `--shadow-ecclesiastic: inset 0 0 0 1px rgba(156,107,63,0.35)`; `--space-1: 4px`, `--space-2: 8px`, `--space-3: 12px`, `--space-4: 16px`, `--space-6: 24px`, `--space-8: 32px`, `--space-12: 48px`, `--space-16: 64px`, `--space-24: 96px`, `--spacing-gap: var(--space-4)`; `--z-nav: 100`, `--z-dropdown: 200`, `--z-modal: 300`, `--z-toast: 400`
- motion: `--transition-fast: 150ms`, `--transition-normal: 250ms`, `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; global `@media (prefers-reduced-motion: reduce)` block (all components, not `.btn`-only)

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'UnifrakturCook', 'Pirata One', 'Cinzel Decorative', serif` (UnifrakturCook 700, Pirata One, Cinzel Decorative; headings/hero only, never body); `--font-sans: 'Cormorant Garamond', 'EB Garamond', Georgia, serif` (400/500/600/700 + italics); `--font-mono: 'Courier Prime', ui-monospace, monospace` (400/700 for eyebrows, step numerals, prices)
- scale: `--text-xs: 0.75rem`, `--text-sm: 0.875rem`, `--text-base: 1rem`, `--text-lg: 1.125rem`, `--text-xl: 1.375rem`, `--text-2xl: 1.75rem`, `--text-3xl: 2.25rem`, `--text-4xl: 3rem`, `--text-5xl: 4rem`; fluid `clamp()` headings; `scroll-margin-top` on anchored sections
- icons: Google Material Symbols only (`dark_mode`, `light_mode`, `menu`, `close`, `expand_more`, `check`, `format_quote`, `local_florist`, `favorite`, `church`, `arrow_forward`, `mail`, `send`); crosses/filigree/rose dividers via CSS pseudo-elements, `--hairline-gradient`, and Material Symbols (zero SVG/images)

## COMPONENT OVERRIDES
- css_arch: custom CSS component system + strict BEM (`.btn`, `.btn--primary`, `.card__title`, `.nav__link`, `.modal__backdrop`); `border-image` ignores `border-radius`, so rounded elements needing the rose-gold hairline top rule MUST render it via `::before` with `--hairline-gradient`
- btn: `font: 600 var(--text-base)/1 var(--font-sans)`, `letter-spacing: .03em`, `--color-surface-strong` bg, `--border-filigree`, `--shadow-sm`, `--radius-md`; hover `translateY(-1px)` + `--shadow-md`; active `scale(0.97)` (replaces baseline `translateY(0)`); focus-visible `2px solid var(--color-accent)` offset 2px; `.btn--primary` (`linear-gradient(180deg, var(--color-primary), var(--color-blood))`, `--color-rose` border, `#f4e6ea` text); `.btn--ghost` (transparent, accent text, filigree border); `.btn--danger` (blood-dominant, distinct in both themes)
- card: `--color-surface` bg, `--border-filigree`, `::before` `--hairline-gradient` top rule, `--radius-lg`, `--shadow-md` + `--shadow-ecclesiastic` inset; hover `translateY(-2px)` + `--shadow-lg`; focus-within rose border; `.card--featured` distinct rose/blood border + `.badge` ("Most Chosen") + elevated shadow in both themes; `.card--skeleton`; `.card--empty`; card grids `flex: 1 1 300px`
- other: `.input` (`--color-surface-strong`, `--border-filigree`, `border-bottom: 2px solid var(--color-accent)`, `--radius-sm`; focus `--color-rose` + `0 0 0 3px rgba(184,58,82,0.25)`); `.badge` (`--radius-pill`, `--color-surface-strong`, `1px solid var(--color-accent)`, `--color-accent`); `.nav` (`--z-nav`, filigree bottom border, `--hairline-gradient` top rule); FAQ `<details>`/`<summary>` (`expand_more` rotating on `[open]`, filigree borders, hairline dividers)

## SECTIONS
- header: sticky `.nav` with display wordmark, anchor links, `dark_mode`/`light_mode` toggle, `.btn--primary`; mobile `menu`/`close` dropdown at `--z-dropdown`
- hero: near-full-viewport band with `--bg-image`; mono uppercase `.badge` eyebrow; blackletter `h1` (`--font-display`); serif subheadline; `.btn--primary` + `.btn--ghost`; `--hairline-gradient` divider; optional CSS-only rose/cross ornament
- features: display heading + short intro; 3 `.card`s in wrapping flex row; Material Symbol in ornate filigree frame, title, 2-3 line copy
- how_it_works: 3 steps with Courier Prime mono numerals `01 / 02 / 03`, connecting `--hairline-gradient` line (horizontal desktop, vertical mobile), icon, title, copy
- testimonials: 3 quote `.card`s with `format_quote`, italic serif quote, muted attribution
- pricing: 3 tiers; middle `.card--featured` + `.badge` ("Most Chosen"); display name, mono price, `check` list, CTA (`.btn--primary` featured, `.btn--ghost` others)
- faq: 5-6 real Q&As accordion (`<details>`/`<summary>` preferred)
- cta: full-width band with blood/primary gradient (or `--color-surface-strong` + `--shadow-ecclesiastic`), blackletter headline, email `.input-group` (loading -> success + `aria-live`)
- footer: surface bg + hairline top rule; wordmark + 1-line tagline, 2-3 link groups (legal group triggers Privacy modal), Material Symbol social icons, copyright; real in-page anchors
- extra: accessible `.modal` / `.modal__backdrop` (`.card` panel at `--z-modal`, focus trap, 44px `close` button, `Esc` + backdrop close, body scroll lock) triggered by footer link (e.g., "Privacy")

## DO / DONT
- do: replace `border-image` with `::before` `--hairline-gradient` on rounded cards/elements; keep `prefers-reduced-motion` global; validate WCAG AA (`>= 4.5:1`) on muted, rose, and accent text in both dark and daylight-goth modes
- dont: apply `border-image` on rounded borders; set UnifrakturCook/blackletter on body text; use SVGs/images for crosses, roses, or filigree; use `#ffffff` in light mode (`#fefefe` max)
