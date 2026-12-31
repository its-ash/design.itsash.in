# THEME: Vertical Whiteboard Timeline
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: handmade whiteboard vertical tutorial/sketchnote aesthetic; metallic aluminum frame with Expo markers and eraser at base, numbered step circles, curved connector arrows, doodle icons, sticky-note pastel fills, hard zero-blur shadows
- brand: realistic, on-theme English sketchnote copy; zero lorem ipsum

## TOKENS
- light: `--ink-black: #1A1A1A`; `--frame-gray: #B8BBBE`; `--page-bg: #E8E9EB`; `--ice-white: #F9FAFB` (board surface, `#fefefe` max near-white); `--pastel-blue: #A5D8FF`; `--pastel-yellow: #FFF9E6`; `--pastel-green: #C3E8BD`; `--pastel-pink: #FADADD`; `--pastel-orange: #FFE0C2`; `--pastel-lavender: #E8DCF5`; `--hard-shadow: 4px 4px 0px rgba(51,51,51,0.4)`; canonical `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` (`localStorage` persisted); "blackboard" mode: `--bg-primary` deep charcoal, `--text-primary` chalk-white `#F2F2F2`, slightly darkened contrast-safe pastels, darkened metallic frame gradient, zero-blur hard shadows with adjusted opacity
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`; `--shadow-sm`, `--shadow-md` (all hard zero-blur, 4-6px offset, `#333` at 0.3-0.5 opacity); metallic frame gradient `linear-gradient(135deg, #C8CACD, #D8DADD, #C0C2C5, #B0B2B5)` with dual `box-shadow`; CSS-only 5-8% noise texture overlay over `#F9FAFB` (repeating gradient or inline SVG `feTurbulence` data-URI); `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; Intersection Observer scroll-reveal fade-in/slide-up on sections and timeline steps (disabled under `prefers-reduced-motion`)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-title`: `Permanent Marker` (uppercase titles & step numbers, `rotate(-2deg)`); `--font-hand`: `Caveat` italic (handwritten annotations, testimonial quotes); `--font-body`: `Kalam` (body text, form inputs); `--font-label`: `Patrick Hand` (labels, buttons, attributions, footer copyright)
- scale: timeline grid `grid-template-columns: 35% 65%` collapsing to `1fr` at `768px` (step circle above content box, 4-6rem step gap)
- icons: Google Material Symbols for UI icons (theme toggle, close, chevrons, spinner); inline SVG exception mandatory for curved connector arrows and 40-80px hand-drawn doodles (laptop with download arrow, cursor clicking, folder with checkmark, plus button, gear, play button, megaphone, connector plugs; `stroke: #1A1A1A`, variable `stroke-width: 3-4px`, round `stroke-linecap`/`stroke-linejoin`, stroke-only with optional pastel fills)

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-primary`, `.btn-danger`, `.btn-ghost`; Patrick Hand font, `2.5px` black border, pastel fill, `4px 4px 0px rgba(51,51,51,0.4)`; hover `6px 6px 0px` lifted sticky-note effect; active `translate(2px, 2px)` with shrunk shadow
- card: `.card`, `.content-box`; `#fefefe` or `#FFF9E6` bg, irregular 2-3px black borders (`clip-path` or varied per-corner `border-radius`), 4-6px zero-blur hard shadow; hover `translateY(-2px)` + shadow growth/wobble; sticky-note testimonial cards with pastel fills, clipped/taped corner, alternating `rotate(-1.5deg)` / `rotate(1deg)`
- other: `.step-circle` (2.5-3px black border, alternating `#A5D8FF`/`#C3E8BD`/`#FADADD`/`#FFE0C2`/`#E8DCF5`, Permanent Marker numerals); `.input-group` (hand-drawn border, Patrick Hand label, Kalam input)

## SECTIONS
- header: inside full-page metallic aluminum frame with decorative Expo markers (pastel caps, rounded ends, slight tilts) and eraser divs at frame base; doodle sticky-note or marker icon theme toggle
- hero: Permanent Marker uppercase headline (`rotate(-2deg)`), Caveat handwritten annotation + curved SVG arrow pointing to headline, primary CTA `.btn`, doodle laptop-with-download-arrow SVG
- features: 3 cards with doodle SVG icons (gear, megaphone, play button), Patrick Hand titles, Kalam body, alternating pastel accent strips
- how_it_works: 35%/65% timeline grid (1-col <768px); left column vertical dashed/irregular black line (`stroke-dasharray` SVG or `border-left: 3px dashed #1A1A1A`) connecting `.step-circle` badges; horizontal curved SVG arrows to right-column `.content-box` items (crumpled-corner screenshot placeholders + Caveat annotations); vertical arrows between steps
- testimonials: sticky-note cards (`rotate(-1.5deg)` / `rotate(1deg)`), Caveat quotes, Patrick Hand attribution
- pricing: 3 tiers; middle tier with stronger pastel bg + rotated "Most Popular" sticky badge; per-tier `.btn` CTA
- faq: `<details>`/`<summary>` or ARIA accordion with `aria-live` state announcements
- cta: stronger `#A5D8FF` or `#FADADD` box, email `.input-group`, primary `.btn`
- footer: secondary links, theme toggle, small doodle divider, Patrick Hand copyright

## DO / DONT
- do: keep inline SVGs strictly to 40-80px organic stroke doodles and timeline connector arrows; apply 5-8% CSS-only noise overlay over `#F9FAFB`; render Expo markers & eraser at frame base
- dont: use `#ffffff`, external noise image files, local icon files, or soft/blurred shadows
