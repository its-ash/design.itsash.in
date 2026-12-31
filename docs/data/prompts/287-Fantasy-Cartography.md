# THEME: Fantasy Cartography
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Illustrated fantasy maps, parchment with ink contours and terrain marks, serif place names, compass geometry, dashed routes, coordinate-like legends
- brand: English copy in the voice of a fantasy cartographer's guild (e.g., "Chart your world", "Every legend begins with a map"); no lorem ipsum

## TOKENS
- light: `--color-bg`/`--bg-primary`: `#e8d6ad`; `--color-surface`/`--bg-secondary`: `#f6e8c7`; `--color-surface-2`/`--bg-tertiary`: `#d8c08c`; `--color-text`/`--text-primary`: `#382b1b`; `--color-text-muted`/`--text-secondary`: `#755e3b`; `--color-primary`/`--text-success`: `#3f693f`; `--color-accent`/`--text-error`: `#a94832`; `--color-ink`/`--border-default`: `#293e48`; define `--border-success`, `--border-error`; pairing: light parchment (`#e8d6ad`/`#f6e8c7`) with `#382b1b` ink
- dark: `@media (prefers-color-scheme: dark)` + `.dark` class; bg `#1b262d`; surface `#24343d`; primary text `#e8d6ad`; muted `#b09a6e`; `--color-primary`: `#6a9a6a`; `--color-accent`: `#d4755c`; dark bg pairs with `#f6e8c7`/`#e8d6ad`
- shape: `--radius-sm: 0`; `--radius-md: 3px`; `--radius-lg: 8px`; `--radius-pill: 999px`; `--shadow-paper`: `0 1px 0 rgba(255,255,255,.5) inset, 0 8px 18px rgba(56,43,27,.18)`; `--shadow-ink`: `0 0 0 1px #382b1b`; `--shadow-sm`/`--shadow-md` derived from `--shadow-paper`; `--space-1`..`--space-24`; `--z-dropdown: 10`; `--z-modal: 100`; `--z-toast: 200`; `--contours`: `repeating-radial-gradient(ellipse at 48% 56%, transparent 0 12px, rgba(41,62,72,.16) 13px 14px, transparent 15px 23px)`
- motion: `--transition-fast: .18s`; `--transition-normal: .3s`; `--ease-standard: cubic-bezier(.2,.75,.3,1)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts; `--font-display`: `'Cormorant Garamond'` or `'Cinzel'`, serif; `--font-base`: `'EB Garamond'` or `'Inter'`; `'Courier New'`-style monospace for coordinate/legend labels (e.g., `"N 47° · E 12°"` section eyebrows)
- scale: Fluid `clamp()` display type; `--space-*` scales down on mobile; rows collapse below ~620px
- icons: Google Material Symbols only (`explore`, `map`, `route`, `terrain`, `library_books`, `navigation`, `check`, `error`); zero inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--danger` ("Decline expedition" style, distinct in both themes); hover `translateY(-2px)` + `--color-accent` shift; focus 3px `--color-accent` outline with offset; `.is-loading` uses CSS spinner or rotating `explore` icon
- card: `.card` uses `--bg-secondary` parchment, `1px` `--color-ink` border, `--shadow-paper`; hover `translateY(-2px)` + shadow shift
- other: Custom token-driven CSS (or Tailwind utilities strictly mapped to vars and `.btn`, `.card`, `.input-group`, `.nav`, `.badge`); one naming convention throughout; `.badge` uses accent border; fixed `pointer-events: none` `--contours` overlay (opacity ~.45 light, ~.25 dark) behind content

## SECTIONS
- header: Navigation bar + visible compass (`explore`) theme toggle (`localStorage` + `prefers-color-scheme`)
- hero: Coordinate mono eyebrow; headline, subcopy, primary + secondary CTA; decorative compass-rose art (CSS circles/borders + Material `explore`) and contour lines
- features: 3 `.card` items
- how_it_works: 3 numbered steps connected by dashed "route" dividers
- testimonials: 3 quotes in display serif, muted attribution, small `explore`/`route` icon
- pricing: 3 tiers; middle tier highlighted with `--color-primary` border + "Most Popular" `.badge`
- faq: 5-6 animated accordion items (`max-height` or grid-rows; `Esc` collapses)
- cta: Final CTA with newsletter `.input-group`
- footer: Secondary links and compass theme toggle

## DO / DONT
- do: Enforce >=4.5:1 contrast in both light and dark modes; apply `--contours` overlay behind elevated parchment cards/nav; keep coordinate-style mono eyebrows
- dont: Mix naming conventions; use inline CSS, inline SVGs, local icon files, or lorem ipsum
