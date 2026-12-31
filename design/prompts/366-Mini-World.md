# THEME: Mini World
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Miniature, Isometric, Blocky, Diorama (2020s Modern / Indie Game Aesthetic, Playful & Youth); tiny toy figures, geometric blocky shapes, tilt-shift edge blur, 3D-extruded card elements, warm saturated colors; **Light-first** (daylight diorama default) with mandatory Dark mode ("Night World").
- brand: Invent a fitting playful brand name; energetic, youthful English copy.

## TOKENS
- light: `--primary: #7CB342` (Grass Green); `--secondary: #42A5F5` (Sky Blue); `--accent-sand: #FFCC80` (Warm Sand); `--accent-brick: #E57373` (Brick Red); `--accent-water: #29B6F6` (Water Blue); `--accent-wood: #8D6E63` (Wood Brown); `--bg-primary: #EDF5FD` (daylight sky tint, never `#ffffff`; `#fefefe` only if unavoidable); `--bg-secondary: #FAFAFA`; `--text-primary: #2B3A33`; `--text-secondary: #616161` (AA-safe; raw `#9E9E9E` decorative only, never body text); define `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`.
- dark: "Night World" under `@media (prefers-color-scheme: dark)` and `.dark`; deep night-sky `--bg-primary` (e.g. `#17202E`), light text, brightened green/blue accents for AA contrast, adjusted wood/stone tones.
- shape: `--radius-sm: 4px`, `--radius-md: 6px`, `--radius-lg: 8px` (blocky everywhere, never fully rounded); `--shadow-sm`, `--shadow-md`, `--shadow-extrude` (layered hard-offset toy shadow); `--spacing-gap`; `--perspective-scene: 800px`; `--z-dropdown: 1000`, `--z-modal: 2000`, `--z-toast: 3000`; 2-3px card borders.
- motion: `--transition-fast: 200ms`; `--transition-normal: 300ms`; `--ease-standard`; subtle scroll parallax, hover lift/bob keyframes; `prefers-reduced-motion` disables parallax, bobbing/float animations, and blur shifts.

## TYPOGRAPHY & ICONS
- fonts: **Fredoka** (`--font-display`) for headings and button labels; **Nunito** (`--font-base`) for body.
- scale: fluid sizing, zero horizontal overflow `>=320px`; scale down isometric scene transforms via media queries on mobile.
- icons: Google Material Symbols (Rounded variant); glyphs: `light_mode`, `dark_mode`, `star`, `check`, `expand_more`, `close`; no inline SVGs, no emoji icons.

## COMPONENT OVERRIDES
- btn: `.btn-primary` (Grass Green), `.btn-secondary` (Sky Blue), `.btn-danger` (Brick Red, distinct both themes), `.btn-ghost`; Fredoka label, chunky bottom-edge extrusion shadow; active `translateY(2px) scale(0.97)` with shadow shrink; success flips pricing CTA to check + "You're in!".
- card: `.card` (`--bg-secondary`, 2-3px `--border-default`, `--radius-md`, `--shadow-extrude`).
- other: Tailwind CDN or custom CSS `@layer`/`@apply` + single consistent convention (BEM or fixed utility set); Tilt-Shift Overlay: fixed full-viewport or per-section pseudo-elements using `filter: blur()` masked by gradients so ONLY outer edge band softens, `pointer-events: none`, below `--z-dropdown`, NEVER blurs readable text/inputs/buttons; pure-CSS decorative diorama pieces (`transform: rotateX(45deg) rotateZ(45deg)` inside `perspective: 800px`, layered gradients for terrain, CSS divs for trees/houses/clouds/figures).

## SECTIONS
- header: sticky (`--z-dropdown` awareness); CSS blocky logo mark (mini cube or Material Symbol + Fredoka wordmark), nav links (Features, How It Works, Pricing, FAQ), theme toggle; stacked col on mobile.
- hero: CSS isometric diorama scene (grass tiles, blocky trees, tiny house, mini figures, clouds via pure CSS `rotateX(45deg) rotateZ(45deg)` in `perspective: 800px`; headlines/subcopy/CTAs stay flat and legible); tilt-shift vignette on scene edges, layered terrain gradients, subtle parallax layers, playful badge chip, Fredoka headline, `.btn-primary` "Start Building" + `.btn-secondary` "See How It Works".
- features: 3 cards; Material Symbol inside blocky colored tile (rotating green/blue/sand), title, playful copy; hover card lift + icon bob.
- how_it_works: 3 steps with numbered blocky badges (1, 2, 3) as extruded tiles connected by dashed CSS road path (horizontal desktop, vertical mobile); icon, title, short copy.
- testimonials: 3 cards; blocky CSS gradient avatars with initials, name + role, `star` ratings with accessible text/`aria-label` (never color-only), playful quote.
- pricing: 3 extruded diorama cards; middle tier highlighted ("Most Popular" sand badge, accent border, elevated shadow); `check` feature lists, CTAs demo loading -> success.
- faq: 5-6 `<details>/<summary>` or button ARIA accordion items, rotating `expand_more`, playful English Q&As.
- cta: full-width layered gradient terrain diorama panel, bold Fredoka headline, email `.input-group` + primary btn -> `--text-success` confirmation (`aria-live`).
- footer: Wood Brown-tinted band (dark-adjusted); Product, Company, Support link groups; Material social icons (`aria-label`), copyright.

## DO / DONT
- do: restrict isometric 3D transforms to decorative elements while keeping text/CTAs flat; restrict tilt-shift blur to outer edges; scale down isometric transforms on mobile.
- dont: use pill border radii on blocky cards/buttons (`border-radius: 4px-8px`); use `#ffffff` or raw `#9E9E9E` for body text; blur readable text or interactive controls; use inline SVGs or external diorama images.
