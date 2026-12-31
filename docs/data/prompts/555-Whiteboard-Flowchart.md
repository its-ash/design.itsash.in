# THEME: Whiteboard Flowchart
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 Handmade Digital sketchnote-revival; entire page sits inside a physical aluminum whiteboard with sticky notes, doodles, Bezier flowchart connectors, and pastel fills
- brand: playful, hand-annotated English sketchnote voice; zero lorem ipsum

## TOKENS
- light: `--ink: #1A1A1A`; `--frame: #B8BBBE`; `--page-bg: #E8E9EB`; `--board-bg: #F7F8FA` (layered with low-opacity `radial-gradient` reflections, never flat); pastels `--pastel-blue: #C4DFF6`, `--pastel-yellow: #FFF5C3`, `--pastel-green: #D4EDDA`, `--pastel-pink: #FADADD`, `--pastel-lavender: #E8DCF5`, `--pastel-orange: #FFE0C2`; canonical `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary: #1A1A1A`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` (`localStorage` persisted), overrides source "None"; inverted "chalkboard at night": board `#1E1F22`, chalk ink `#F0F0F0`, darkened contrast-safe pastels against chalk text, darkened metallic frame gradient; never pure black bg or `#ffffff` text
- shape: `--radius-sm: 2px; --radius-md: 4px; --radius-lg: 8px`; `--border-sketch: 2.5px solid #1A1A1A`; `--shadow-hard: 3px 3px 0px rgba(26,26,26,0.15)` (zero blur); `--shadow-hard-lg: 5px 5px 0px rgba(26,26,26,0.2)`; metallic frame border `linear-gradient(135deg, #C8CACD, #D8DADD, #C0C2C5, #B0B2B5)` with dual `box-shadow` visible on all viewports; `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast: 150ms; --transition-normal: 300ms; --ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; SVG connector `stroke-dasharray` draw-in once on scroll into view

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-title`: `Permanent Marker` (bold uppercase titles, wavy hand-drawn underline); `--font-base`: `Kalam` (body); `--font-label`: `Patrick Hand` (uppercase letter-tracked labels/badges); `--font-note`: `Caveat` italic (annotations/margin notes)
- scale: fluid sizing with `grid-template-columns: repeat(3, 1fr)` collapsing to `1fr` at `900px`
- icons: Google Material Symbols for all UI icons (buttons, close, toggles, FAQ chevrons, `star` on final CTA); inline SVG exception ONLY for flowchart Bezier arrows (triangular arrowheads, `stroke-dasharray` draw-in) and stroke-only doodles (arrows, stars, underlines, circles; round `stroke-linecap`/`stroke-linejoin`; `aria-hidden="true"`)

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-danger` (pink/red pastel fill + dark ink in light; contrast-adjusted in dark); primary CTA is hand-drawn pastel pill with `--border-sketch` and `--shadow-hard`; hover `translateY(-2px)` + larger shadow; dashed sketch focus outline; active `scale(0.97)`
- card: `.card`, `.sticky-note`, `.step-badge`; `--border-sketch`, `--shadow-hard`, hover `5px 5px 0px` + `translateY(-2px)`; explicit tilt classes `.tilt-a`, `.tilt-b`, `.tilt-c` (-1deg to +1deg, e.g. `-0.8deg`, `+0.6deg`, `-0.4deg`), adjacent elements never share same angle
- other: `.sticky-note` Post-it style with pastel fills and `::before` semi-transparent slightly rotated top tape strip; `.ribbon` section banners (pastel fill, solid black border, subtle rotation, Permanent Marker text); `.input-group` (valid green pastel border + check icon)

## SECTIONS
- header: inside full-viewport metallic aluminum whiteboard frame; hand-drawn badge theme toggle (`aria-pressed`, `aria-label`)
- hero: ribbon title with wavy hand-drawn underline, CTA buttons, inline SVG doodle arrows
- features: 3 tilted cards in 3-col grid (1-col <900px), one distinct pastel fill per card
- how_it_works: 3 numbered circle `.step-badge` items (pastel fill, black border, Patrick Hand numerals) in 3-col grid connected by inline SVG Bezier arrows with triangular arrowheads and scroll-triggered `stroke-dasharray` draw-in (vertical or hidden on mobile)
- testimonials: `.sticky-note` pastel cards with `::before` tape strips, organic tilts, names + roles
- pricing: 3 tiers in 3-col grid (1-col <900px); middle tier highlighted as "most popular" via hand-drawn star badge + border weight; real feature lists
- faq: `<details>`/`<summary>` or ARIA accordion with rotating chevron Material Symbol
- cta: heavy-border box (`3px` border, `5px 5px 0px` shadow, star Material icon) + email `.input-group`
- footer: secondary links, hand-drawn badge theme toggle, small doodle sign-off

## DO / DONT
- do: pair light/pastel fills with `#1A1A1A` ink; define tilts via explicit classes under 1deg; keep metallic frame visible on all viewports; layer `--board-bg` with low-opacity `radial-gradient`
- dont: put light text on pastel fills; use blurred shadows; randomize tilts at runtime or repeat angles on adjacent cards; use inline SVGs for UI icons
