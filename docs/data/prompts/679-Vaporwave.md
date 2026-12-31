# THEME: Vaporwave
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: nostalgic, pastel, surreal, digital; 1980s-90s retro-futuristic synthwave, neon, glitch, sunset gradients, dreamy VHS/grid horizons; dark-canonical with pastel daytime light variant
- brand: one coherent fictional retro-futuristic product (e.g., lost-80s-frequencies streaming service, synthwave audio toolkit, or nostalgia media platform); polished English marketing copy

## TOKENS
- light: pastel lavender/mist bg (e.g., `#f3ecff`), dark purple body text; neons reserved for accents, borders, glows, large display (>=3:1); `#fefefe` only where near-white card needed; `--primary: #FF71CE` (neon pink); `--secondary: #01CDFE` (cyan); `--accent-mint: #05FFA1`; `--accent-purple: #B967FF`; `--gradient-sunset` (180deg `#FF71CE` -> `#01CDFE` -> `#B967FF`)
- dark: canonical (`@media (prefers-color-scheme: dark)` + `.dark` on `<html>`): deep night purple bgs (e.g., `#12081f` / `#1c0f33`) + near-white lavender text; `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; neon glow tokens (`--glow-pink`, `--glow-cyan`) + sun disc / gradient text tokens
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast` + low decorative overlay z-index token
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; animate `transform`/`opacity` (plus `filter` on small decorative layers only); reduced-motion disables glitch keyframes, `hue-rotate` drift, scanline flicker, grid scroll, smooth scroll (instant opacity only)

## TYPOGRAPHY & ICONS
- fonts: `--font-display` (`Audiowide` or `Orbitron`), `--font-base` (`Exo 2` or `Inter`), `--font-mono` (`VT323` for step numbers/labels); Google Fonts `<link>` or `@import`
- scale: fluid `clamp()` sizing; body >=4.5:1; neon hues only for large display text (>=3:1), borders, glows, accents (never long body copy)
- icons: Google Material Symbols exclusively; glyphs: `graphic_eq`, `cassette`, `headphones`, `blur_on`, `wb_twilight`, `waves`, `explore`, `check`, `close`, `menu`, `dark_mode`, `light_mode`, `arrow_forward`, `error`, `play_arrow` (if demo trigger)

## COMPONENT OVERRIDES
- btn: `.btn` primary sunset gradient + neon glow shadow; secondary neon outline; ghost transparent; `.btn-danger` if reset/clear added; hover brightness/shadow shift; active `scale(0.97)`; focus-visible neon ring
- card: `.card` `--bg-secondary`, `--border-default`, `--radius-lg`, `--shadow-sm`; hover `translateY(-2px)` + neon glow shadow shift; focus-within border highlight; shimmer skeleton + empty state
- other: Tailwind CSS CDN + fixed generic vocabulary (`.btn`, `.card`, `.input-group`, `.badge`, `.accordion`) + fixed effect utilities in `style.css`: `.fx-glow-text` (layered neon `text-shadow`), `.fx-gradient-text` (`background-clip: text` + solid fallback), `.fx-glitch` (RGB-split pseudo-elements reading `attr(data-text)` with `clip-path` slices + cyan/pink offsets, subtle idle + hover), `.fx-grid-floor` (`perspective()` + two-axis gradient grid lines + slow scroll), `.fx-scanlines` (fixed `::after` `repeating-linear-gradient`, `opacity <= 0.08`, `pointer-events: none`), `.fx-hue-drift` (ambient `filter: hue-rotate()` on decorative layers only); ARIA accordion (`<button aria-expanded aria-controls>` + rotating chevron + `role="region"`); `.input-group` cyan focus ring, mint valid border + `check` icon

## SECTIONS
- header: sticky; gradient/glow wordmark in `--font-display`, section anchors, theme toggle (`aria-pressed`, `aria-label: "Toggle dark mode"`), mobile hamburger (`aria-expanded`, `aria-controls`) with column dropdown + backdrop blur
- hero: `min-height: 90vh` centered flex col; display headline with layered `text-shadow` + `.fx-glitch` (`data-text`); subheadline; primary gradient CTA + outlined secondary; pure CSS sun disc with retro slats, `.fx-grid-floor` horizon, floating decorative Material Symbols
- features: heading + 3 `.card`s with neon-gradient icon tile, title, copy, optional "Learn more" link
- how_it_works: 3 steps in responsive flex row; `VT323` mono step numbers (01/02/03), Material Symbol, title, copy, desktop neon connector line
- testimonials: 3 quote cards with oversized quotation glyph, avatar (remote placeholder URL with `alt` or CSS initials monogram), name, role, hover glow
- pricing: 3 tier cards; middle tier featured (elevated, gradient border/glow, "MOST POPULAR" `.badge`); display-font price, `check` feature list, CTA
- faq: custom ARIA accordion (first item may start `aria-expanded="true"`)
- cta: full-width sunset-gradient band or glowing bordered panel; large glowing headline; `.input-group` email form (loading -> mint border + `aria-live` success or error)
- footer: logo/tagline, secondary columns (Product, Company, Legal), Material Symbol social icons with `aria-label`, copyright, "Back to top" link

## DO / DONT
- do: permit single minimal inline `<head>` snippet for pre-paint theme class (`localStorage` + `prefers-color-scheme`), all other JS in deferred `script.js`; use Tailwind utilities + fixed component/fx classes only (no BEM or camelCase)
- dont: never apply `.fx-hue-drift` to text, buttons, or interactive controls; never inline SVGs (even decorative art); never add a modal unless Hero includes a "Watch Demo" trigger; never use neon colors for body copy; never use `#FFFFFF`
