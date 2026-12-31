# THEME: Resume Journey: Oregon Trail
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1980s-90s educational 8-bit retro game; personal career/resume journey along a winding pixel trail where each section is a milestone stop; parallax landscape, terminal typography, square pixel frames; "Day on the Trail" (light) / "Night on the Trail" (dark)
- brand: fictional persona (e.g. "Avery Wagoner - Senior Frontend Engineer") with plausible dates, milestones, quotes, prices; zero lorem ipsum

## TOKENS
- light: `--primary: #8B4513` (Trail Brown, text `#FEFEFE`); `--secondary: #556B2F` (Prairie Green, text `#FEFEFE`); `--bg-primary: #F2E8D5` (sun-bleached parchment, never `#FFFFFF`); `--bg-secondary: #D2B48C` (Wagon Tan); `--text-primary: #1A1A1A`; `--text-secondary: #6B4423`; `--text-success: #556B2F`; `--text-error: #C62828` (Ember Red); `--border-default: #8B4513`; `--border-success: #556B2F`; `--border-error: #C62828`; `--accent: #DAA520` (Dust Yellow); `--info: #4682B4` (River Blue); `--sky: #87CEEB`
- dark: `html.dark` + `@media (prefers-color-scheme: dark)`; `--primary: #FF8C00` (Campfire Orange, text `#1A1A1A`); `--secondary: #6B8E3D` (Lantern Green, text `#1A1A1A`); `--bg-primary: #1A1A1A` (Night Black); `--bg-secondary: #26211B` (charred timber); `--text-primary: #F2E8D5`; `--text-secondary: #D2B48C`; `--text-success: #9CC069`; `--text-error: #FF7A70`; `--border-default: #D2B48C`; `--border-success: #9CC069`; `--border-error: #FF7A70`; `--accent: #DAA520`; `--info: #7EB3D9`; `--sky: #0E1420` (night sky + CSS radial-gradient starfield)
- shape: `--radius-sm: 0`; `--radius-md: 0`; `--radius-lg: 0` (square pixel aesthetic only); retro frame `3px solid var(--border-default)`; `--shadow-sm: 2px 2px 0 #000`; `--shadow-md: 4px 4px 0 #000`; `--spacing-gap: 1.5rem`; `--z-dropdown: 10`; `--z-header: 50`; `--z-modal: 100`; `--z-toast: 200`
- motion: `--transition-fast: 120ms`; `--transition-normal: 200ms`; `--ease-standard: steps(4, end)`; `@keyframes scroll-trail` animates dash `background-position`; `prefers-reduced-motion` disables parallax, marching trail, wagon travel, shimmer, cursor blink, and smooth scroll (parks wagon at first waypoint)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-display: 'Press Start 2P'` (headings, buttons, badges, prices, dates, questions); `--font-base: 'VT323'` (body/terminal copy, base `>=1.25rem`)
- scale: button label ~`0.75rem` Press Start 2P; body VT323 `>=1.25rem`
- icons: Google Material Symbols (`hiking`, `flag`, `terrain`, `landscape`, `local_fire_department`, `water_drop`, `inventory_2`, `workspace_premium`, `military_tech`, `check_circle`, `error`, `close`, `menu`, `light_mode`, `dark_mode`, `mail`, `arrow_forward`, `expand_more`, `star`); `image-rendering: pixelated` on any `img`/sprite container

## COMPONENT OVERRIDES
- btn: `3px solid var(--border-default)`, `--shadow-md`, square corners, `var(--font-display)` ~`0.75rem`; hover brightness + shadow grows (`4px -> 6px`); `:focus-visible` `3px solid var(--accent)` + `3px` offset; active `scale(0.97)` + optional shadow-collapse press; loading stepped `steps()` CSS pixel-block spinner; `.btn--primary`, `.btn--secondary`, `.btn--danger`
- card: `background: var(--bg-secondary)`, `3px solid var(--border-default)`, `--shadow-md`, square; hover shadow grows or `translateY(-2px)`; focus-within border `var(--accent)`; `.card--skeleton` `repeating-linear-gradient` shimmer (~600ms testimonial load); `.card--empty` pixel-framed slot + `?` / icon + "Undiscovered milestone - keep scrolling the trail"
- other: Tailwind layout utilities + `@layer` custom pixel CSS in `style.css`; blocks `.btn`, `.btn--primary`, `.btn--secondary`, `.btn--danger`, `.card`, `.input-group`, `.stat-bar`, `.waypoint`, `.dialog-box`; `localStorage` key `trail-theme`; themed `html` bg prevents pre-JS flash; JS sets `--wagon-y`/parallax custom properties only (rAF-throttled, no inline `style.transform`)

## SECTIONS
- header: sticky `--bg-secondary`, 3px bottom border; "RESUME TRAIL" logo (Press Start 2P); links (Supplies / The Trail / Travelers / Depot / Guide); Day/Night toggle (`light_mode`/`dark_mode`); mobile `menu` drawer (`Escape` closes, focus returns)
- hero: full-height parallax (`--sky` gradient + Night radial starfield, `clip-path` mesa/mountain polygons in `--secondary`/`--primary`, foreground prairie strip, max `+-20px` parallax, disabled on reduced-motion/coarse pointers); CSS box-shadow pixel wagon sprite; `h1` Press Start 2P ("FORD THE RIVER. SHIP THE PRODUCT."); VT323 terminal sub-panel with blinking cursor; CTAs "START THE JOURNEY" + "VIEW SUPPLIES"; retro HUD strip ("CAREER HEALTH" 92% `role="progressbar"` with text label, achievement icon inventory with 1-2 locked/empty slots, "MILES TRAVELED: 12 YEARS")
- features: "TRAIL SUPPLIES"; 3 pixel cards with icon in pixel slot, Press Start 2P title, VT323 desc, segmented `repeating-linear-gradient` 8-bit `.stat-bar` animating via IntersectionObserver
- how_it_works: "THE TRAIL"; 3 milestone cards (e.g. 2016 "Independence - First Dev Role", 2019 "Chimney Rock - Senior Engineer", 2023 "Willamette Valley - Team Lead") with pixel `flag` diamond `.waypoint`, date badge, IntersectionObserver reveal, 8-bit progress `33% -> 66% -> 100%`
- testimonials: "FELLOW TRAVELERS"; 3 NPC `.dialog-box` speech cards (pixel border, Press Start 2P nameplate, icon portrait, VT323 quote); ~600ms `.card--skeleton` shimmer on load (`aria-busy`); 1 col mobile -> 3 col desktop
- pricing: "SUPPLY DEPOT"; 3 pixel crate cards ("GREENHORN", featured "WAGON MASTER" with `--accent` frame + "MOST POPULAR" badge + elevation, "TRAILBLAZER"); Press Start 2P price, `check_circle` list, `.btn` CTA
- faq: "TRAIL GUIDE"; 5-6 native `<details>/<summary>` ledger rows, rotating `expand_more`, Press Start 2P question, VT323 answer, first entry open by default
- cta: "WESTWARD, HO!"; terminal telegraph form (`.input-group`, `aria-live="polite"`, inline loading -> success/error only, no modal)
- footer: "CREDITS"; links (About, Journal, Contact, Privacy, Terms), Material Symbol social links, copyright, optional easter egg ("0 travelers lost to dysentery this season"), optional `.btn-danger` "Reset trail progress"
- extra: CSS-only winding trail spine connecting all sections via pseudo-elements (dashed 4px borders / `repeating-linear-gradient` with alternating horizontal offsets, `@keyframes scroll-trail`, diamond `flag` waypoints; straight left-gutter spine `<768px`) + traveling box-shadow pixel wagon (`--wagon-y`, hidden `<768px`)

## DO / DONT
- do: set CSS custom properties (`--wagon-y`) from JS instead of inline transforms; use CSS `clip-path`/pseudo-elements for trail and mesas; set `html` background-color for both modes
- dont: round any corners (`--radius-*` must stay `0`); use inline SVGs (choose CSS clip-path/borders over SVG path), emoji, or raster sprites; use pure `#FFFFFF`
