# THEME: Steampunk Nebula Explorer
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Cosmic industrial / vintage sci-fi steampunk; interlocking brass gears, copper piping, torn parchment, weathered paper grain, brushed bronze metal, cosmic void, nebula glow
- brand: "The Nebula Explorers' Guild" (Est. 1889 Aether Travel Bureau charting nebulae aboard brass skyships); adventurous, industrial, imaginative English copy

## TOKENS
- dark: `:root` & `.dark` "Cosmic Void" (CANONICAL DEFAULT, `color-scheme:dark`); `--bg-primary:#0d1b33` (cosmic void), `--bg-secondary:#16264a` (cards/panels/header), `--bg-tertiary:#1d3055` (hover/inputs), `--primary:#cd7f32` (copper: primary buttons/links/signature borders), `--secondary:#b5a642` (brass: headings/icons/focus rings), `--text-primary:#f2e8d3` (starlight cream), `--text-secondary:#b5a642`, `--text-on-primary:#1c1208`, `--text-success:#8fce9e` (verdigris patina), `--text-error:#e8705f` (ember), `--border-default:#cd7f32` (`rgba(205,127,50,.45)` hairlines), `--border-success:#8fce9e`, `--border-error:#e8705f`, `--copper:#b87333`, `--brass:#b5a642`, `--nebula:#5d3a9b`, `--star-white:#ffffff`, `--glow-nebula:0 0 15px #5d3a9b`; signature recipe: `background-color:#0d1b33; color:#b5a642; font-family:'Rye'; border:2px solid #cd7f32; box-shadow:0 0 15px #5d3a9b;`; persistence key `nebula-theme` (fallback `prefers-color-scheme`, default dark)
- light: `.light` "Workshop Parchment" (`color-scheme:light`); `--bg-primary:#ece0c6` (aged parchment, never pure white), `--bg-secondary:#f5eeda` (`#fefefe` only where near-white genuinely needed, e.g. inputs), `--bg-tertiary:#e2d3b2`, `--primary:#9c5a1f` (burnt copper, AA on parchment), `--secondary:#8a6d1d`, `--text-primary:#2b1d0e`, `--text-secondary:#6b4f2a`, `--text-on-primary:#fdf6e3`, `--text-success:#2e6b45`, `--text-error:#b23c2a`, `--border-default:#b87333`, `--glow-nebula:0 0 12px rgba(93,58,155,.35)`
- shape: `--radius-sm:2px`, `--radius-md:6px`, `--radius-lg:12px` (torn parchment uses `clip-path:polygon(...)` irregular edges); `--shadow-sm:0 2px 6px rgba(4,10,24,.4)`, `--shadow-md:0 8px 24px rgba(4,10,24,.5)`; `--spacing-gap:1.5rem`; `--z-header:100`, `--z-dropdown:1000`, `--z-modal:2000`, `--z-toast:3000`
- motion: `--transition-fast:150ms`, `--transition-normal:300ms`, `--ease-standard:cubic-bezier(.4,0,.2,1)`; gear rotation 30-90s linear infinite, star twinkle, nebula drift, IntersectionObserver `.is-visible` reveal; `prefers-reduced-motion: reduce` disables all decorative animation and sets `scroll-behavior:auto`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-display:'Rye', serif` (display headings ONLY, never body copy), `--font-base:'Alegreya', serif` (body text; labels 600 uppercase letter-spaced)
- scale: fluid `clamp()` sizing, breakpoints 480/768/1024px
- icons: Google Material Symbols Outlined only (`dark_mode`, `light_mode`, `settings`, `explore`, `rocket_launch`, `menu_book`, `star`, `check`, `close`, `expand_more`, `progress_activity`); zero inline SVGs/emojis (gears built from oversized brass/copper `settings` glyphs or pure-CSS `repeating-conic-gradient` teeth + radial core)

## COMPONENT OVERRIDES
- btn: `.btn` `--font-base` 600 uppercase letter-spaced; `.btn--primary` (copper fill + brushed bronze `repeating-linear-gradient` stripes + `--text-on-primary`), `.btn--brass` (2px brass outline, brass text), `.btn--ghost`, `.btn--danger` (ember, distinct in both themes); hover `brightness(1.1)` + `box-shadow:var(--glow-nebula)`; focus `outline:2px solid var(--secondary); outline-offset:2px`
- card: `.card` `--bg-secondary`, `2px solid var(--border-default)`, `--radius-md`, `--shadow-sm`; hover `translateY(-2px)`, `--shadow-md`, intensified nebula glow, corner gear rotation; `:focus-within` brightens border to `--secondary`; `.card--parchment` torn `clip-path` + weathered grain (stays cream `#f0e4c8` with `#2b1d0e` text even in dark mode); `.card--skeleton` shimmer; `.empty-state`
- other: CSS nebula backdrop (layered `radial-gradient`s `--nebula` + deep indigo + vignette); star field (pseudo-element `box-shadow` dots + staggered twinkle); copper piping (bronze `linear-gradient` strips + `radial-gradient` rivets + bordered elbow joints); brushed bronze (`repeating-linear-gradient` stripes); `.modal` (void + nebula backdrop); `.faq-item` (`grid-template-rows:0fr -> 1fr`); `.toast`

