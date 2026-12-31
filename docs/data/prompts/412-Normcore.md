# THEME: Normcore
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Anti-fashion minimalism (2013-present); neutral, generic, unbranded plainness; beige/gray/denim ordinariness, anti-trend, comfort over statement (max ~65ch paragraphs, generous whitespace, barely-there shadows); signature move: deliberate absence of a signature move, using flat beige/gray surfaces, 1px `--plain-rule`, and one muted denim `--generic-accent-line` reused sparingly on nav and inputs.
- brand: Deliberately generic, unbranded product (e.g., no-frills notes or task utility) with a plain one-word name; plain, understated, hype-free English copy (e.g., "It works. That's the pitch."); no lorem ipsum, no emoji.

## TOKENS
- light: Default (`:root`, `color-scheme: light`): `--color-bg: #e9e7e2`; `--color-surface: #f5f4f1`; `--color-surface-strong: #dcdad4`; `--color-border: #b8b5ad`; `--color-text: #2f2e2b`; `--color-text-muted: #6a6862`; `--color-primary: #4a5568`; `--color-accent: #7c8a99`; `--color-denim: #5c7189`; semantic aliases `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--border-default`; `--text-success: #4d6b54`; `--text-error: #a34d42`; `--border-success: #4d6b54`; `--border-error: #a34d42` (never `#ffffff`; `#fefefe` max if unavoidable).
- dark: `.dark` class + `@media (prefers-color-scheme: dark)` (`:root:not(.light)`), `color-scheme: dark`: `--color-bg: #262522`; `--color-surface: #31302c`; `--color-surface-strong: #3d3b36`; `--color-border: #55534b`; `--color-text: #e9e7e2`; `--color-text-muted: #a09d94`; `--color-primary: #8f9db0`; `--color-accent: #a4b2c1`; `--color-denim: #89a0ba`; `--text-success: #8fae96`; `--text-error: #d08a80`; `--border-success: #8fae96`; `--border-error: #d08a80`; `--shadow-sm: 0 1px 2px rgba(0,0,0,0.35)`; `--shadow-md: 0 2px 6px rgba(0,0,0,0.4)`; `--shadow-lg: 0 6px 14px rgba(0,0,0,0.45)`.
- shape: `--radius-sm: 4px`; `--radius-md: 6px`; `--radius-lg: 8px`; `--radius-pill: 999px`; `--shadow-sm: 0 1px 2px rgba(47,46,43,0.08)`; `--shadow-md: 0 2px 6px rgba(47,46,43,0.1)`; `--shadow-lg: 0 6px 14px rgba(47,46,43,0.12)`; `--space-1`..`--space-24` (4/8/12/16/24/32/48/64/96px); `--spacing-gap: var(--space-4)`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; `--plain-rule: 1px solid var(--color-border)`; `--generic-accent-line: 2px solid var(--color-denim)`.
- motion: `--ease-standard: ease`; `--transition-fast: 140ms var(--ease-standard)`; `--transition-normal: 240ms var(--ease-standard)`; global `prefers-reduced-motion: reduce` kill switch for animations, transitions, and `scroll-behavior`.

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Roboto', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Arial, sans-serif` (weights 400, 500 via Google Fonts `<link>` + `preconnect`; expressive/display Google Fonts forbidden); `--font-sans: var(--font-base)`; `--font-display: var(--font-base)`; `--font-mono: ui-monospace, 'Courier New', monospace`.
- scale: `--text-xs: 0.75rem`; `--text-sm: 0.875rem`; `--text-base: 1rem`; `--text-lg: 1.125rem`; `--text-xl: 1.25rem`; `--text-2xl: 1.5rem`; `--text-3xl: 2rem`; `--text-4xl: 2.5rem`; `--text-5xl: 3.25rem`; fluid `clamp()` where scale jumps.
- icons: Google Material Symbols (Outlined): `menu`, `close`, `check`, `expand_more`, `dark_mode`, `light_mode`, `error`, `check_circle`.

