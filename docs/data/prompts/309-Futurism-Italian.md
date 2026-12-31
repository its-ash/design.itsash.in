# THEME: Italian Futurism (Futurismo, 1909-1944)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1909-1944 Italian Futurism (*parole in liberta* / words-in-freedom); explosive dynamic typography, speed, machines, motion lines, diagonal compositions, chaotic mixed-size type in the lineage of Marinetti's *Zang Tumb Tumb* and Fortunato Depero posters; category Art & Illustration (type/CSS/icons only)
- brand: Original English Futurist machine-and-speed copy ("VELOCITY!", "THE ENGINE OF TOMORROW", "FASTER. LOUDER. BRIGHTER."); uppercase, exclamatory; no historical text quotes, no lorem ipsum

## TOKENS
- light: `:root`: `--bg-primary: #efe6d8` (aged cream, never pure white; `#fefefe` only if near-white needed); `--bg-secondary: #f7f1e6`; `--bg-surface-strong: #e9ddc7`; `--primary: #c81d1d` (Futurist red); `--secondary: #1c1c8a` (mechanical blue); `--text-primary: #171512`; `--text-secondary: #4c4640`; `--border-default: #171512`; `--text-success: #1e6b3c`; `--border-success: #1e6b3c`; `--text-error: #8f1414`; `--border-error: #8f1414`; `--speed-lines: repeating-linear-gradient(115deg, rgba(23,21,18,0.05) 0 2px, transparent 2px 22px)` (applied to `body`, nav, cards)
- dark: `.dark` on `<html>` (mandatory with `localStorage`, `prefers-color-scheme` fallback, and header toggle): `--bg-primary: #171512`; `--bg-secondary: #221d17`; `--bg-surface-strong: #2b251d`; `--text-primary: #efe6d8`; `--text-secondary: #b3a892`; `--primary: #e63946`; `--secondary: #8a93e8`; `--border-default: #efe6d8` (keeps hard shadows visible); `--text-success: #6fbf73`; `--text-error: #ff8a80`; `--speed-lines: repeating-linear-gradient(115deg, rgba(239,230,216,0.06) 0 2px, transparent 2px 22px)`; flip primary-button label to `#171512` if cream on `#e63946` fails AA
- shape: `--radius-sm: 0px`; `--radius-md: 0px`; `--radius-lg: 0px`; `--radius-pill: 999px` (badges only); `--shadow-sm: 3px 3px 0 var(--border-default)`; `--shadow-md: 6px 6px 0 var(--border-default)`; `--shadow-lg: 10px 10px 0 var(--border-default)` (zero-blur poster shadows); `--space-1..--space-24`: 4/8/12/16/24/32/48/64/96px; `--spacing-gap: 16px`; `--z-dropdown: 1000`; `--z-modal: 1100`; `--z-toast: 1200`; `--tilt-heading: rotate(-2.5deg)`; `--tilt-badge: rotate(3deg)`
- motion: `--transition-fast: 120ms`; `--transition-normal: 240ms`; `--ease-standard: cubic-bezier(0.7, 0, 0.2, 1)`; `scroll-behavior: smooth` + `scroll-padding-top`; reduced motion disables transitions, spinner/marquee animations, and smooth scroll (static tilts remain)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Anton` (`--font-display: 'Anton', 'Impact', sans-serif`, stand-in for Bifur/Impact); `Jost` (`--font-sans: 'Jost', 'Futura', Arial, sans-serif`); `--font-mono: ui-monospace, monospace` (machine labels)
- scale: `--text-xs..--text-5xl`: 0.75 / 0.875 / 1 / 1.125 / 1.5 / 2.1 / 2.9 / 4 / 5.4rem; alternating tilts +-1deg to +-4deg on hero/step numerals
- icons: Google `Material Symbols Outlined`; glyphs: `bolt`, `precision_manufacturing`, `rocket_launch`, `check`, `expand_more`, `format_quote`, `dark_mode`, `light_mode`

## COMPONENT OVERRIDES
- btn: uppercase `--font-display`, 2px `--border-default`, `--shadow-sm`, `0px` radius; hover poster lift `translate(-2px, -2px)` + `--shadow-md`; active stamp `translate(0,0)` + `--shadow-sm` (or `scale(0.97)`); focus-visible `3px solid var(--secondary)` offset 2px; `.btn--danger` distinct in both themes
- card: `--bg-secondary` + `--speed-lines` texture, 2px `--border-default`, `--shadow-md`, `--space-6` padding, `0px` radius; hover `translateY(-2px)` + `--shadow-lg`; focus-within `--secondary` border; `.card--skeleton` & `.card--empty` defined
- other: BEM exclusively (`.btn--primary`, `.card__title`, `.pricing-card--featured`); `.badge` pill with `--tilt-badge`; optional `aria-hidden="true"` CSS marquee onomatopoeia strip (`"ZANG * TUMB * TUMB * VROOM *"`) between sections, paused on reduced motion; `script.js` applies `.dark` at top of file

## SECTIONS
- header: sticky `.nav` with `--speed-lines`; tilted display wordmark; anchor links + theme toggle + `.btn--primary`; wrap/stack on mobile
- hero: words-in-freedom `h1` across multiple lines at mixed `--text-3xl..--text-5xl` sizes & alternating rotations, individual words colored `--primary`/`--secondary`; tilted `.badge` kicker; `--text-secondary` subhead (~34ch max); `.btn--primary` "START THE ENGINE" + secondary "SEE HOW IT WORKS"; `--speed-lines` backdrop; optional oversized `aria-hidden` icon/numeral cluster
- features: `--tilt-heading`; 3 `.card`s (`bolt`, `precision_manufacturing`, `rocket_launch` inside tilted square badges, slightly tilted display titles, 2-3 sentence copy)
- how_it_works: 3 steps with giant `--text-5xl` numerals (`01`/`02`/`03`) in alternating tilts and `--primary`/`--secondary` colors, connected by diagonal CSS motion lines (borders/gradients, no SVG)
- testimonials: 3 quote cards tilted alternately (+-1.5 to 3deg); typographic monogram `.badge` (initials only), name + role in `--text-secondary`, `aria-hidden` `format_quote`
- pricing: 3 `.card` tiers with tilted display titles, large display prices, 4-5 `check` rows, CTAs; middle `.pricing-card--featured` uses `--primary` treatment or 3px border + `--shadow-lg` + `translateY(-4px)` desktop + tilted `"MAXIMUM VELOCITY"` badge
- faq: 5-6 Q&As under tilted heading (`<button aria-expanded>` + rotating `expand_more` or `<details>/<summary>`)
- cta: explosive mixed-size/rotated display headline; email `.input-group` + `.btn--primary` (regex validation -> 1s `.btn--loading` -> `.btn--success` `"THE ENGINE IS YOURS - CHECK YOUR INBOX"`)
- footer: `--bg-secondary`, 3px top border; 3-4 secondary link columns (Product, Company, Resources, Legal), tilted wordmark repeat, copyright

## DO / DONT
- do: enforce `0px` radii (except pill `.badge`), zero-blur hard shadows, `--speed-lines`, and `--tilt-heading`/`--tilt-badge`; use BEM everywhere
- dont: never use raster images/photos, blurred shadows, SVGs, or historical Futurist source texts
