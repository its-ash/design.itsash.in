# THEME: POINTS OF LIGHT - A Living Braille Field
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1950s Swiss Modernism / Grid-based Minimalism; tactile, luminous, modular; strict print-inspired grid with visible hairline dividers and section numbering
- brand: "POINTS OF LIGHT" / "a living braille field"; original English copy referencing "points of light"; no lorem ipsum

## TOKENS
- light: default; define `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; primary ink `#232830`, field `#dfe3ea` (never pure white; `#fefefe` only if near-white card surface needed), accent glow `#ffb347`, secondary tones `#8a92a0`, `#2a303a`, `#1e222a`
- dark: mandatory (`@media (prefers-color-scheme: dark)` + `.dark`); braille field darkens (`#1e222a` / `#2a303a`) with light text and `#ffb347` accent retained
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`; subtle neumorphic dual box-shadows (light top-left, dark bottom-right derived from `--bg-primary`) + hairline `--border-default` dividers
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; subtle CSS keyframe opacity/scale pulse on braille dots (respects `prefers-reduced-motion`)

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Inter', sans-serif` (or `'Space Grotesk'` headings + `'Inter'` body via Google Fonts)
- scale: strict Swiss Modernist hierarchy; large uppercase tracking-tight headings, small caps labels, section numbers (`01`, `02`, `03`...), generous whitespace
- icons: Google Material Symbols/Icons only; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: primary CTA uses `#ffb347` accent with `#232830` ink text (verified in both themes); soft neumorphic dual box-shadows derived from theme tokens; `.btn-danger` distinct in both themes
- card: `--bg-secondary`, subtle neumorphic dual box-shadows + hairline `--border-default` borders; hover elevation shift / `translateY(-2px)`
- other: CSS Grid for page-level Swiss modular layout with visible hairline `--border-default` dividers between sections (Flexbox inside components); pure CSS "living braille field" via repeating `radial-gradient` dot pattern or grid of circular `::before` pseudo-element dots with subtle animated pulse + field fade/accent glow gradient (no images or SVGs); `<details>/<summary>` or ARIA FAQ accordion with rotating Material Symbol chevron

## SECTIONS
- header: Swiss grid header bar with hairline rule, navigation, theme toggle
- hero: asymmetric Swiss grid layout with living braille field as large tactile animated background panel + subtle accent glow, uppercase tracking-tight headline referencing "points of light"
- features: section number + hairline grid dividers; exactly 3 `.card`s
- how_it_works: exactly 3 numbered steps in modular grid
- testimonials: 3 cards with author names and roles
- pricing: exactly 3 tiers with feature lists; recommended tier highlighted with `#ffb347` accent border/badge
- faq: 5+ questions in accessible accordion with rotating chevron
- cta: newsletter/email capture `.input-group` + submit feedback
- footer: modular grid footer with secondary links

## DO / DONT
- do: use CSS Grid for page-level Swiss layout with visible hairline dividers and section numbers (`01`, `02`, `03`...); re-tokenize neumorphic dual shadows and gradients for dark mode; pair `#232830` ink text on `#ffb347` buttons
- dont: use pure white `#ffffff` page background in light mode; build the braille field with images or SVGs; omit dark mode re-tokenization of shadows or gradients
