# THEME: DRAFTING ROOM - CASA LUMEN · A-101
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s contemporary industrial/technical drafting room; CSS-only blueprint grids, mono sheet title-blocks, soft parchment neumorphism, slow animated gradients.
- brand: "DRAFTING ROOM - CASA LUMEN · A-101" (precision architecture studio presenting residence A-101); English studio copy; sections open with mono oxide-red eyebrow (e.g. "01 - FEATURES") + H2 + 1 supporting sentence.

## TOKENS
- light: default on first visit (explicit override of `prefers-color-scheme` fallback); `--primary: #b3412b` (oxide red: CTAs/accents/annotations); `--secondary: #8d8264` (bronze); `--bg-primary: #f3ecd9` (parchment); `--bg-secondary: #ece3cb` (aged paper: cards/wells); `--text-primary: #2b2620` (ink); `--text-secondary: #8d8264` (darken toward `#6a5f47` if AA < 4.5:1); `--text-error`/`--border-error`: `#b3412b` family (darken ~`#9c331f` for AA); `--text-success`/`--border-success`: muted moss green ~`#4e6b45` (AA); `--border-default: rgba(43,38,32,0.18)`; `--bg-footer: #221d15` + `--text-on-footer: #f3ecd9`; max near-white `#fefefe` (never `#ffffff`).
- dark: `.dark` on `<html>` + `@media (prefers-color-scheme: dark)`; storage key `casa-lumen-theme`; `--bg-primary: #221d15`; `--bg-secondary: #2b2620`; `--text-primary: #f3ecd9`; `--text-secondary: #cdc2a4` (AA); `--primary: #d1553c`; `--border-default: rgba(243,236,217,0.16)`; `--bg-footer: #1a1611` + `--text-on-footer: #f3ecd9`; deep-black/soft-light neumorphic shadows.
- shape: `--radius-sm: 4px`; `--radius-md: 8px`; `--radius-lg: 16px` (restrained technical radii, never bubbly); `--shadow-sm`; `--shadow-md`; `--shadow-neu-out: 8px 8px 16px rgba(43,38,32,0.18), -8px -8px 16px rgba(254,254,254,0.7)`; `--shadow-neu-in` (inverted); `--spacing-gap: 1.25rem`; `--z-header: 90`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; container max-width ~`72rem`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; hover lift `translateY(-2px)`; press `scale(0.97)`; slow `background-position` gradient animation on Hero wash + Final CTA (pauses under `prefers-reduced-motion`).

## TYPOGRAPHY & ICONS
- fonts: single Google Fonts `<link>` (`display=swap`, `preconnect`); `--font-heading`: `'Archivo'` (600, 700); `--font-base`: `'Inter'` (400, 500); `--font-mono`: `'IBM Plex Mono'` (annotations, labels, numerals).
- scale: fluid `clamp()` H1; max 1 key word per H1/H2 with `#b3412b -> #8d8264` `background-clip: text` gradient; mono sheet metadata styling.
- icons: Google Material Symbols Outlined; glyphs: `dark_mode`, `light_mode`, `menu`, `progress_activity`, `format_quote`, `star`, `check`; feature icons sit in neumorphic inset wells.

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`#b3412b` fill, `#fefefe` text); `.btn--ghost` (transparent, 1px ink border); `.btn--danger` (distinct both themes); 2px offset `--primary` focus outline; `progress_activity` spinner on loading.
- card: `--bg-secondary`, 1px `--border-default`, `--shadow-neu-out`, `--radius-md`; equal-height `align-items: stretch` row in Features/Steps/Pricing/Testimonials.
- other: clean hand-authored CSS in native `@layer` (`tokens -> base -> layout -> components -> utilities`), no Tailwind CDN; BEM only; no modal in scope; FAQ `.accordion` uses `<h3><button class="accordion__trigger" aria-expanded aria-controls>` + `<div class="accordion__panel" role="region">`, 180deg chevron rotation, CSS grid-rows/max-height, first item open by default, independent toggles; blueprint grids via repeating linear-gradients of ink (`aria-hidden="true"`, `pointer-events: none`); mono title-blocks (`"SHEET NO. A-101 · SCALE 1:50 · REV 03"`).

## SECTIONS
- header: sticky; wordmark `"DRAFTING ROOM - CASA LUMEN · A-101"`, anchors, `dark_mode`/`light_mode` toggle; `<768px` `menu` button toggles flex-col nav (`--z-dropdown`, closes on link click + Esc).
- hero: `min-height: ~88vh`, flex-centered; drafting-grid + animated ink-to-oxide gradient bg; fluid H1 (1 gradient-accent word) + subheadline; `.btn--primary` `"Request the Drawing Set"` + `.btn--ghost` `"Explore the Floor Plans"`; CSS-only abstract floor-plan panel (`aspect-ratio: 4/3`, borders/lines/gradients) in neumorphic frame with mono title-block strip + sheet annotations.
- features: 3 equal-height cards; Material Symbol in neumorphic inset well, title, 2-line body, mono spec footnote (e.g. `"DIM. 6.20 × 4.80 M"`).
- how_it_works: 3 steps (consultation -> drafting -> delivery); mono `01`/`02`/`03` badges; CSS pseudo-element dashed connector line on desktop (hidden or vertical mobile).
- testimonials: 3 quote cards; `format_quote`, quote, CSS gradient+initials avatar (`aspect-ratio: 1/1`), mono name+role, repeated `star` symbols + `"Rated 5 of 5"` text alt.
- pricing: 3 drawing-set tiers (Sketch Set / Working Drawings / Full Supervision); middle `.card--featured` with oxide ribbon `"MOST REQUESTED"`, stronger shadow/scale; mono price+period, `check` list, primary CTA on featured / ghost on others, loading state on click.
- faq: 5 authored Q&As (process, timelines, revisions, delivery, customization) via `.accordion`, first open.
- cta: full-width animated ink -> oxide gradient + drafting-grid overlay; H2, supporting line, email `.input-group` (blur + submit validation, loading + `aria-live` feedback).
- footer: `--bg-footer` + `--text-on-footer`; columns: wordmark + 1-line blurb, `"Explore"` anchors, `"Resources"` secondary links (Technical Specifications, Material Palette, Privacy, Terms; `href="#"` allowed only here), mono contact block, social Material Symbols (`aria-label`); legal bar with current year + `"DRAFTING ROOM - CASA LUMEN · A-101"` + smooth back-to-top.

## DO / DONT
- do: default to Light Mode on first visit without stored `casa-lumen-theme`; pair neumorphic shadows with 1px `--border-default`; use `scroll-margin-top`; organize CSS in `@layer`.
- dont: use `#ffffff`, Tailwind CDN, external images, inline SVGs, modals, or >1 gradient-clip word per H1/H2.
