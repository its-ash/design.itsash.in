# THEME: Sanity Neon Structured
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 nocturnal Structured Content CMS aesthetic (Sanity-inspired); pure achromatic gray scale with zero color undertone, `#0b0b0b` canvas, coral-red CTA signals, electric blue universal hover, display-p3 neon green success
- brand: invented short product name (e.g. "Strukt") kept consistent; realistic English structured-content CMS copy (schemas, real-time editing, content APIs, versioning, collaboration)

## TOKENS
- dark: dark-only canonical experience mirrored in `:root`, `@media (prefers-color-scheme: dark)`, and `html.dark` (no toggle rendered): `--bg-primary: #0b0b0b`; `--bg-secondary: #151515`; `--bg-tertiary: #212121`; `--text-primary: #fefefe` (~19:1 on `#0b0b0b`); `--text-secondary: #b9b9b9` (Silver, ~10:1); `--text-muted: #797979` (~4.5:1, large/bold or decorative metadata only); `--primary: #f36458` (Coral CTA/error; `#0b0b0b` text on coral = ~6.4:1); `--secondary: #0052ef` (Electric Blue universal hover; `#fefefe` on blue = ~6:1); `--text-success` / `--border-success`: `#3dffa8` sRGB fallback + `@supports (color: color(display-p3 0 1 0))` override to `color(display-p3 0.25 1 0.55)` neon green; `--text-error: #f36458`; `--border-default: #212121`; `--border-strong: #353535`; `--border-error: #f36458`; inset lines `#0b0b0b` on raised surfaces; `::selection` bg `#f36458` + `#0b0b0b` text
- light: Not Recommended; build ships dark-only without a toggle (all colors via variables so light theme requires zero markup changes)
- shape: `--radius-sm: 6px`; `--radius-md: 6px` (cards/inputs/secondary buttons); `--radius-lg: 12px` (large panels); `--radius-pill: 99999px` (primary buttons only); `--shadow-sm`, `--shadow-md` (deep black e.g. `0 8px 24px rgba(0,0,0,0.45)`); `--spacing-gap` + spacing scale; `--z-dropdown: 100`; `--z-modal: 1000`; `--z-toast: 2000`; max-width ~1200px container
- motion: `--transition-fast: 120ms`; `--transition-normal: 240ms`; `--ease-standard: cubic-bezier(0.22, 1, 0.36, 1)`; optional `IntersectionObserver` scroll-reveal; `prefers-reduced-motion: reduce` collapses transitions/animations to near-zero and removes transforms

## TYPOGRAPHY & ICONS
- fonts: `--font-display`: `Waldenburg` (400-700); `--font-base`: `IBM Plex Sans` (400/500/600); `--font-mono`: `IBM Plex Mono` (400/500) in one Google Fonts `<link>` (`preconnect`); `system-ui` allowed only as final fallback, never primary
- scale: `--tracking-display: -0.04em` (-4.48px at 112px, proportional at smaller sizes without glyph collision); hero `h1` `clamp(2.75rem, 8vw, 7rem)` up to 112px; IBM Plex Mono strictly for technical labels (small, uppercase, `letter-spacing: ~0.08em`)
- icons: Google Material Symbols (Rounded) via the same Google Fonts `<link>` (`menu`, `account_tree`, `bolt`, `sync`, `check`, `expand_more`, `progress`)

