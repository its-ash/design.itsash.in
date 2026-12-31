# THEME: Witchcore / Witchy
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: mystical, goth-witch, cozy-dark, celestial and botanical; crystals, herbs, candles, tarot, moons, deep purples, black, forest green, gold accents
- brand: English thematic copy (e.g., "Begin Your Ritual", "What the Cards Reveal"); pricing tiers named "Apprentice", "Adept", "High Priestess"

## TOKENS
- light: `.light` override (and `prefers-color-scheme: light` fallback); warm parchment-mystic base (`#f3eee2` or similar) with dark plum text; `#fefefe` near-white max, never `#ffffff`; contrasting text/bg pairs
- dark: native default; `--primary:#7e57c2`; `--secondary:#c9a24b` (gold accent / `--color-accent`); `--bg-primary:#1a1523`; `--bg-secondary:#241d31`; `--color-surface-strong:#2e2540`; `--color-forest:#2f5233`; `--text-primary:#ece6f5`; `--text-secondary:#b6a8d1`; `--border-default:#6b4f9e`; `--text-success`, `--text-error`, `--border-success`, `--border-error`
- shape: pill button radius; `--radius-*`, `--space-*`, `--shadow-*` (`--shadow-md`, `--shadow-glow`); `--z-dropdown`, `--z-modal`, `--z-toast`; signature `--moon-phase`, `--celestial-border`, `--starfield-tint`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts via `<link>`; `--font-base`: Cormorant Garamond (body); `--font-display`: Cinzel or UnifrakturCook (display headings)
- scale: fluid type via `clamp()`
- icons: Google Material Symbols only (`dark_mode`, `auto_awesome`, `local_florist`, `menu_book`, `star`, `help`); moon/star theme toggle

## COMPONENT OVERRIDES
- btn: pill radius, `--celestial-border`; `.btn--primary` repeats `--moon-phase` corner glyph over faint `--starfield-tint`; hover `--shadow-glow` + lift; gold focus ring (`outline: 2px solid var(--color-accent)`); active `scale(0.97)`
- card: `--bg-secondary`, `--celestial-border`, `--shadow-md`; `--moon-phase` gold moon corner glyph via `::before` over faint `--starfield-tint`; hover `translateY(-2px)` + shadow shift
- other: `.nav` repeats `--moon-phase`, `--celestial-border`, `--starfield-tint`; FAQ accordion uses `--z-dropdown` when overlapping and rotates chevron/plus Material Symbol on open

## SECTIONS
- header: sticky `.nav` with `--moon-phase`, `--starfield-tint`, `--z-dropdown`
- hero: headline, subcopy, primary CTA ("Begin Your Ritual"), celestial visual treatment
- features: 3 cards with Material Symbol icons
- how_it_works: 3 numbered steps
- testimonials: 3 quotes with names and roles (e.g., "What the Cards Reveal")
- pricing: 3 tiers (Apprentice, Adept, High Priestess), middle tier highlighted, CTA per tier
- faq: 5-6 thematic questions in interactive accordion with rotating chevron/plus
- cta: Final CTA with email form, format validation, and success/error feedback (`--text-success`/`--text-error`)
- footer: secondary links, social Material Symbol icon links, moon/star theme toggle, copyright

## DO / DONT
- do: keep dark mode as default token set and validate both light and dark modes; apply `--moon-phase` gold corner glyph + `--starfield-tint` + `--celestial-border` across nav, cards, and primary buttons
- dont: use `#ffffff` in light mode (`#f3eee2` warm parchment base, `#fefefe` max); use raw inline SVGs, local icon files, or emoji as icons; use lorem ipsum
