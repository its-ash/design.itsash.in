# THEME: Mallsoft
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: vaporwave subgenre (2014-present) evoking dead shopping malls, after-hours skylights, muzak nostalgia, faded 90s retail teal/beige haze, fountains, food courts, plastic plants, marquee gold; melancholic yet crisp and legible
- brand: evocative English mallsoft copy ("The food court is quiet now", "Muzak for the modern drift", "Level 2 · Next to the Fountain"); no lorem ipsum

## TOKENS
- light: derived sunlit 90s mall atrium; `--bg-primary` beige/teal near-white (`#f1ead9` or `#e8e2d2`, never `#ffffff`; `#fefefe` only if near-white surface needed); dark teal text (`#2f3b3a`); re-tuned `--bg-image` skylight gradient, `--haze-fill`, and `--tile-line` rgba for light surface contrast
- dark: source foundation; `--bg-primary: #2f3b3a`; `--text-primary: #f1ead9`; `--primary: #d98fae` (paired with `#2a2018` text on `.btn--primary`); `--secondary: #6fb8ae`; `--color-fountain: #7fa39c`; `--color-marquee: #e0b060`; plus `--bg-secondary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`, `--color-surface`; textures `--bg-image` (radial skylight gradient), `--haze-fill` (teal/pink haze wash), `--tile-line` (floor-tile grid)
- shape: `--radius-sm: 3px`; `--radius-md: 6px`; `--radius-lg: 10px`; `--radius-pill: 999px`; `--shadow-sm`; `--shadow-md`; `--shadow-lg`; `--shadow-haze: inset 0 0 40px rgba(217,143,174,0.10)`; `--spacing-gap`, `--space-1`..`--space-24`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast: 0.15s`; `--transition-normal: 0.25s`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `prefers-reduced-motion` disables transforms, transitions, haze, and shimmer

## TYPOGRAPHY & ICONS
- fonts: Google Fonts substitutes for Century Gothic / Copperplate: `--font-sans` **Jost** or **Questrial**; `--font-display` **Marcellus** or **Cormorant Garamond**; `--font-mono` **Space Mono** or **IBM Plex Mono**
- scale: fluid mall-signage display scale + legible body
- icons: Google Material Symbols Outlined; glyphs `water_drop`/`waves` (fountain), `storefront`, `restaurant` (food court), `local_florist`/`potted_plant` (mall plants), `store`, `local_mall`, `volume_up` (muzak), `star`, `check`, `expand_more`, `dark_mode`, `light_mode`, `error`, `close`

## COMPONENT OVERRIDES
- btn: `--radius-pill`, min 44x44; hover `filter: brightness(1.08)` + shadow shift; `:focus-visible` 2px `--secondary` outline + 2px offset; active `scale(0.97)`; `.btn--primary` uses `--primary` (`#d98fae`) + `#2a2018` text; `.btn--ghost`, `.btn--danger` distinct in both modes
- card: `background: var(--haze-fill), var(--color-surface)`; `1px solid var(--border-default)`; `--radius-lg`; `box-shadow: var(--shadow-md), var(--shadow-haze)`; hover `translateY(-2px)` + shadow shift
- other: inputs repeat `--haze-fill` and `--tile-line`, focus `box-shadow: 0 0 0 3px rgba(111,184,174,0.25)`; FAQ uses `<button>` accordion (`aria-expanded`, `aria-controls`, `role="region"`, `aria-labelledby`, max-height/opacity CSS transitions); optional "View full plan details" pricing modal

## SECTIONS
- header: `.nav` repeating `--haze-fill` + `--tile-line`; theme toggle (`dark_mode`/`light_mode`)
- hero: layered radial `--bg-image` skylight gradient + soft vignette; atmospheric copy + CTAs
- features: 3 cards with thematic icons (`water_drop`/`waves`, `restaurant`, `local_florist`/`potted_plant`, `volume_up`)
- how_it_works: 3 steps
- testimonials: cards with `star` icons and CSS shimmer skeleton support
- pricing: 3 `.pricing__tier` cards with `check` icons; optional plan-details modal
- faq: ARIA `<button>` accordion (`.faq__panel`) with `expand_more` icon + `.card--empty` fallback
- cta: email form with `<label>`, `.input`, `aria-live="polite"` error container, loading/success/error button states
- footer: secondary links + newsletter signup form

## DO / DONT
- do: repeat `--haze-fill` and `--tile-line` on nav, cards, inputs; use provided dark tokens as dark theme foundation and derive sunlit light mode; follow BEM (`.btn--primary`, `.card__title`, `.pricing__tier`, `.faq__panel`)
- dont: place decorative texture behind body text at contrast-reducing opacity; use pure `#ffffff` bg; load Century Gothic/Copperplate without Google Fonts; use `onclick` inline handlers