## COMPONENT OVERRIDES
- btn: `.btn--primary` `--radius-pill` (`99999px`), `--primary` coral fill + `#0b0b0b` semibold text; `.btn--secondary` `--radius-sm` (6px), `1px solid var(--border-strong)`, transparent + `--text-primary`; universal `#0052ef` hover law (primary -> `--secondary` + `#fefefe` text; secondary -> `--secondary` border + `rgba(0,82,239,0.12)` tint + `#fefefe`; every link/summary/icon/nav incorporates `#0052ef` on hover with >=4.5:1 contrast); `:focus-visible` 2px `--secondary` (or `#fefefe`) outline + 3px offset; `.btn--loading` rotating `progress` icon; `.btn--success` neon green + `#0b0b0b`; `.btn--error` coral + `#0b0b0b`; `.btn-danger` coral outline if needed
- card: `align-items: flex-start` (row containers use `align-items: stretch`); `--bg-secondary`, `1px` `--border-default`, `--radius-md` (6px), `--shadow-sm`; hover `--border-strong` + `translateY(-2px)` + `--shadow-md`, contained links/icons shift electric blue; `:focus-within` border -> `--secondary`; `.skeleton` achromatic shimmer
- other: clean custom CSS in `style.css` organized with `@layer` (tokens -> base -> components -> utilities), pure BEM (no CSS framework); `<details>`/`<summary>` FAQ with `1px #212121` dividers, electric-blue summary hover, rotating `expand_more` icon, CSS-only open/close transition; `.input-group` mono uppercase label, electric blue focus ring, `.is-valid` neon green + check, `.is-invalid` coral + error icon, ~800ms `.btn--loading` -> `aria-live="polite"` feedback

## SECTIONS
- header: sticky `#0b0b0b` + `#212121` bottom border; Waldenburg tight-tracked wordmark with coral punctuation accent; anchor nav; primary coral pill "Get started"; mobile `menu` disclosure panel (`aria-expanded`, `aria-controls`, `z-index: var(--z-dropdown)`); no theme toggle
- hero: mono eyebrow (`[ STRUCTURED CONTENT CMS ]`); Waldenburg `h1` up to 112px `-0.04em`; `--text-secondary` subheadline; dual CTAs (coral pill + outline secondary); CSS-only "schema preview" panel (`--bg-secondary`, mono field rows: type, title, slug, array, dark border ladder `#0b0b0b`/`#212121`/`#353535`, neon green "validated" status dot, no images); optional achromatic CSS-gradient grid backdrop
- features: section header = mono index (`01 - Features`) + `h2`; 3 equal-height cards (`account_tree`, `bolt`, `sync`), `h3`, description, mono micro-label (structured schemas, real-time collaboration, flexible content APIs)
- how_it_works: 3 steps with oversized IBM Plex Mono `01`/`02`/`03` connected by `1px #212121` rules, title, short text (vertical on mobile)
- testimonials: 3 cards with quote, author name, mono role, initials avatar inside `1px #353535` circle (no images)
- pricing: 3 tiers (`Free` / `Pro` / `Scale`); `Pro` highlighted with `1px` coral border, mono `MOST POPULAR` tag, subtle elevation, coral pill CTA (secondary outline on others); Waldenburg prices + mono `/ month` labels; neon green `check` icons
- faq: 5-6 native `<details>`/`<summary>` rows separated by `1px #212121` rules; electric-blue hover; rotating `expand_more`
- cta: full-width `--bg-tertiary` panel with coral top border; tight-tracked display headline; email `.input-group` + primary pill submit; secondary "Talk to sales" link
- footer: `#212121` top border; flex columns collapsing on mobile; brand + tagline; `Product`, `Resources`, `Company`, `Legal` Silver links with electric-blue underline hover; Material Symbol social icons (`aria-label`); mono microcopy (`© 2025 - All rights reserved`)

## DO / DONT
- do: enforce signal discipline (neon green ONLY for success semantics: validation, pricing checks, status dot, feedback; coral ONLY for CTAs, errors, `MOST POPULAR`, selection, header punctuation accent; electric blue ONLY for hover/interactive/focus signal); maintain achromatic gray scale `#0b0b0b` -> `#151515` -> `#212121` -> `#353535` with zero color undertone
- dont: render a light/dark theme toggle, use neon green as decoration, use `#ffffff` instead of `#fefefe`, use `system-ui` as primary font, or add a CSS framework
