# THEME: Studygram / Notebook Kawaii
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Cute, organized, pastel, educational; notebook paper, felt-tip ink, highlighter markers, doodles (hearts, stars, sparkles), washi tape, sticker components, one character mascot; flat, ambient, personal (no heavy glows/3D)
- brand: Original English copy in studygram/journaling voice (e.g. "Turn your notes into something cute"); zero lorem ipsum

## TOKENS
- light: `--primary: #6FA3D2` (Soft Blue fills/borders); `--primary-ink: #3E6B99` (darkened blue text/links on light bg for AA); `--secondary: #FF9EC6` (Pink Highlight decorative/badges/washi tape); `--bg-primary: #F4F2E9` (Warm Paper); `--bg-secondary: #FBFAF3` (near-white, never `#ffffff`); `--text-primary: #2B2B2B` (Dark felt-tip ink); `--text-secondary: #8D6E54` (Brown ink); `--highlight-yellow: #F2E66B`; `--highlight-pink: #FF9EC6`; `--marker-yellow: rgba(242, 230, 107, 0.55)`; `--marker-pink: rgba(255, 158, 198, 0.45)`; `--ink-on-fill: #2B2B2B` (never flips in dark mode); `--text-success: #2E7D4F`; `--text-error: #B3261E`; `--border-default: #2B2B2B`; `--border-error: #B3261E`; `--border-success: #2E7D4F`
- dark: "Midnight Notebook"; `--bg-primary: #23211B` (dark kraft paper); `--bg-secondary: #2B2822`; `--text-primary: #F4F2E9`; `--text-secondary: #C9BFAE`; `--primary: #8FBCE6`; `--primary-ink: #A8CCEC`; `--secondary: #FFB3D1`; `--marker-yellow: rgba(242, 230, 107, 0.30)`; `--marker-pink: rgba(255, 158, 198, 0.28)`; `--text-success: #7FD6A0`; `--text-error: #FF9E8E`; `--border-default: #F4F2E9`; `--border-error: #FF9E8E`; `--border-success: #7FD6A0`; `--shadow-sm: 2px 3px 0 rgba(0, 0, 0, 0.4)`; `--shadow-md: 4px 6px 0 rgba(0, 0, 0, 0.5)`; re-tint ruled lines/markers lighter; `localStorage` key `studygram-theme`; optional 1-line `<head>` bootstrap allowed
- shape: wobbly hand-drawn radii `--radius-sm: 125px 10px 120px 10px / 10px 120px 10px 120px`; `--radius-md: 255px 15px 225px 15px / 15px 225px 15px 255px`; `--radius-lg: 375px 25px 335px 25px / 25px 335px 25px 375px`; `--shadow-sm: 2px 3px 0 rgba(43, 43, 43, 0.12)`; `--shadow-md: 4px 6px 0 rgba(43, 43, 43, 0.16)`; `2px solid var(--border-default)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 100`; `--z-modal: 1000`; `--z-toast: 1100`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.34, 1.56, 0.64, 1)` (sticker overshoot); highlighter swipe (`.highlight`/`.highlight--pink` `background-size: 0% 45%`->`100% 45%` at `0 65%` on hover/reveal); `@keyframes wobble` (`+/-0.5deg` idle/hover); `@keyframes pop-in` (scale 0.6 + rotate -6deg -> 1.05 -> settle on `.is-visible` via IntersectionObserver); doodle scroll reveal; hero ambient scanning-light translucent sheen sweep (no glow); `prefers-reduced-motion: reduce` turns wobble/pop-in/swipe/scanning-light/accordion into simple opacity changes

## TYPOGRAPHY & ICONS
- fonts: `--font-hand: 'Patrick Hand', 'Comic Sans MS', cursive` (H1, section titles, sticker badges, doodle numerals, testimonial quotes); `--font-base: 'Quicksand', 'Trebuchet MS', sans-serif` (body, buttons, forms, footer)
- scale: fluid `clamp()` typography; breakpoints ~640/768/1024px
- icons: Google Material Symbols Rounded; glyphs: `favorite`, `star`, `star_half`, `auto_awesome`, `menu_book`, `sticky_note_2`, `edit`, `check_circle`, `cancel`, `error`, `expand_more`, `dark_mode`, `light_mode`, `close`, `menu`

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--primary` + `--ink-on-fill`), `.btn--secondary` (`--bg-secondary` + ink border), `.btn--accent` (`--secondary` + `--ink-on-fill`), `.btn--danger` (error-red fill/border + icon); wobbly `--radius-md`, `2px solid var(--border-default)`; hover: brightness shift + `--shadow-sm` + `rotate(-1deg)`; focus: `outline: 2px dashed var(--primary-ink); outline-offset: 3px`
- card: `--bg-secondary`, varied wobbly `--radius-*`, 2px ink border, `--shadow-sm`, optional rotated translucent pastel washi-tape pseudo-element + sticker badge; hover `translateY(-2px)` + `--shadow-md` (+ optional 0.5deg tilt); focus-within border shifts to `--primary`
- other: no external CSS framework; native `@layer tokens, base, layout, components, utilities;`; BEM only; `.paper`/`.paper--ruled` (`repeating-linear-gradient` 1px every ~32px + fixed vertical pink margin pseudo-element); `.input-group` with wobbly radius, 2px ink border, paper fill, dashed ink focus ring; `.modal` confirmation dialog on newsletter success

