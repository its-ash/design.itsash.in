# THEME: Clay Artisanal Swatch
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Warm, handmade, artisanal B2B aesthetic built around a named "flavor" swatch palette; light-first by design with full warm-charcoal dark mode.
- brand: Fictional artisanal B2B brand; real, on-brand English copy across all sections (no lorem ipsum).

## TOKENS
- light: `--primary: #000000`; `--bg-primary: #faf9f7` (warm cream canvas, never pure white; `#fefefe` if near-white needed); `--bg-secondary: #ffffff`; `--text-primary: #000000`; `--text-secondary` (warm dark gray); `--text-success`; `--text-error`; `--border-default: #dad4c8` (Oat); `--border-error`; `--border-success`; named swatches: `--swatch-matcha: #84e7a5`, `--swatch-slushie: #3bd3fd`, `--swatch-lemon: #fbbd41`, `--swatch-ube: #c1b0ff`, plus Pomegranate pink swatch token (swatch bg always pairs with `#000000` text)
- dark: `.dark` + `@media (prefers-color-scheme: dark)` using deep warm charcoal tones (never cold blue-black) preserving clay mood; slightly desaturated contrast-safe swatches; light text on dark surfaces
- shape: `--radius-sm: 12px`; `--radius-md: 24px` (cards); `--radius-lg: 40px` (major section containers); `--radius-pill: 1584px` (pills, buttons, inputs); `--shadow-sm`, `--shadow-md` multi-layer (`rgba(0,0,0,0.1) 0px 1px 1px, rgba(0,0,0,0.04) 0px -1px 1px inset`); `--shadow-hard: -7px 7px 0 rgb(0,0,0)`
- motion: `--spacing-gap`; `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`; playful hover signature `rotateZ(-8deg) translateY(-80%)` + `var(--shadow-hard)` (disabled under `prefers-reduced-motion`)

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Space Grotesk'` (Google Fonts Roobert substitute) with `font-feature-settings: 'ss01','ss03','ss10','ss11','ss12'`; `--font-mono: 'Space Mono'` for technical/eyebrow labels, named swatch chips ("Matcha", "Slushie", "Lemon", "Ube"), step numbers, footer meta
- scale: Hero display ~80px, weight 600, `letter-spacing: -3.2px` (scales down responsively)
- icons: Google Material Symbols only (no inline SVGs, no local icon files)

## COMPONENT OVERRIDES
- btn: `--radius-pill: 1584px`, Oat (`#dad4c8`) or black border; primary CTA hover `rotateZ(-8deg) translateY(-80%)` + `var(--shadow-hard)`; secondary buttons get subtler lift; active `scale(0.97)`; `.btn-danger` distinct in both themes
- card: `--bg-secondary`, `1px solid var(--border-default)` Oat border, `--radius-md: 24px`, multi-layer inset shadow; hover `translateY(-2px)` + `rotateZ(-8deg)` + `--shadow-hard` on feature `.swatch-chip`; at least one card variant (highlighted pricing tier or FAQ container) uses `1px dashed #dad4c8` Oat border; major sections use `--radius-lg: 40px`
- other: inputs use `--radius-pill` + Oat borders; `.swatch-chip` pairs flavor bg with `#000000` text and Space Mono label; FAQ may expand inline (any modal uses centered flex + Google Icon close)

## SECTIONS
- header: theme toggle with `aria-pressed`/`aria-label`, `localStorage` persistence
- hero: ~80px Space Grotesk 600 (`-3.2px` tracking) headline, artisanal B2B copy, primary CTA with playful hard-shadow hover
- features: 3 cards, each tagged with one named swatch accent (`Matcha`, `Slushie`, `Lemon`) as a Space Mono chip/label
- how_it_works: 3 steps with Space Mono step numbers and swatch indicators
- testimonials: quote cards with swatch-colored avatars
- pricing: 3 tiers with swatch tier highlights and dashed Oat border (`1px dashed #dad4c8`) on highlighted tier
- faq: Q&As (inline accordion or dashed Oat container) + optional FAQ search input
- cta: Final CTA with pill-radius Oat-bordered email capture form
- footer: secondary links, newsletter input, Space Mono meta

## DO / DONT
- do: keep light mode as default presentation while implementing full warm-charcoal dark mode; pair swatch backgrounds with `#000000` text; apply `rotateZ(-8deg) translateY(-80%)` + `--shadow-hard` consistently to primary CTAs and swatch chips; disable playful transforms under `prefers-reduced-motion`
- dont: never use pure `#ffffff` as `--bg-primary` canvas (use `#faf9f7`); never use cold blue-black in dark mode; never use inline SVGs or local icons
