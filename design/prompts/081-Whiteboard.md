# THEME: Whiteboard
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: physical dry-erase whiteboard and pinned sticky notes, playful hand-drawn marker sketches, irregular ink strokes
- brand: collaborative brainstorming / visual planning ("Sketch ideas together", "From sticky note to shipped plan"); realistic English copy, no lorem ipsum

## TOKENS
- light: `--primary: #1565C0` (Marker Blue); `--secondary: #2C2C2C` (Marker Black); `--bg-primary: #FEFEFE` (Board White, never `#ffffff`); `--bg-secondary: #FFF9C4` (Highlight Yellow, sticky notes/highlights); `--text-primary: #2C2C2C`; `--text-secondary: #5C5C5C`; `--text-success: #388E3C` (Marker Green); `--text-error: #D32F2F` (Marker Red); `--border-default: #2C2C2C`; `--border-error: #D32F2F`; `--border-success: #388E3C`; accents `--marker-red: #D32F2F`, `--marker-green: #388E3C`, `--marker-orange: #F57C00`, `--marker-blue: #1565C0`, `--highlight: #FFF9C4`
- dark: "chalkboard at night" via `.dark` class + `@media (prefers-color-scheme: dark)` + `localStorage`; `--bg-primary: #1E1E1E`; `--bg-secondary: #2C2C2C`; `--text-primary: #FEFEFE`; `--text-secondary: #B0B0B0`; light border strokes; sticky notes muted dark yellow `#4E4A2E` with light text; lightened marker colors (e.g., `--marker-blue: #64B5F6`); toggle styled as small hand-drawn "moon/sun" note
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px` (small radii for hand-drawn irregularity); `--shadow-sm: 2px 2px 5px rgba(0,0,0,0.1)`; `--shadow-md: 4px 6px 12px rgba(0,0,0,0.15)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`, `--z-modal: 2000`, `--z-toast: 3000`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Patrick Hand` (`--font-base`, body) + `Architects Daughter` (`--font-heading`, headings); headings alternate marker colors (`--marker-blue`, `--marker-red`, `--marker-green`, `--marker-black`) per section; `text-decoration: underline wavy` for hand-underlined emphasis
- scale: fluid `clamp()` sizing, zero horizontal overflow
- icons: Google Material Symbols exclusively (no inline SVG icons); exception: single hidden SVG `<filter id="sketch-border">` (`feTurbulence`/`feDisplacementMap`) placed once in document and referenced only from CSS `filter: url(#sketch-border)`

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--secondary`, `.btn--danger`; hand-drawn `2px-3px` sketch border; focus ring using `--marker-blue`; `.btn--danger` uses marker-red border + tint
- card: `.card`, `.sticky-note` (`background-color: var(--highlight)`, `--shadow-sm`, `.sticky-note--tilt-1` `rotate(1deg)`, `--tilt-2` `rotate(-2deg)`, `--tilt-3` `rotate(3deg)`, CSS `::before` tape strip or pin dot); hover combines `translateY(-2px)` with existing tilt rotation + `--shadow-md`; focus-within border shifts to `--marker-blue`; vary `2px` vs `3px` borders for marker weight variation
- other: clean custom CSS (no Tailwind); reusable classes `.btn`, `.card`, `.sticky-note`, `.input-group`, `.section`, `.connector`; BEM naming (`.card__title`, `.card--highlighted`); `body` uses dot-grid `radial-gradient(circle, #D0D0D0 1px, transparent 1px)` at ~24px intervals; main container gets `--shadow-md` board edge shadow; optional modal (FAQ "contact us" or pricing details) if present

## SECTIONS
- header: nav + small hand-drawn "moon/sun" sticky-note theme toggle (`aria-pressed`, `aria-label`)
- hero: `Architects Daughter` headline with marker-colored accent words & wavy underline, subheadline, primary CTA, small cluster of tilted sticky notes as decorative/feature callouts
- features: 3 `.card` / `.sticky-note` pinned notes with Material Symbols icons, alternating tilts, marker-colored borders
- how_it_works: 3 steps with hand-drawn circled numbers via CSS, joined by CSS sketch connector lines (dashed `border-top` with `#sketch-border` filter; stacks vertically on mobile)
- testimonials: 3 sticky-note quote cards with varied rotations and marker-color accents
- pricing: 3 tiers; middle tier highlighted (`--highlight` yellow bg, thicker border, slight scale/tilt); Material `check` feature lists + CTA
- faq: native `<details>`/`<summary>` elements with hand-drawn sketch borders, CSS open/close transitions, marker-style expand indicator
- cta: full-width `--highlight` band with bold marker headline, primary button, and email capture `.input-group` (in CTA or footer)
- footer: styled as bottom edge of whiteboard; secondary links, Material Symbol social row, copyright

## DO / DONT
- do: combine sticky-note rotation with `translateY(-2px)` on hover; disable tilts, transforms, and shimmer under `prefers-reduced-motion`; vary `2px`/`3px` marker borders with `#sketch-border` filter
- dont: use large rounded radii; use inline SVG icons (only the single hidden `<filter id="sketch-border">` definition is permitted); use `#ffffff` (use `#FEFEFE`)
