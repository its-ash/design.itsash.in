# THEME: Postmodern Graphic Design
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Postmodern Graphic Design (1970s-1990s: Wolfgang Weingart, April Greiman, David Carson, Emigre, MTV-era, Cranbrook); collage, layering, historical pastiche, irony, mixed type, texture, solid offset collage shadows; disciplined Flexbox beneath rotated aesthetic rebellion.
- brand: **"Overprint"** (design toolkit that breaks the grid); ironic, self-aware pastiche English voice ("the grid is dead", Magritte-style footnotes, mock-manifesto numbering); no lorem ipsum.

## TOKENS
- light: `--color-bg: #efe9df` (`--bg-primary`); `--color-surface: #ffffff` (`--bg-secondary`, retained from palette; other near-whites `#fefefe`); `--color-surface-strong: #fff2b8`; `--color-border: #17171a` (`--border-default`); `--color-text: #17171a` (`--text-primary`); `--color-text-muted: #514f52` (`--text-secondary`); `--color-primary: #e0247a` (`--primary`, darken `.btn--primary` bg e.g. `#c81e6a` if white text fails 4.5:1 AA); `--color-accent: #2b6df0` (`--secondary`); `--color-clash: #ffce00`; `--text-success: #1a7f37`; `--border-success: #1a7f37`; `--text-error: #b3261e`; `--border-error: #b3261e`; `--overprint-texture: repeating-linear-gradient(45deg, rgba(23,23,26,0.04) 0 2px, transparent 2px 6px)`.
- dark: `.dark` + `@media (prefers-color-scheme: dark)` on `:root:not(.light)`; `--color-bg: #17171a`; `--color-surface: #232328`; `--color-surface-strong: #3a3210`; `--color-border: #efe9df`; `--color-text: #efe9df`; `--color-text-muted: #a8a29a`; `--color-primary: #e0247a`; `--color-accent: #6b93f5`; `--color-clash: #ffce00`; `--text-success: #7ee29a`; `--border-success: #7ee29a`; `--text-error: #ff9d95`; `--border-error: #ff9d95`; `--overprint-texture: repeating-linear-gradient(45deg, rgba(239,233,223,0.05) 0 2px, transparent 2px 6px)`; set `color-scheme`.
- shape: `--radius-sm: 0px`; `--radius-md: 2px`; `--radius-lg: 999px 4px 999px 4px`; `--radius-pill: 999px`; solid offset shadows `--shadow-sm: 3px 3px 0 var(--color-primary)`, `--shadow-md: 6px 6px 0 var(--color-accent)`, `--shadow-lg: 9px 9px 0 var(--color-clash)`; `--collage-tilt: -1.2deg`; `--space-1`..`--space-24` (`4,8,12,16,24,32,48,64,96px`), `--spacing-gap: var(--space-4)`; `--z-dropdown: 1000`, `--z-modal: 1100`, `--z-toast: 1200`.
- motion: `--ease-standard: cubic-bezier(0.68, -0.55, 0.27, 1.55)`; `--transition-fast: 120ms var(--ease-standard)`; `--transition-normal: 240ms var(--ease-standard)`; `prefers-reduced-motion` globally disables tilts, rotations, ticker, and transitions.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-sans: 'Archivo', 'Helvetica Neue', Arial, sans-serif` (400/700/900); `--font-display: 'Gelasio', Georgia, 'Times New Roman', serif` (400/700 + italic); `--font-mono: 'Courier Prime', 'Courier New', ui-monospace, monospace` (400/700).
- scale: `--text-xs: 0.75rem`, `--text-sm: 0.875rem`, `--text-base: 1rem`, `--text-lg: 1.125rem`, `--text-xl: 1.375rem`, `--text-2xl: 1.75rem`, `--text-3xl: 2.25rem`, `--text-4xl: 3rem`, `--text-5xl: 4rem`; mixed-type headlines combine serif, heavy sans, and italic mono on one line with 1 `--color-primary` word and 1 clash offset (`text-shadow: 3px 3px 0 var(--color-clash)`).
- icons: Google Material Symbols (`material-symbols-rounded`) only (`dark_mode`/`light_mode`, `menu`, `format_quote`, `check`, `close`, `error`, `expand_more`).

## COMPONENT OVERRIDES
- btn: hover `rotate(var(--collage-tilt)) translate(-2px, -2px)` + `--shadow-md`; focus `2px dashed var(--color-primary)` outline offset 3px; active `transform: none; box-shadow: var(--shadow-sm)` (shadow-collapse); `.is-loading` `::after` ring or Material Symbol; `.is-success`/`.is-error` paired with `check`/`error` icon; `.btn-danger` uses `--text-error`/`--border-error`.
- card: `--color-surface` bg, 2px `--color-border`, `--shadow-md`, `--radius-md`, `rotate(-0.6deg)` with `:nth-child` alternating tilts (`-1deg` to `+0.8deg`); hover `translateY(-2px)` + `--shadow-lg`; focus-within border shifts to `--color-accent`; `.card--skeleton` shimmer; `.card--empty` icon + guidance.
- other: `style.css` structured via `@layer tokens, base, components, layout, sections, utilities;`; inputs focused (`--color-accent` border + `--shadow-md`), valid (`--border-success` + `check`), invalid (`--border-error` + `error`); collage frames/textures via pseudo-elements only; `overflow-x: clip` on `body`.

## SECTIONS
- header: sticky `.nav` (2px border, `--shadow-sm`), mixed-type wordmark, anchor links, `dark_mode`/`light_mode` toggle, mobile `menu` button (`aria-expanded`, `aria-controls`, `Esc`, `--z-dropdown`).
- hero: `min-height: 80vh` centered flex col; clash-yellow `.badge` tagline; mixed-type `<h1>` inside rotated pseudo-element collage frame (`--color-clash` offset at `--collage-tilt`); mono subcopy; `.btn--primary` + secondary CTA to Features; ironic mono asterisk footnote.
- extra: Signature Ticker Strip between Hero and Features: full-width slightly rotated marquee band, duplicated mixed-type ironic phrases, `overflow: hidden`, `aria-hidden="true"`, halted under reduced motion.
- features: mono label ("01 / FEATURES"), mixed-type `<h2>`, 3 tilted `.card`s (row -> col), Material Symbol in rotated clash/primary shape, mixed-type `<h3>`, body, text link (`:focus-within`).
- how_it_works: `<ol>` of 3 tilted step cards, oversized `--font-display` numerals with solid clash `text-shadow`, mono labels ("STEP 01 - IRONY"), desktop-only dashed connector line.
- testimonials: 3 cards with oversized `format_quote` in `--color-primary`, ironic quotes, rotated clash square monogram initials, bold sans name, mono `--text-secondary` role.
- pricing: 3 `.card`s; middle tier featured (`--color-surface-strong` bg, `--shadow-lg`, slight tilt, clash `.badge` "MOST CHOSEN", `.btn--primary`); large `--font-display` price + mono period; `check`/`close` Material Symbols; CTAs scroll to and focus Final CTA input; ironic mono small print.
- faq: 4-6 ironic Q&As via `<details>`/`<summary>` (bold sans question + `expand_more` rotating 180deg on `[open]`, default marker removed, hover shift, dashed focus ring).
- cta: full-width `--color-surface-strong` band with collage border, mixed-type headline, email `.input` + `.btn--primary` submit (validate -> `.is-loading` -> `.is-success` via `setTimeout`, `aria-live="polite"`).
- footer: flex-wrap brand mark, Product/Company/Legal link columns, Material Symbol social buttons (44px, `aria-label`), mono copyright, 1 ironic small-print line.

## DO / DONT
- do: preserve canonical token block verbatim; validate AA contrast in both light and dark; use BEM (`nav__link`, `pricing__card--featured`) exclusively; verify 320px width with `overflow-x: clip`.
- dont: blur shadows; extra DOM wrappers for collage effects; inline styles, inline scripts, or inline SVGs; tilts or ticker motion under `prefers-reduced-motion`.
