# THEME: Monastic Minimalism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: contemporary digital monastic architecture; quiet limestone surfaces, ink-dark type, single oxidized-metal accent, deep whitespace, measured vertical rhythm, structure-only decoration via hairline rules and recessed planes; quiet, declarative English editorial voice
- brand: coherent fictional calm writing/reflection product (e.g., "Stillpoint"); author real on-brand copy for every section; no lorem ipsum

## TOKENS
- light: `--color-bg:#e9e6de` (limestone); `--color-surface:#f6f4ee`; `--color-surface-2:#d8d3c8`; `--color-text:#292822` (ink); `--color-text-muted:#6b685f` (darken to `~#5f5c53` preserving hue if <4.5:1 on `--color-bg`); `--color-primary:#515c4d` (sage); `--color-accent:#8f3e32` (oxidized metal, ONLY accent); `--color-stone:#b9b3a7`; `--shadow-recessed:inset 0 1px 2px rgba(41,40,34,.16)`; `--shadow-quiet:0 8px 20px rgba(41,40,34,.08)`; `--rule:linear-gradient(90deg,transparent,#b9b3a7,transparent)`; aliases `--primary:var(--color-primary)`, `--secondary:var(--color-stone)`, `--bg-primary:var(--color-bg)`, `--bg-secondary:var(--color-surface)`, `--text-primary:var(--color-text)`, `--text-secondary:var(--color-text-muted)`, `--text-success`/`--border-success:#515c4d`, `--text-error`/`--border-error:#8f3e32`, `--border-default:var(--color-stone)`, `--shadow-sm:var(--shadow-recessed)`, `--shadow-md:var(--shadow-quiet)`
- dark: mandatory under `@media (prefers-color-scheme:dark)` and `html.dark`; `--color-bg:#171611`; `--color-surface:#1f1e18`; `--color-surface-2:#2a2921`; `--color-text:#ece8dd`; `--color-text-muted:#a6a192`; `--color-primary:#93a98c`; `--color-accent:#cf7a6b`; `--color-stone:#45433a`; `--shadow-recessed:inset 0 1px 2px rgba(0,0,0,.45)`; `--shadow-quiet:0 8px 20px rgba(0,0,0,.35)`; `--rule:linear-gradient(90deg,transparent,#45433a,transparent)`; `--text-success`/`--border-success:#93a98c`; `--text-error`/`--border-error:#cf7a6b`
- shape: `--radius-sm:0`; `--radius-md:2px`; `--radius-lg:4px`; `--radius-pill:999px` (`.badge` only); `--space-1`..`--space-24` (`4/8/12/16/24/32/48/64/96px`); `--spacing-gap:var(--space-6)`; `.wrap` `max-width:780px`, `gap:var(--space-12)`; section padding `--space-24` desktop / `--space-12` mobile; `.row` collapses to column `<=620px`; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`
- motion: `--ease-standard:cubic-bezier(.4,0,.2,1)`; `--transition-fast:150ms`; `--transition-normal:300ms`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` (overrides system stack); `--font-display:'Cormorant Garamond'` (500,600,700 + italic); `--font-sans`/`--font-base:'Inter'` (400,500,700); `--font-mono:'IBM Plex Mono'` (400)
- scale: `--text-xs` (`0.75rem`)..`--text-5xl` (`4rem`); `<h1>` `--text-5xl` with `clamp()` for mobile; `--text-3xl` pricing; `--text-xl` italic testimonials; `--text-sm` attributions
- icons: Google Material Symbols (Outlined) via `<link>` only; `dark_mode`/`light_mode` (theme toggle), `check` (pricing list), `expand_more` (FAQ chevron)

## COMPONENT OVERRIDES
- btn: `.btn` (`44x44px` min); hover shifts background to `--color-accent` with `--color-text` (ink) + pointer; active `scale(.97)`; focus `3px` accent outline with offset; `.btn--primary` uses primary styling
- card: `.card` uses `--bg-secondary`, `1px` `--color-stone` border + `2px` `--color-primary` top border, `--shadow-quiet`; hover `translateY(-2px)` + deeper shadow; `:focus-within` shifts border to primary/accent
- other: `.nav` sticky translucent `--color-surface` + `backdrop-filter:blur(8px)`, `1px` stone bottom border, `z-index:var(--z-dropdown)`; `.badge` `--radius-pill` with accent border + accent text; `.grid` `repeat(auto-fit,minmax(220px,1fr))`; `.input`, `.step`, `.tier`, `.faq-item` BEM primitives

## SECTIONS
- header: sticky `.nav`; `--font-display` wordmark; muted anchor links (`Features`, `Method`, `Pricing`, `FAQ`, hover -> ink); icon-only theme toggle (`dark_mode`/`light_mode`, `aria-pressed`, `aria-label="Toggle dark mode"`)
- hero: `.wrap`-contained, deep vertical padding; accent-bordered `.badge`; `<h1>` `--font-display` `--text-5xl` (`clamp()`); muted sub-paragraph; `.btn--primary` CTA + quiet text-link secondary; optional hairline `--rule` closing section
- features: 3 `.card`s in `.grid`; each has recessed icon square (`--color-surface-2` + `--shadow-recessed`) + Material Symbol, `--font-display` `<h3>`, muted `<p>`
- how_it_works: 3 steps in `<ol>`; recessed `.step` panel with oversized ordinal (`01`, `02`, `03`) in `--font-display` `--color-stone`, step title, muted copy; hairline `--rule` between steps; flex column on mobile
- testimonials: 2-3 `<figure><blockquote><figcaption>`; `1px` stone top rule; quote in `--font-display` italic `--text-xl`; muted `--text-sm` attribution
- pricing: 3 `.card.tier`s; middle tier emphasized (`2px` accent top border + `.badge` + `.btn--primary`); price in `--font-display` `--text-3xl`; feature list with primary `check` icons; one `.btn` per tier
- faq: 4-6 native `<details>/<summary>` `.faq-item`s; flex row summary (`justify-content:space-between`) with `expand_more` rotating `180deg` on open; CSS transition honoring reduced motion
- cta: centered; `--font-display` headline; email-capture form with visible `<label>`, `.input`, `.btn--primary` submit, dedicated inline error container, `aria-live="polite"` status
- footer: `1px` stone top rule; secondary text links (`About`, `Contact`, `Privacy`, `Terms`) with visible focus; small print in `--text-secondary`

## DO / DONT
- do: keep `--color-accent` to ~1 accent moment per viewport (badge, emphasized word, middle pricing tier, focus rings); verify AA contrast in both themes (darken `--color-text-muted` to `~#5f5c53` if needed); honor `--space-24`/`--space-12` rhythm
- dont: no photography, illustrations, gradients beyond hairline `--rule`, or ornament; no `#ffffff` (use `#fefefe` if near-white needed); no radii >4px except `.badge` (`--radius-pill`); no inline SVGs or non-Material-Symbols icons
