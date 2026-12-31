# THEME: PULP - Amazing Frontiers
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Creative/experimental golden-age sci-fi pulp magazine covers with 2020s execution (pulp, scifi, covers, creative, experimental, gradient); alternating cream and deep-space bands with golden glow highlights
- brand: "PULP - Amazing Frontiers"; exclamatory English pulp-magazine voice (e.g., "AMAZING FRONTIERS AWAIT!"); original copy, zero lorem ipsum

## TOKENS
- light: Default/primary theme; `--primary: #201810`; `--secondary: #ffd98a`; `--bg-primary: #e8dcc8`; `--bg-secondary: #150f0a`; `--text-primary: #201810`; `--text-secondary: #8a795c` (darken tint where needed for >=4.5:1); `--accent-tan: #cbb890`; `--border-default` derived from `#cbb890`; `--text-success`, `--text-error`, `--border-success`, `--border-error`; `--glow-sm`, `--glow-md`, `--glow-lg` from `rgba` of `#ffd98a`; alternating `#e8dcc8` (dark text) and `#150f0a` (cream text) bands; near-white `#fefefe` (never `#ffffff`)
- dark: `.dark` class + `@media (prefers-color-scheme: dark)` (toggle overrides media query); `--bg-primary: #150f0a`; `--bg-secondary: #201810`; `--text-primary: #e8dcc8`; `--text-secondary: #cbb890`; stronger golden glow
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`; `--shadow-sm`, `--shadow-md` (golden glow tint); `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast` (~150ms), `--transition-normal` (~300ms), `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; parallax, 3D tilt, and shimmer wrapped in `@media (prefers-reduced-motion: no-preference)`; reduced-motion gets opacity-only feedback

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Bebas Neue` -> `--font-display` (hero, section headlines, pricing tiers; uppercase, tracked letter-spacing); `Space Grotesk` -> `--font-base` (body)
- scale: Fluid `clamp()` display/body scale; uppercase tracked `Bebas Neue` headings
- icons: Google Material Symbols Rounded; glyphs: `light_mode`, `dark_mode`, `person`, `close`, rotating arrow/chevron for FAQ, check/error icons

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-primary` (gradient `#ffd98a` -> `#cbb890`, `#201810` text), `.btn-secondary` (transparent, `--border-default`, band-appropriate text), `.btn-danger` (error-tinted, distinct in both themes); hover: brightness shift + `box-shadow: var(--glow-md)`; focus-visible: `outline: 2px solid var(--secondary)` + offset; loading: CSS border spinner or rotating Material icon
- card: `--radius-lg`, 1px `--border-default`, `--shadow-sm`, band-appropriate `--bg`; hover: `translateY(-2px)` + intensified glow; Features and Pricing add subtle 3D tilt (`perspective` + `rotateX/rotateY <= 4deg`); focus-within: `--secondary` border; `.skeleton` gradient shimmer; `.card-empty`
- other: Tailwind CSS (or clean custom CSS via `@layer`/`@apply`) mapped to CSS variables and BEM-flavored classes (`.badge`, `.accordion`, `.input-group`); `.input-group` focus glow uses `--secondary` border + `--glow-sm`; optional confirmation modal uses fade + scale transform

## SECTIONS
- header: Sticky; "PULP" wordmark in `--font-display`, anchor nav, theme toggle, mobile hamburger panel (`Esc` accessible, `--z-dropdown`)
- hero: Deep-space band (`#150f0a`), CSS-only radial glow "sun" (`#ffd98a`), parallax decorative planets and starbursts built purely with gradients, `box-shadow`, `border-radius`, `clip-path` (zero images, zero inline SVG); giant uppercase headline with `background-clip: text` gradient (`#ffd98a` -> `#cbb890`); subcopy; `.btn-primary` + `.btn-secondary`
- features: 3 cards with Material icon inside glowing gradient badge; hover lift + <=4deg 3D tilt
- how_it_works: 3 numbered steps (`01`/`02`/`03`) in flex row stacking on mobile, connected by pseudo-element gradient line
- testimonials: Quote cards with Material icon star ratings and CSS-generated avatars (glowing circle + `person` icon)
- pricing: 3 tiers; middle tier scales up on desktop with glow border and CSS `clip-path`/rotated starburst "MOST POPULAR" badge; stateful `.btn` CTAs
- faq: 5-6 items as disclosure accordion (`<button aria-expanded>` + `grid-template-rows` or `max-height` + rotating arrow), never a modal
- cta: Dark band, glowing gradient headline, newsletter form with loading/success `aria-live` state machine
- footer: Secondary link columns (Explore, Company, Support), small print, social icons as Material Symbols

## DO / DONT
- do: Use `#fefefe` for near-white; build hero sun, planets, starbursts, and avatars in pure CSS; wrap parallax, tilt, and shimmer in `prefers-reduced-motion: no-preference`
- dont: Never use `#ffffff`; never use inline SVG, local icons, emoji icons, or hero images; never tilt cards >4deg; never put FAQ in a modal