## SECTIONS
- header: sticky; `--font-hand` logo, smooth-scroll anchors (Features, How It Works, Pricing, FAQ), theme toggle, mobile `menu` hamburger
- hero: ruled-paper bg + margin line; `--font-hand` H1 with animated highlighter swipe across key phrase; short subcopy; `.btn--primary` + `.btn--secondary`; sticker character mascot (pop-in + idle wobble, `aria-hidden`); doodle stars/hearts/sparkles; ambient scanning-light sweep
- features: 3 `.card`s; Material Symbol inside pastel sticker circle, `--font-hand` title with `.highlight`, body, corner doodle; staggered pop-in on scroll
- how_it_works: 3 numbered notebook entries; oversized `--font-hand` numerals (`1`, `2`, `3`) in sticker circles, Material Symbol, title + copy; dashed CSS pen-line connector on desktop, stacked on mobile; doodle scroll reveal
- testimonials: 3-4 sticky-note `.card`s with alternating `-1deg`/`+1deg` tilt, washi-tape strip, `--font-hand` quote, `--font-base` name + role, pastel circle initials avatar, filled `star`/`star_half` + visible text rating (e.g. "5/5")
- pricing: 3 tiers; middle `.card--featured` has rotated pop-in "Most Popular" sticker badge, pink highlight header, `--shadow-md`, `.btn--primary` (others `.btn--secondary`); `--font-hand` tier name, price, `check_circle` (included) + `cancel` (excluded) paired with text
- faq: 5-6 Q&As; `.faq__question` `<button>` with `aria-expanded`/`aria-controls`, `role="region"` panel, rotating `expand_more` chevron, `grid-template-rows: 0fr -> 1fr` CSS animation
- cta: full-width ruled-paper banner; big `--font-hand` headline with highlighter swipe, short copy, `.input-group` + `.btn--primary`; validation -> loading -> inline success + confirmation `.modal` (or `.is-invalid` + `aria-live`)
- footer: Product / Company / Support columns, Material Symbol social row, `--text-secondary` copyright, mini mascot doodle, smooth-scroll "back to top" link

## DO / DONT
- do: allow decorative inline SVG (`aria-hidden="true"`, `focusable="false"`, class-styled only) solely for wobbly border shapes, doodle illustrations, and character mascot; keep `--ink-on-fill` dark ink on all pastel fills in both themes
- dont: use `#ffffff` bg; use `--secondary` pink, `--highlight-yellow`, or `--primary` as text color on light backgrounds (use `--primary-ink` for blue text); use external images or inject inline JS styles
