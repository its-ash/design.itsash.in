# THEME: ClickHouse Neon Volt
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 performance database cockpit; acid yellow-green `#faff69` on pure black `#000000`; Inter weight 900 physical-mass display type; sharp 4px max corners; 80% charcoal card borders; forest green secondary CTAs; inset shadows on selected elements; universal hover toward neon; active text pale yellow `#f4f692`.
- brand: ClickHouse-style columnar OLAP real-time analytics database; realistic English copy, metrics, persona quotes (CTO, Data Lead, Staff Engineer), and pricing tiers.

## TOKENS
- dark: canonical default (`:root` dark-first + `@media (prefers-color-scheme: dark)`): `--primary: #faff69` (Neon Volt); `--secondary: #166534` (Forest Green); `--bg-primary: #000000`; `--bg-secondary: #141414`; `--text-primary: #ffffff`; `--text-secondary: #a0a0a0` (Silver); `--text-success: #faff69`; `--text-error: #ff5757` (error exception); `--text-active: #f4f692` (Pale Yellow); `--border-default: rgba(65,65,65,0.8)`; `--border-success: #166534`; `--border-error: #ff5757`; `--border-olive: #4f5100`; `--btn-primary-bg: #faff69`; `--btn-primary-text: #000000`; `--btn-secondary-bg: #166534`; `--btn-secondary-text: #ffffff`; `--btn-danger-bg: #b91c1c`; `--btn-danger-text: #ffffff`.
- light: `.light` inverted scheme (source marks light "Not Recommended", toggle + `localStorage` `theme` remain mandatory): Pale Yellow `#f4f692` background, `#000000` text, `#fefefe` card surfaces (never `#ffffff` where white needed), olive `#4f5100` borders, dark olive active text equivalent for contrast; `--text-error: #ff5757` consistent.
- shape: hard 4px cap (no pills, no circular avatars; only CSS spinner may be circular): `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 4px`; `--shadow-sm: 0 2px 8px rgba(0,0,0,0.6)`; `--shadow-md: 0 8px 24px rgba(0,0,0,0.8)`; `--shadow-inset: inset 0 3px 10px rgba(0,0,0,0.65)`; `--shadow-inset-ring: inset 0 0 0 1px var(--primary)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 250ms`; `--ease-standard: cubic-bezier(0.2,0,0.2,1)`.

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Inter', sans-serif` (weights 400, 500, 700, 900) only; `--weight-display: 900`; `--tracking-label: 1.4px`.
- scale: H1 `clamp(2.75rem, 8vw, 6rem)` (96px desktop), headings ~44-56px, stat numbers, prices, and step numerals all weight 900 with `-0.02em` tracking; eyebrows, labels, and CTAs uppercase, `1.4px` tracking, silver (or neon), weight 500-700 (CTAs 700-900).
- icons: Google Material Symbols Outlined only (`dark_mode`/`light_mode`, `check_circle`, `error`, `close`, `format_quote`, `check`, `expand_more`).

## COMPONENT OVERRIDES
- btn: 4px radius, uppercase `1.4px` tracking, weight 700-900; `.btn--primary` paired tokens (`--btn-primary-bg`/`--btn-primary-text`, inverts on neon Final CTA); `.btn--secondary` forest green/white (`#166534` fill/border only, never text on black); `.btn--ghost` charcoal border + neon text, hovers to `var(--primary)` fill + black text; `.btn--danger` `#b91c1c`/white; focus `2px solid var(--primary)`, offset `2px`.
- card: `#141414`, `1px solid rgba(65,65,65,0.8)`, 4px radius; hover `translateY(-2px)` + `--shadow-md` + border/icon shift toward neon; selected cards (featured pricing) get `box-shadow: var(--shadow-inset), var(--shadow-inset-ring)`.
- other: active nav/current links shift text to `--text-active` (`#f4f692` dark / dark olive light); demo modal triggered by Final CTA secondary "Talk to Sales" contains 3-field form (name, work email, company) with loading/success states.

## SECTIONS
- header: sticky `rgba(0,0,0,0.9)`, charcoal bottom border; Inter 900 wordmark with neon accent char; uppercase `1.4px` silver links (hover neon, active `#f4f692`); theme toggle + compact `.btn--primary` "Get Started".
- hero: pure black `min-height: 85vh`, optional low-opacity CSS `repeating-linear-gradient` grid/scanline backdrop (no external images); neon eyebrow ("Real-Time Analytics Database"), 96px Inter 900 H1 with one `.text-accent` neon word, ~60ch silver subheadline, `.btn--primary` "Start Free" + `.btn--secondary` "Read the Docs"; below: inset-shadow stats panel with 3-4 oversized Inter 900 neon metrics (`100M+ rows/sec`, `<50ms p99`, `PB-scale`), uppercase silver labels, charcoal dividers.
- features: neon eyebrow + Inter 900 H2; 3 equal-height `.card` blocks (`flex: 1 1 300px`, `align-items: stretch` exception), neon Material icon in sharp 4px inset-shadow square, Inter 700 title, silver copy, "Learn more" link.
- how_it_works: 3 steps in flex row (column mobile) connected by charcoal border/pseudo-element line; `flex-start` text column exception; oversized Inter 900 neon `01`/`02`/`03`, uppercase `1.4px` label, silver copy.
- testimonials: 3 equal-height `.card` blocks; neon `format_quote` icon, white quote, author row with sharp 4px monogram square (forest green or charcoal, white/neon initials, NO photos), Inter 700 name, uppercase silver role/company.
- pricing: 3 equal-height tier cards; uppercase tier label, oversized Inter 900 price, neon `check` feature list; middle tier selected (`1px` neon border, `--shadow-inset` + `--shadow-inset-ring`, neon "Most Popular" badge, `.btn--primary`; others `.btn--secondary` forest green).
- faq: 5-6 accordion items (`#141414`, charcoal borders, Inter 700 white question, rotating `expand_more`, hover toward neon).
- cta: inverted climax band on `background: var(--primary)` (neon volt), black Inter 900 display H2, black subcopy, black-filled `.btn--primary` with neon text + ghost/secondary "Talk to Sales" opening demo modal.
- footer: `#141414` or `#000000` with charcoal 80% top border; brand + tagline, 3 link columns (Product, Resources, Company) with uppercase `1.4px` labels and silver->neon links, 44px Material social icons, bottom copyright + Privacy/Terms.

## DO / DONT
- do: ship dark-first canonical `:root` on pure black `#000000`; enforce `--radius-lg: 4px` hard cap everywhere; apply inset shadow + inset ring to selected/featured elements.
- dont: never use `#166534` Forest Green as text on dark backgrounds (~3:1 fails AA); never use pill buttons or circular avatars (only spinner is circular); never build a conventional white light mode (must be inverted `#f4f692` Pale Yellow).