## SECTIONS
- header: sticky; Guild logo (rotating CSS gear + wordmark), nav (Features, The Expedition, Chronicles, Fares, FAQ), theme toggle (`aria-pressed` true when dark), `.btn--primary` "Book Passage"; <768px hamburger
- hero: full-viewport cosmic void with nebula gradients, twinkling stars, interlocking rotating gears; eyebrow ("Est. 1889 - Aether Travel Bureau"), Rye `h1` ("Chart the Untamed Nebulae Aboard a Brass Skyship"), subcopy, dual CTAs ("Book Your Passage" -> pricing; "View the Star Charts" -> features), stats strip (nebulae charted, skyships afloat, expeditions returned)
- features: 3 `.card`s with brass medallion icon & gear-corner accents: "Orrery Navigation" (`explore`), "Aether Propulsion" (`rocket_launch`), "Cartographer's Logbook" (`menu_book`)
- how_it_works: `<ol>` 3 steps (1. Calibrate the Orrery, 2. Board the Skyship, 3. Chart the Nebula), step numbers in brass gear medallions connected by copper piping (horizontal desktop, vertical mobile)
- testimonials: 3 torn-parchment `.card--parchment` quotes (cream `#f0e4c8` / `#2b1d0e` text, e.g. "Captain Isadora Blackwood, Aether Navigator"), Material `star` ratings ("Rated 5 out of 5"), brass avatar medallions
- pricing: 3 `.pricing-card`s: Stowaway / Navigator (featured: brass double frame, nebula glow, "Most Popular" plaque) / Grand Explorer; monthly/annual `role="radiogroup"` toggle with animated price updates + `aria-live="polite"`; "Reserve Berth" opens modal
- faq: 5-6 items (aether-travel safety, packing list, expedition duration, cancellations/refunds, skyship accessibility, void weather)
- cta: full-width nebula-glow band, Rye headline ("The Nebula Awaits, Explorer"), `.input-group` email signup (`novalidate` -> loading -> inline confirmation + toast)
- footer: brand column + tagline, 3 secondary link groups (Expedition, The Society, Support), social icon links (`aria-label`), dynamic copyright year, legal links

## DO / DONT
- do: default to Cosmic Void dark mode (`:root` + `.dark`); organize CSS in `@layer` blocks (`tokens`, `base`, `components`, `utilities`) or `@apply` mapped to tokens; keep decorative CSS layers `aria-hidden="true"` `pointer-events:none`
- dont: never use Rye for body copy or long paragraphs; never use inline SVGs (even for gears); never use pure white in light mode (`#ece0c6` base, `#fefefe` max input fill)
