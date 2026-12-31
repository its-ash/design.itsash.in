# THEME: Emboss / Deboss
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Letterpress UI, pressed type, tactile premium feel, morphism (Glass & Soft UI category via inset/outset shadow pairs without glass blur or `backdrop-filter`); Era: 2000s-present.
- brand: Invent one coherent fictional print-heritage product (e.g., artisan stationery house, letterpress design studio, or premium typography toolkit); all user-facing copy in English.

## TOKENS
- light: `--bg-primary: #dbd6cb` (warm paper, never `#ffffff`; `#fefefe` only if near-white needed); `--bg-secondary: #d3cebf` (raised surfaces: header, cards); `--bg-inset: #c8c2b0` (pressed wells: inputs, badges, icon wells); `--text-primary: #4a4538`; `--text-secondary: #6e6857`; `--primary: #7a5a3a`; `--secondary: #a8763f`; `--border-default: #b8b1a0`; `--text-success` / `--text-error` muted green/brick-red harmonized with warm palette passing AA on both themes (suggested starts: `--text-success: #4e6b3f`, `--text-error: #9c3a28`, plus `--border-success`, `--border-error`); `--shadow-lo: rgba(60, 55, 40, 0.45)`; `--shadow-hi: rgba(255, 255, 250, 0.65)`; `--emboss-text: 1px 1px 0 var(--shadow-hi), -1px -1px 1px var(--shadow-lo)`; `--deboss-text: -1px -1px 0 var(--shadow-hi), 1px 1px 1px var(--shadow-lo)`.
- dark: Dual mode mandatory (light + dark toggleable & AA-validated); suggested warm dark tokens: `--bg-primary: #26221c`; `--bg-secondary: #2f2a22`; `--bg-inset: #1f1b15`; `--text-primary: #ece5d6`; `--text-secondary: #b3aa97`; `--primary: #c79a63`; `--secondary: #d9a86a`; `--border-default: #453f33`; recalibrated `--shadow-lo: rgba(0, 0, 0, 0.6)`, `--shadow-hi: rgba(255, 250, 235, 0.14)` (never reuse light shadow values verbatim); recalibrate `--text-success`/`--text-error`/`--border-*` for AA.
- shape: `--radius-sm: 4px`; `--radius-md: 8px`; `--radius-lg: 14px`; `--radius-pill: 999px`; `--shadow-sm: 1px 1px 2px var(--shadow-lo), -1px -1px 1px var(--shadow-hi)`; `--shadow-md: inset 2px 2px 3px var(--shadow-lo), inset -2px -2px 3px var(--shadow-hi)`; `--shadow-lg: inset 3px 3px 6px var(--shadow-lo), inset -3px -3px 6px var(--shadow-hi)`; `--spacing-gap: 24px` (plus `--space-1`..`--space-24`); `--z-dropdown: 1000`, `--z-modal: 1100`, `--z-toast: 1200`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.2, 0, 0, 1)`; `prefers-reduced-motion` disables transforms, shimmer, drawer/modal slides, and smooth scroll.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts mandatory (honor Georgia/Caslon letterpress intent without local/system primary stacks): `--font-base: 'Lora', 'EB Garamond', serif`; `--font-display: 'Libre Caslon Display', 'Playfair Display', serif`.
- scale: Headings, nav links, buttons, prices, and section titles use `--emboss-text`; inputs, badges, step-number wells, icon wells, and placeholders use `--deboss-text`; text-shadow stays 1px-subtle and never substitutes for color contrast.
- icons: Google Material Symbols Rounded (`material-symbols-rounded`) for all icons (`check`, `star`, `expand_more`, `menu`, sun/moon toggle, social, close, `person`); avatars as initials in debossed circular well or `person` icon.

## COMPONENT OVERRIDES
- btn: `.btn` combines `--shadow-sm` + `--shadow-md` (raised `--shadow-sm` + soft drop shadow) with `--emboss-text`, shadow transition via `--ease-standard`; `.btn--primary` uses `--secondary` surface with dark warm text; `:focus-visible` ring from `--primary` (2px offset); `:active` flips `--emboss-text` -> `--deboss-text`, swaps surface to inset `--shadow-lg` + `scale(0.97)`; `.btn--ghost`, `.btn--loading` (CSS border spinner or pulsing Material Symbol), `.btn-danger`.
- card: `.card` on `--bg-secondary`, `--radius-lg`, 1px `--border-default`, subtle elevation, hover `translateY(-2px)` + shadow shift; `.card--skeleton` shimmer; `.card--empty` with Material Symbol + guidance (used for form feedback area).
- other: `.nav` on `--bg-secondary` with `--shadow-md` inset shadow and `--z-dropdown`; `.input` debossed well (`--bg-inset` + `--shadow-md`), focus deepens well + `--primary` ring via `color-mix`; `.badge` debossed pill (`--bg-inset`, `--radius-pill`, `--deboss-text`); optional pure-CSS paper-grain gradient texture (no image files, no contrast loss); normalize `--color-*` names into canonical tokens; BEM naming only.

## SECTIONS
- header: Sticky `.nav` on `--bg-secondary` + `--shadow-md`; embossed display wordmark, anchor links, theme toggle, compact CTA; mobile `menu` drawer with focus trap & `Esc`.
- hero: Debossed `.badge` value prop, embossed display `<h1>`, `--text-secondary` subcopy, primary + secondary CTAs, pure-CSS embossed/debossed tactile composition (no image files).
- features: Heading + intro; 3 cards with Material Symbol in debossed circular well, embossed `<h3>`, descriptive copy.
- how_it_works: 3 steps with debossed number wells (`01`/`02`/`03`), title, description; horizontal with connecting rule on desktop, stacked on mobile.
- testimonials: 3 cards with quote, `star` rating, debossed circular initials avatar, name, role.
- pricing: 3 tiers; middle tier featured with deeper outset shadow or `--secondary` border + debossed `.badge` "Most Popular"; embossed display prices, `check` lists, `.btn--primary` on featured tier.
- faq: 5-6 accordion items (`<details>`/`<summary>` preferred or ARIA button+region), embossed question, rotating `expand_more` icon, CSS-only reveal.
- cta: Raised panel (`--radius-lg`), embossed heading, subcopy, email `.input-group` validating on blur & submit, button demonstrating idle -> loading -> success/error with `aria-live="polite"`.
- footer: 3-4 secondary link columns, Material Symbol social icons, auto-updating copyright year, small embossed wordmark.

## DO / DONT
- do: Recalibrate `--shadow-hi`/`--shadow-lo` for dark mode; flip emboss->deboss on `:active`; keep text-shadow 1px-subtle; validate AA contrast on both themes; use BEM strictly.
- dont: Never use `--color-*` names, pure `#ffffff`, glass blur/`backdrop-filter`, image files for textures/artwork, inline SVGs/emojis, or local/system serif stacks as primary fonts.
