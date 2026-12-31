# THEME: Conceptual Sketch / Doodle Art
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: hand-drawn, playful, spontaneous notebook aesthetic; ruled/grid paper, sketchy offset drop lines, marker swashes, slight tilt rotations
- brand: Fictional English creative sketching / idea-capture product; playful notebook tone; no lorem ipsum

## TOKENS
- light: `--bg-primary: #FAFAF5` (Notebook White); `--bg-secondary: #FEFEFE` (paper card surface, never `#ffffff`); `--text-primary: #1A1A1A` (Ink Black); `--text-secondary: #4A4A4A` (Pencil Grey); `--primary: #4A90D9` (Sketch Blue); `--secondary: #FFF176` (Highlighter Yellow); `--accent-yellow: #FFF176`; `--accent-red: #EF5350`; `--accent-green: #66BB6A`; `--accent-orange: #FFA726`; `--text-success: #66BB6A` (Doodle Green); `--text-error: #EF5350` (Marker Red); `--border-default: #4A4A4A`; `--border-success`; `--border-error`
- dark: dark paper background (e.g. `#1E1E1A`) with light text (`#FAFAF5`); brightened marker accents for contrast; notebook paper lines/grid adapt to faint light-grey lines on dark paper; under `.dark` and `@media (prefers-color-scheme: dark)`
- shape: `--radius-sm: 4px; --radius-md: 10px; --radius-lg: 18px`; asymmetric hand-drawn corners (`255px 15px 225px 15px / 15px 225px 15px 255px`) with `2px solid var(--border-default)`; `--shadow-sm`, `--shadow-md` as offset solid drop lines (e.g. `4px 4px 0 var(--border-default)`); `--spacing-gap`; breakpoints ~480/768/1024px; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast: 0.15s; --transition-normal: 0.3s; --ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `@keyframes wiggle` (`rotate: -1deg -> 1deg -> 0`, ~0.3s via `.wiggle-hover`)

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Caveat', cursive` (handwritten headings); `--font-base: 'Patrick Hand', cursive` (readable handwriting body)
- scale: fluid sizing across ~480/768/1024px breakpoints; large Caveat headlines, Patrick Hand body
- icons: Google Material Symbols (`dark_mode`/`light_mode`, `expand_more`, `check`, error/close icons). THEME EXCEPTION: decorative hand-drawn wavy/irregular borders, squiggly underlines, doodle arrows, scribbles/stars/circles allowed as reusable CSS data-URI or `aria-hidden="true"` `<svg>` decorations only (never for UI icons)

## COMPONENT OVERRIDES
- btn: hand-drawn asymmetric border, slight rotation; hover triggers `.wiggle-hover` + offset shadow shift (`4px 4px 0` -> `6px 6px 0`); focus 3px dashed sketch outline in `--primary`; `.btn-primary` Sketch Blue fill + white text; `.btn-danger` Marker Red fill; secondary paper bg + pencil border
- card: `--bg-secondary` with subtle grid texture; hand-drawn border; alternating `transform: rotate(-1deg)` / `rotate(1deg)` (`<=1.5deg`, no overlap/clipping); offset sketch shadow; hover `translateY(-2px)` + larger shadow + card icon wiggle; focus-within thickens/highlights border; doodle-style empty fallback (Material Symbol + guidance)
- other: notebook paper backdrop (`repeating-linear-gradient` horizontal lines every ~32px in faint pencil grey/blue + vertical red left margin line, or grid-paper variant on alternate sections); highlighter swash (`linear-gradient` or skewed yellow span behind key words); squiggly SVG/CSS underlines on headings; FAQ via `<details>`/`<summary>` sketch cards with hand-rotated `expand_more` chevron; inputs have hand-drawn borders, paper bg, dashed sketch focus ring; Tailwind CDN or `@layer`/`@apply` mapped to tokens, BEM classes (`.card__title`, `.card--featured`, `.btn--primary`)

## SECTIONS
- header: handwritten wordmark logo, nav links, `dark_mode`/`light_mode` toggle (`aria-label="Toggle dark mode"`)
- hero: notebook-paper backdrop; large Caveat headline with yellow highlighter swash on key phrase; Patrick Hand subheading; primary + secondary CTAs; hand-drawn doodle arrows (`aria-hidden="true"`) pointing at CTA; scattered scribble/star/circle doodles
- features: 3 cards, each with Material Symbol inside hand-drawn circle, title, description
- how_it_works: 3 numbered steps with doodle-circle numbers connected by dashed hand-drawn path/arrow
- testimonials: 3 quote cards with hand-drawn quote marks, fictional names/roles, star doodles
- pricing: 3 tiers (Free / Pro / Team); green `check` Material Symbols; middle tier scaled slightly larger with hand-drawn "Most Popular" star doodle badge in Highlighter Yellow + doodle arrow
- faq: 5-6 real Q&A items in `<details>`/`<summary>` sketch cards
- cta: full-width section with highlighter background swash, headline, button, newsletter input group
- footer: secondary links (About, Contact, Privacy, Terms, Material Symbol social icons), copyright, small doodle decoration

## DO / DONT
- do: keep card rotations `<=1.5deg` alternating +-1deg without overlap or clipping; mark all decorative SVGs `aria-hidden="true"`; adapt notebook lines for dark mode
- dont: use `#ffffff` (use `#FEFEFE`), inline functional SVG icons, or local icon files
