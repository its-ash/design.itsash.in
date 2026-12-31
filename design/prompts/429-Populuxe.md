# THEME: Populuxe
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1950s-early 1960s Atomic-Age consumer optimism; two-tone pastel blocking (turquoise/pink/coral/mint) on warm cream trimmed in chrome silver; atomic starburst and boomerang accents used sparingly as optimistic punctuation; bold italic wedge display type evoking tailfins and forward motion (ref: 1950s Frigidaire/Chevrolet ads, Googie signage, boomerang Formica)
- brand: fictional product with English copy in authentic 1950s advertising voice ("Push-button easy!", "The shape of tomorrow", "The Future, Today!")

## TOKENS
- light: `--color-bg:#f4ede0`; `--color-surface:#fffaf3`; `--color-surface-2:#ffe3ec` (pink pastel); `--color-text:#2b2320`; `--color-text-muted:#6b5f56`; `--color-primary:#ff6f61` (coral); `--color-accent:#1fb5a3` (turquoise); `--color-chrome:#c8ccd0`; `--color-gold:#d4af37`; `--text-success`, `--text-error`; near-white `#fefefe` (never pure white); `--starburst` (conic-gradient motif); `--boomerang-sweep` (two-tone card blocking)
- dark: mandatory (`@media (prefers-color-scheme:dark)` + `.dark` on `<html>`, `localStorage`, validate WCAG AA); suggested palette: deep warm charcoal `#1e1a17`/`#2b2320` surfaces, `--color-primary:#ff8a7d` (coral), `--color-accent:#3fd0bd` (turquoise), `--color-surface-2:#4a2e38` (pink), `--color-chrome:#9aa0a6`
- shape: `--radius-*`, `--radius-lg`, pill button radius; `--shadow-chrome` (double chrome ring + drop shadow); `--shadow-starburst`; `--space-*`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--ease-standard`, `--transition-fast`, `--transition-normal`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`; `--font-display`: geometric/wedge display face (`Jost` bold italic recommended, or `Righteous`/Monoton-adjacent); `--font-base`: `Jost` or `Poppins`
- scale: `--text-*` tokens; display headings use bold italic with slight negative letter-spacing/skew for tailfin forward motion
- icons: Google Material Symbols only (`rocket_launch`, `star`, `bolt`, `check_circle`, `arrow_forward`, `error`)

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--danger`; pill radius, `--shadow-chrome`, italic bold type; `.btn--primary` reuses `--shadow-chrome` / `--shadow-starburst`; hover `translateY(-2px)` + shadow shift; `:focus-visible` 2px `--color-accent` outline with 3px offset
- card: `.card` with two-tone pastel blocking via `--boomerang-sweep`, chrome trim shadow, `--radius-lg`; hover `translateY(-2px)` + shadow shift; `:focus-within` highlights chrome border
- other: clean custom CSS (no framework), consistent BEM (`.btn`, `.btn--primary`, `.btn--danger`, `.card`, `.input`, `.badge`, `.nav`, `.section`, `.footer`)

## SECTIONS
- header: sticky chrome-trimmed `.nav` with logo, section links, theme toggle (`aria-pressed`, `aria-label`), primary CTA
- hero: two-tone pastel blocking (`--boomerang-sweep`), wedge display `h1`, subcopy, dual CTAs, one decorative `--starburst` (`aria-hidden="true"`), chrome-framed visual panel, gold `.badge` ("The Future, Today!" style)
- features: 3 `.card`s in responsive flex row with Material icon, title, copy; alternating pastel blocking (pink / mint / turquoise tints)
- how_it_works: 3 numbered steps with chrome-ringed step markers, visually connected with a `--boomerang-sweep` divider
- testimonials: 2-3 quote cards with gold `star` icons and attribution
- pricing: 3 tiers; middle tier highlighted with `--shadow-starburst` and gold `.badge`; `check_circle` feature lists + CTA button
- faq: 4-5 Q&As in accessible accordion (`<details>`/`<summary>` or ARIA custom), CSS-animated open/close, `aria-expanded`
- cta: full-width coral block with `--starburst` accent, headline, primary button
- footer: secondary links in responsive flex column/row, muted text, copyright

## DO / DONT
- do: mark decorative starburst/boomerang elements `aria-hidden="true"` and use sparsely; validate contrast in both light and dark modes; use clean custom CSS without frameworks
- dont: no pure `#ffffff`, no starburst/boomerang wallpaper overuse, no raw inline SVGs or local icon files, no lorem ipsum
