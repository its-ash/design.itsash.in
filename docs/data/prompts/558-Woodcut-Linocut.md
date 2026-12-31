# THEME: Woodcut / Linocut
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: relief printmaking (Albrecht Durer woodcuts, WPA-era relief posters, contemporary linocut protest posters); bold hand-carved black outlines on every shape, visible gouge/cut-stroke hatch texture instead of flat fills, strict black/cream + single red spot palette, hard offset print shadows
- brand: English copy with workshop, craft, and printmaking metaphors; zero lorem ipsum

## TOKENS
- light: `--bg-primary: #f2e8d3`; `--bg-secondary: #f8f1e0`; `--bg-tertiary: #e9dcbc`; `--text-primary: #1c1712`; `--text-secondary: #5a4a35`; `--primary: #1c1712`; `--accent: #a4271f` (single spot color, never add a second); `--border-default: #241d16` (`--carve-line`); `--text-success` / `--text-error` derived from `--accent` family (no new hues); `#fefefe` max near-white (never `#ffffff`)
- dark: `@media (prefers-color-scheme: dark)` + `.dark` (`localStorage` persisted); inked-block mood: `--bg-primary: #1c1712`; `--bg-secondary: #241d16`; `--bg-tertiary: #2e261d`; `--text-primary: #f2e8d3`; `--text-secondary: #cbb894`; `--accent: #d4453a`; `--border-default: #f2e8d3`; lightened `--gouge-texture` strokes `rgba(242,232,211,0.10)`; cream-offset shadow `6px 6px 0 rgba(242,232,211,0.9)`
- shape: `--radius-sm: 0px; --radius-md: 2px; --radius-lg: 4px; --radius-pill: 999px` (carved blocks stay nearly square, max 4px on boxes); `--shadow-sm: 3px 3px 0 rgba(28,23,18,0.9)`; `--shadow-md: 6px 6px 0 rgba(28,23,18,0.9)` (never soft/blurred); `--ink-border: 3px solid #1c1712`; `--gouge-texture: repeating-linear-gradient(35deg, rgba(28,23,18,0.10) 0px, rgba(28,23,18,0.10) 2px, transparent 2px, transparent 7px)`; `--spacing-gap`; `--z-dropdown: 10; --z-modal: 100; --z-toast: 200`
- motion: `--transition-fast: .15s; --transition-normal: .25s; --ease-standard: cubic-bezier(0.2, 0.8, 0.2, 1)`; `prefers-reduced-motion` disables transforms, shadow shifts, and shimmer

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-display`: `Bebas Neue` (hero title, section headings, tier names, oversized step numbers, decorative quote marks, FAQ questions; tight tracking, heavy weight; optional misregistered-print `text-shadow: 2px 2px 0 var(--accent)` on hero title); `--font-sans`: `Space Grotesk` (body/UI)
- scale: fluid sizing tested at 320px, 768px, 1024px, 1440px
- icons: Google Material Symbols only (`carpenter`, `print`, `content_cut`, `history_edu`, `handyman`, `menu`, `check`, `close`, `expand_more`, `error`); large heavy glyphs; zero inline SVGs, local icon files, or emoji as icons

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--loading`, `.btn--inverse` (cream bg, ink text, ink border, print shadow for Final CTA); `--ink-border`, `--gouge-texture` on primary; hover `translate(-2px,-2px)` + `--shadow-md`; `:focus-visible` `2px dashed var(--accent)` offset `3px`; active `translate(1px,1px)` + shrunk shadow; disabled `opacity: .4; box-shadow: none`
- card: `.card` with `--gouge-texture`, `--ink-border`, hard print shadow; hover `translateY(-2px)` + shadow shift; `:focus-within` border shifts to `--accent`; `.card--skeleton` shimmer class defined
- other: `.nav`, `.input` (print-shadow focus ring), `.badge` extended with BEM (`.hero__title`, `.pricing-card__feature-list`, `.faq__item`); `<details>`/`<summary>` FAQ with `180deg` rotating `expand_more` (no JS needed); optional "Contact us" modal with `role="dialog"` + `aria-modal="true"`

## SECTIONS
- header: sticky `.nav`, cream bg, `--ink-border` bottom border, Bebas Neue text logo, links, Material Symbol theme toggle, `.btn--primary` CTA; mobile `menu` toggles vertical flex column (`aria-expanded`)
- hero: full-width flex panel with `--gouge-texture`, `--ink-border` frame, hard print shadow; badge, oversized Bebas Neue `<h1>`, supporting paragraph, `.btn--primary` "Get Started" + `.btn` "Learn More", decorative framed block with large Material Symbol or CSS-composed carved shape (no external images)
- features: 3 `.card`s (flex row to column), large Material Symbol in bordered square, Bebas Neue title, body text
- how_it_works: 3 steps (`01`/`02`/`03` oversized Bebas Neue in `--accent`) connected by carved dashed CSS border line (hidden on mobile); icon, title, description
- testimonials: 3 `.card`s with oversized Bebas Neue `--accent` quote mark, quote text, CSS-only initials in bordered circle (no avatar images) + name/role
- pricing: 3 tiers; middle tier "Most Popular" `.badge` + thicker border or larger print shadow; Bebas Neue tier name, price, `check`/`close` Material Symbol feature list, CTA (top tier `.btn--primary`, others `.btn`)
- faq: `<details>`/`<summary>` with `--ink-border`, Bebas Neue questions, rotating `expand_more` icon; optional "Contact us" modal link
- cta: full-width `--accent` red panel, cream text, `--gouge-texture`, thick cream border, bold headline, one-line subcopy, `.btn--inverse`
- footer: ink-dark bg (light mode) with cream text, brand column, 2 secondary link columns, copyright + Material Symbol social links, accent-underline hover states

## DO / DONT
- do: apply `--gouge-texture` to filled areas instead of flat fills; enforce `--ink-border` on every shape, card, button, input, badge, and frame; derive `--text-success`/`--text-error` from `--accent` family; validate contrast in both modes
- dont: introduce any hue outside black/cream/single red spot; use soft blur shadows, non-gouge gradients, rounded corners >4px on content boxes, external images, or inline SVGs
