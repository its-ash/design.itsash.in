# THEME: Silkpunk
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: East-Asian retrofuturism (Ken Liu's *The Grace of Kings* lineage, 2015-present): bamboo, silk, washi paper, lacquer, bio-mechanical kites/airships, classical Asian motifs, nature-integrated tech.
- brand: coherent fictional kite/airship engineering workflow-automation platform (e.g., "Silkwind"); real English marketing copy (vocabulary: *unfurl, chart the winds, bamboo frame, lacquer finish, ride the current*); all ARIA/comments in English.

## TOKENS
- light: (default): include canonical Silkpunk `:root` block verbatim (`--color-bg` / `--bg-primary: #f3ead9` warm paper, never `#ffffff`, `#fefefe` only if near-white needed; `--color-surface`, `--color-surface-strong`, `--color-border`, `--color-text`, `--color-text-muted`, `--color-primary`, `--color-accent`, `--color-lacquer`, `--lacquer-bar`, `--silk-sheen`); aliases `--bg-secondary: var(--color-surface)`, `--text-primary: var(--color-text)`, `--text-secondary: var(--color-text-muted)`, `--primary: var(--color-primary)`, `--secondary: var(--color-accent)`, `--border-default: var(--color-border)`; feedback `--text-success: #3d6b52`, `--text-error: #a3282c`, `--border-success: #4f7a67`, `--border-error: #a3282c`.
- dark: (`@media (prefers-color-scheme: dark)` on `:root:not(.light)` & `.dark` on `<html>`): `--color-bg: #191410`; `--color-surface: #221c15`; `--color-surface-strong: #2d251b`; `--color-border: #4a3e2c`; `--color-text: #f3ead9`; `--color-text-muted: #c2b394`; `--color-primary: #d05a54`; `--color-accent: #8fbfa6`; `--color-lacquer: #c44b42`; `--text-success: #9cc9ac`; `--text-error: #e8837c`; `--border-success: #8fbfa6`; `--border-error: #e8837c`; diagonal `--silk-sheen` white overlay alpha reduced to `0.04-0.08`. Persist `localStorage` key `silkpunk-theme` (`"light"`/`"dark"`).
- shape: asymmetric brush-stroke corner radii (`--radius-lg: 32px 8px 32px 8px`, never uniform rounding); signature lacquer-red vertical bar (`--lacquer-bar`) on leading edge of nav, every card, every button, every input; diagonal `--silk-sheen` gradient over surfaces; `--spacing-gap: var(--space-4)`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`.
- motion: `--transition-fast: 150ms var(--ease-standard)`, `--transition-normal: 300ms var(--ease-standard)`; disable every transform, shimmer, and accordion animation under `prefers-reduced-motion`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts (`preconnect`) `Noto Serif SC` (600, 700 -> `--font-display`) and `Noto Sans SC` (400, 500, 700 -> `--font-sans`).
- scale: single `<h1>` in `--font-display` (`--text-4xl`/`--text-5xl`); quotes, step numbers, and pricing figures in `--font-display`.
- icons: Google Material Symbols (Rounded variant preferred); valid glyphs `air`, `sailing`, `explore`, `precision_manufacturing`, `check`, `star`, `expand_more`, `menu`, `close`, `dark_mode`, `light_mode`, `send` (paper plane / kite motif), `error`, `check_circle`, `progress_activity`.

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--danger` (distinct both modes); leading-edge `--lacquer-bar`; hover brush-stroke nudge `translateX(2px)` + `--shadow-md`; `:focus-visible` 2px accent outline + 2px offset; active `scale(0.97)`; `.btn--loading` rotating `progress_activity` or CSS border spinner.
- card: `.card` with leading-edge `--lacquer-bar`, `--silk-sheen`, asymmetric `--radius-lg`; hover `translateY(-2px)` + `--shadow-md` -> `--shadow-lg`; `:focus-within` border shifts to accent; `.skeleton` shimmer (`--radius-lg`) + `.empty-state` pattern defined in CSS.
- other: `.input` with leading-edge `--lacquer-bar`, accent focus ring, `.input--valid` (`check_circle`), `.input--invalid` (`--border-error`, `error` icon, `.form__feedback` `role="status"` `aria-live="polite"`); `.badge`; pure custom CSS design system preferred (Tailwind only via `@layer`/`@apply` mapped to tokens); BEM everywhere; optional demo/plan-confirmation modal (`role="dialog"`, `aria-modal="true"`, `close` icon) at `--z-modal`.

## SECTIONS
- header: sticky `.nav` (`--lacquer-bar` + `--silk-sheen`), wordmark + Material Symbol, nav links, primary CTA, theme toggle (`dark_mode`/`light_mode`), mobile `menu` dropdown at `--z-dropdown`.
- hero: `--bg-primary` + `--silk-sheen` wash; `.badge` eyebrow ("Now unfurling"), `<h1>` (`--font-display`, `--text-4xl`/`--text-5xl`), subhead, dual CTAs (`.btn--primary` + `.btn`), CSS-only decorative kite/airship motif (layered gradients, silk-sheen, borders, oversized translucent Material Symbol), 3-stat trust strip.
- features: 3 `.card`s (`flex: 1 1 280px`), Material Symbol in circular lacquer/jade badge, `<h3>`, description (wind-powered automation, bamboo-modular pipelines, lacquer-grade reliability).
- how_it_works: 3 steps connected by flowing CSS gradient-border/pseudo-element line (horizontal desktop, vertical column mobile), `--font-display` number, Material Symbol, `<h3>`, copy.
- testimonials: 3 quote cards (`<blockquote>`/`<figure>`), quote in `--font-display`, 5 `star` symbols (`aria-label="Rated 5 out of 5 stars"`), initial-monogram circular avatar badge, name, role.
- pricing: 3 tiers (e.g., Paper / Bamboo / Lacquer); middle tier highlighted with `.badge` "Most popular", stronger lacquer bar, `--shadow-lg`, desktop `scale(1.02)`; `--font-display` price, `check` feature list, CTA (`.btn--primary` on middle tier, loading -> success feedback on click).
- faq: 5-6 items (`<h3>` > `<button class="faq-item__toggle">`, `role="region"` panel animated via CSS `grid-template-rows: 0fr -> 1fr`, rotating `expand_more` 180deg).
- cta: full-width `--color-lacquer` band with `--silk-sheen` overlay, light text tokens, `<h2>`, short copy, email-capture form (`.form-group`, loading -> `check_circle` success / error in `aria-live`).
- footer: `--color-surface-strong` bg, multi-column flex layout (Product, Company, Resources, Legal), brand recap, dynamic copyright year.

## DO / DONT
- do: repeat leading-edge `--lacquer-bar`, `--silk-sheen`, and asymmetric `--radius-lg` (`32px 8px 32px 8px`); open `style.css` with canonical Silkpunk `:root` block; validate light & dark mode contrast (>=4.5:1 normal, >=3:1 large) as mandatory QA gate.
- dont: use uniform rounding on cards/large containers; use `#ffffff`, inline SVGs, local icon/font files, external images, inline `<script>` blocks, or non-English copy.
