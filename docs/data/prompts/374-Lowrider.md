# THEME: Lowrider
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Southern California lowrider car shows, Chicano mural heritage, custom candy paint, chrome, pinstripes, ornamental frames, blackletter lettering (1940s-present); celebratory crafted detail
- brand: fictional lowrider custom shop or heritage club; all user-facing copy in English (source Portuguese notes are instructions only)

## TOKENS
- light: derived counterpart; warm cream/sunset `--bg-primary` (e.g., `#f9efe2`, never pure white; `#fefefe` only where near-white needed) + blush `--bg-secondary`; deep plum `--text-primary` (`#2b0a1f`-family); AA-darkened accents (e.g., `--primary: #d0357e`, `--secondary: #0f7d86`, `--gold: #a8791d`); teal-family `--text-success`/`--border-success`, warm candy-red `--text-error`/`--border-error`; `--shadow-chrome` inner ring uses light `--bg-secondary`
- dark: source palette (`@media (prefers-color-scheme: dark)` and `.dark`/`.light` on `<html>`); `--bg-primary: #25071c`; `--bg-secondary: #3c0d30`; `--surface-2: #64143e`; `--text-primary: #fff1d6`; `--text-secondary: #e2b8c8`; `--primary: #f05a9f` (candy pink); `--secondary: #48d7df` (chrome teal); `--gold: #e6bc55`; `--border-default: #e6bc55`; `--candy-gradient: linear-gradient(135deg, #f05a9f, #64143e 52%, #48d7df)`; `--shadow-candy: 0 2px 0 rgba(255,255,255,.35) inset, 0 12px 28px rgba(0,0,0,.35)`; `--shadow-chrome: 0 0 0 1px #e6bc55, 0 0 0 4px <theme-surface>, 0 0 0 5px #48d7df`
- shape: `--radius-sm: 2px`; `--radius-md: 8px`; `--radius-lg: 18px`; `--radius-pill: 999px`; `--shadow-sm`, `--shadow-md`, `--shadow-candy`, `--shadow-chrome`; `--spacing-gap` + `--space-1`..`--space-24` (4/8/12/16/24/32/48/64/96px); `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`
- motion: `--transition-fast: ~0.18s`; `--transition-normal: ~0.3s`; `--ease-standard: cubic-bezier(.2,.8,.2,1)`

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Pirata One'` (or `'UnifrakturCook'`) blackletter; `--font-base: 'Barlow'` (or `'Archivo'`) body (supersedes source Arial/Georgia stacks)
- scale: fluid sizing; logical `h1`-`h3` hierarchy
- icons: Google Material Symbols Outlined (`format_quote`, `check_circle`, `expand_more`, theme toggle, close, social icons)

## COMPONENT OVERRIDES
- btn: `.btn--primary` uses `--candy-gradient` + gold border with theme-appropriate AA label (`#2b0a1f` plum on light, `#fff1d6` cream on dark, or deepened gradient stops); `.btn--outline`; `.btn--danger` distinct in both themes
- card: `--bg-secondary`, `1px solid var(--border-default)` (gold), `--shadow-candy`; hover `translateY(-2px)` + elevation shift; `:focus-within` brightens border
- other: Tailwind CSS (`@layer`/`@apply`) or custom CSS mapped to canonical `--primary`/`--bg-primary` tokens (no `--color-*` names); replace CSS Grid `auto-fit` with wrapping flex rows (`flex: 1 1 260px`); inquiry modal required (triggered by Final CTA + featured pricing tier; `--z-modal`, fade/scale + blurred backdrop, validated name/email/dream-build form with loading->success/error); FAQ ARIA button accordion (`aria-expanded`, animated panel, rotating `expand_more`)

## SECTIONS
- header: sticky (below `--z-dropdown`); blackletter wordmark; smooth-scroll links (Features, How It Works, Testimonials, Pricing, FAQ); visible theme toggle on all viewports; "Book a Build Slot" CTA; column wrap on mobile
- hero: full-height centered flex column; layered candy-sunset gradient backdrop; ornamental double-line gold frame with CSS corner flourishes; `--shadow-chrome` ring badge ("Est. 1940s · Southern California"); blackletter `h1` with one word in chrome `background-clip: text`; muted subcopy; primary + secondary CTAs; wrapping stats row
- features: 3 cards (Candy paint & chrome finishes; Hand pinstriping & gold-leaf lettering; Hydraulics & show prep); gold-ringed Material icon, title, copy, hover lift
- how_it_works: 3 steps (Bring the ride -> design the dream -> roll out shining); ornamental framed blackletter numerals linked by desktop pinstripe line (stacked mobile)
- testimonials: 3 cards; gold `format_quote`, quote, author + club/role honoring the community
- pricing: 3 tiers (e.g., Sunday Cruiser / Show Queen featured / Full Custom); featured gets candy-gradient composite border, "Most Celebrated" `--shadow-chrome` badge, elevated shadow, `.btn--primary` opening modal; `check_circle` feature lists
- faq: 5-6 items (culture, process, timelines, candy-paint care, booking) with rotating `expand_more`
- cta: ornamental framed panel with candy gradient wash; blackletter headline; primary button opens inquiry modal
- footer: wrapping columns (Club, Events, Culture, Support); newsletter `.input-group` with `aria-live` feedback; Material social icons; copyright + tagline
- extra: optional fixed sunset wash (`.wrap::before`) with `pointer-events: none`

## DO / DONT
- do: map all `--color-*` names to canonical tokens; redefine `--shadow-chrome` inner gap ring per theme; craft all flourishes, chrome rings, pinstripes, and washes in pure CSS; validate both light and dark WCAG AA before finishing
- dont: emit Portuguese copy; use `--color-*` token names or system Arial/Georgia fonts; use `#ffffff`, inline SVGs, local icon files, or image assets
