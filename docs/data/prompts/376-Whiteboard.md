# THEME: Whiteboard
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Clean, collaborative, marker-style, hand-drawn brainstorm aesthetic (Playful & Youth)
- brand: collaborative sketching/brainstorm platform; playful youth-oriented English copy ("Sketch ideas together", "Scribble. Share. Ship.")

## TOKENS
- light: default (`:root`); `--primary: #2C2C2C` (Marker Black); `--secondary: #1565C0` (Marker Blue); `--bg-primary: #FEFEFE` (Board White); `--bg-secondary: #FFF9C4` (Highlight Yellow); `--text-primary: #2C2C2C`; `--text-secondary: #1565C0`; `--text-success: #388E3C`; `--text-error: #D32F2F`; `--border-default: #2C2C2C`; `--border-error: #D32F2F`; `--border-success: #388E3C`; `--marker-red: #D32F2F`; `--marker-green: #388E3C`; `--marker-orange: #F57C00`
- dark: exception clause (minimal `.dark` tokens only to preserve architecture: `--bg-primary: #1E1E1E`, `--text-primary: #FEFEFE`, darkened sticky notes); do NOT render a visible theme toggle and do NOT auto-switch via `prefers-color-scheme`
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px` (keep radii small so hand-drawn borders look irregular, not rounded-rect); `--shadow-sm: 2px 2px 5px rgba(0,0,0,0.1)`; `--shadow-md: 4px 6px 12px rgba(0,0,0,0.12)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 10`; `--z-modal: 100`; `--z-toast: 200`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: `--font-heading: 'Architects Daughter'` (headings); `--font-base: 'Patrick Hand'` (body)
- scale: Marker Black headings with underlined/highlighted keywords in Marker Blue/Red/Green/Orange and `--bg-secondary` marker-swipe highlight (`linear-gradient` on a `mark`-styled span class)
- icons: Google Material Symbols; exception: one single inline `<svg>` `<defs>` filter `#sketchy` (`feTurbulence` + `feDisplacementMap`) referenced via `filter: url(#sketchy)` in CSS; no other inline SVGs or icon files

## COMPONENT OVERRIDES
- btn: sketchy 2px border; `.btn--primary` Marker Blue `#1565C0` fill, Board White `#FEFEFE` text; secondary transparent + Marker Black border; `.btn--danger` Marker Red `#D32F2F`; hover brightness + `--shadow-sm`; focus `outline: 3px dashed var(--secondary)`; active `scale(0.97)`
- card: `.sticky-note` look with `--bg-secondary` (`#FFF9C4`) or low-opacity tints of `--marker-green`/`--marker-orange`/`--marker-red`, rotations (`rotate(1deg)` / `rotate(-2deg)` / `rotate(3deg)`), `--shadow-sm` pinned effect, 2px/3px sketchy borders (`filter: url(#sketchy)`); hover `translateY(-2px)` + shadow lift; `:focus-within` shifts border to `--secondary`
- other: clean custom CSS only (no Tailwind); sticky-note columns may use `align-items: flex-start`; forms use dashed focus ring; FAQ `<details>`/`<summary>` or ARIA accordion with hand-drawn `+` rotating to `×`

## SECTIONS
- header: smooth-scroll nav links; NO theme toggle
- hero: `#FEFEFE` background with dot-grid (`radial-gradient(#2C2C2C 1px, transparent 1px)` at ~24px intervals, ~8% opacity); outer whiteboard-frame border + shadow on page container; marker-swipe highlighted `Architects Daughter` headline
- features: 3 sticky-note `.card` items with alternating rotations and marker tint variants
- how_it_works: 3 steps linked by dashed hand-drawn connector lines (`border-top: 2px dashed` or curved pseudo-elements)
- testimonials: pinned sticky-note quote cards
- pricing: 3 sticky-note tier cards
- faq: accordion with optional search input and rotating `+` to `×` indicator
- cta: email capture `.input-group`
- footer: secondary links; stacks below 768px

## DO / DONT
- do: vary border thickness (2px/3px) with `filter: url(#sketchy)` to mimic marker pressure; pair marker colors with icons/text; disable rotations, shimmer, and displacement animations under `prefers-reduced-motion`
- dont: render a visible theme toggle or auto-switch on `prefers-color-scheme`; load Tailwind; use large border-radii; add any inline SVG besides the single `#sketchy` `<defs>` filter
