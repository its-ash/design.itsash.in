# THEME: Neoclassical Art
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 18th-Century Neoclassicism; ancient Greece/Rome, marble, gold, burgundy, grandeur, cultural heritage, oil-painting ambiance, classical columns
- brand: Cultural & Heritage audience; formal, elegant English copy evoking classical antiquity (hero headline, feature titles, testimonial quotes, classical-motif pricing tiers); no lorem ipsum

## TOKENS
- light: `--primary: #CFB53B` (Gold); `--secondary: #800020` (Burgundy); `--bg-primary: #F5F5F0` (Marble White, never pure `#FFFFFF`, `#fefefe` only if near-white required); `--bg-secondary: #F1E9D2` (Parchment); `--text-primary: #1B1F3B` (Deep Navy); `--text-secondary: #556B2F` (Olive); `--border-default: #CFB53B`; `--ivory: #FFFFF0`; `--bronze: #CD7F32`; `--navy: #1B1F3B`; plus `--text-success`, `--text-error`, `--border-error`, `--border-success`
- dark: `@media (prefers-color-scheme: dark)` and `.dark`; Deep Navy `#1B1F3B` backgrounds, `--ivory`/gold text, `--bronze` (`#CD7F32`) borders; `#CFB53B` Gold must retain `>=4.5:1` contrast on dark backgrounds
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px` (minimal formal radii); `--shadow-sm: 0 2px 8px rgba(27,31,59,0.08)`; `--shadow-md: 0 4px 20px rgba(27,31,59,0.1)`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast: 200ms`; `--transition-normal: 400ms`; `--ease-standard: cubic-bezier(0.25, 0.8, 0.25, 1)`; `400ms` scroll fade/slide-in transitions (disabled under `prefers-reduced-motion`)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-heading` **Playfair Display** (headings); `--font-base` **Cormorant Garamond** (body/accents)
- scale: headings `text-transform: uppercase; letter-spacing: 0.05em`
- icons: Google Material Symbols

## COMPONENT OVERRIDES
- btn: primary = gold border on navy or navy fill with gold text; secondary/outline variant; gold focus ring (`outline`/`box-shadow`); `.btn-danger` using `--secondary` (`#800020` Burgundy), distinct in both themes
- card: `--bg-secondary` parchment fill, `border: 2px solid var(--primary)`, `--shadow-sm`; hover `translateY(-2px)` + shadow shift; focus-within gold border intensifies; shimmer skeleton + Material Icon empty state for testimonials
- other: CSS-only marble textures (`radial-gradient`/`linear-gradient`) on `--bg-primary` sections; soft vignette pseudo-element gradients darkening section edges; pure CSS classical column dividers (`border-radius`/`box-shadow` or `::before`/`::after`) between sections; oil-painting warm gradient washes behind hero and Final CTA; gold outline focus ring on inputs

## SECTIONS
- header: nav + theme toggle (`aria-pressed`, `aria-label`)
- hero: oil-painting warm gradient wash, marble/vignette ambiance, formal uppercase Playfair Display headline, CTAs
- features: 3 parchment gold-bordered cards
- how_it_works: 3 steps separated by CSS classical column dividers
- testimonials: 3 cards with CSS shimmer skeleton + empty-state fallback
- pricing: 3 tiers with classical motif names; middle tier visually elevated (larger gold border, "Featured" label), Material check icons
- faq: `<details>`/`<summary>` or ARIA accordion, `400ms` open/close, gold divider rules, icon rotation + border change (never color-only)
- cta: oil-painting warm wash + newsletter form (`aria-live="polite"`)
- footer: secondary links

## DO / DONT
- do: build marble textures, vignettes, and classical column dividers purely in CSS; enforce formal minimal radii (`2px`/`4px`/`8px`) and uppercase `0.05em` tracked headings
- dont: use SVGs or image files for column dividers/icons; use pure `#FFFFFF` bg; rely on color alone in FAQ/form states