## COMPONENT OVERRIDES
- btn: surface bg, `--plain-rule` border, `--radius-md`, `--shadow-sm`, 500 weight; hover shifts bg to `--color-surface-strong` and `--shadow-md` (no color statements); focus `outline: 2px solid var(--color-accent); outline-offset: 2px`; loading hides label (`visibility: hidden`) with centered CSS spinner; `.btn--primary` (`--color-denim` bg + `#f5f4f1` text in light; `--color-denim` bg + `#262522` text in dark); `.btn--danger` (`#a34d42` bg + light text, distinct in both themes).
- card: `--bg-secondary`, `--plain-rule`, `--radius-lg`, `--shadow-sm`, padding `--space-6`; hover shifts shadow to `--shadow-md` ONLY (no `translateY`); focus-within shifts border to `--color-accent`; `.skeleton` uses plain opacity pulse (NO gradient shimmer); `.card--empty` muted Material icon + one plain centered line.
- other: `.input` min-height 44px with `--generic-accent-line` left border, focus `box-shadow: 0 0 0 3px rgba(124,138,153,0.25)`, `.input--invalid` recolors left border to `--border-error`; hand-written custom CSS + BEM only (no frameworks, no utility soup); no modal; `localStorage` key `theme` (`'light'`/`'dark'`); `.btn--theme` `aria-label="Toggle dark theme"`.

## SECTIONS
- header: sticky `.nav`, surface bg, `--plain-rule` bottom, `--generic-accent-line` top; plain 500-weight text wordmark (no logo icon); underline-on-hover/focus anchors (Features, How it works, Pricing, FAQ); `.btn--theme`; `.btn--primary` "Get started"; `<768px` `.nav__toggle` (`menu`/`close`) + `.nav__menu` at `--z-dropdown`.
- hero: `.badge` ("No account needed"), `h1` at `clamp(--text-3xl, --text-5xl)` 500 weight (max ~20 words), `--text-secondary` `--text-lg` subcopy (max 65ch), CTA row (`.btn--primary` "Get started" + `.btn` "How it works", stacks `<640px`), optional plain photo or solid `--color-surface-strong` block with `--plain-rule` border.
- features: plain `h2` + muted intro; 3 `.card`s (`flex: 1 1 280px`), muted Material Symbol, `h3`, plain copy.
- how_it_works: 3 `.step`s in flex row (column mobile) separated by `--plain-rule` (inline-start desktop, top mobile); `--font-mono` `--text-secondary` `01` / `02` / `03`, `h3`, plain copy.
- testimonials: 3 `<figure class="card">` blocks (`<blockquote><p>` `--text-lg`, `<figcaption>` `--text-sm`/`--text-secondary`, generic first names e.g., "Dana, customer since 2021"); optional plain initials disc on `--color-surface-strong`; no star ratings or photos.
- pricing: plain `h2` + "Plain prices. Cancel whenever."; 3 equal-height `.card--tier`s (`Basic` $0 / `Standard` $8 / `Pro` $15 per month); middle `.card--featured` has ONLY `--generic-accent-line` top border + `.badge` "Most common"; `check` icon feature list; CTA (`#cta`, featured `.btn--primary`, others `.btn`).
- faq: 4-6 native `<details class="faq__item">` (no JS accordion); `<summary>` with `h3` + `expand_more` rotating 180deg via `details[open]`; separated by `--plain-rule`.
- cta: centered `h2` + muted line + `<form class="input-group" novalidate>`: visible `<label>`, required email `.input`, `.btn--primary`; invalid -> `.input--invalid` + "Enter a valid email address." (cleared on keystroke); valid -> `.is-loading` (~900ms) + disabled input -> `.is-success` ("Done" + `check_circle`) + live announce "You're on the list." + read-only input.
- footer: `--bg-primary`, `--plain-rule` top border; wordmark + "Made to be used, not admired."; secondary links `<ul>` (About, Help, Privacy, Terms, Status, Contact); copyright line.

## DO / DONT
- do: preserve deliberate plainness (only `--plain-rule` + sparing `--generic-accent-line`); override `.btn--primary` to dark `#262522` text on lightened denim in dark mode; use plain opacity pulse for `.skeleton`.
- dont: use gradients, glassmorphism, glow/neon, expressive display fonts, `translateY` on card hover, decorative illustrations, emoji, star ratings, avatar photos, modals, or `#ffffff`.
