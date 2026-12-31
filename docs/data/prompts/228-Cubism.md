# THEME: Cubism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Synthetic cubism / papier colle (1907-1920s); fragmented, overlapping geometric planes from multiple simultaneous perspectives; muted earthy ground (ochre, umber, black) punctuated by sienna and collage blue; thin contour lines separating every plane; odd-angle overlaps, hard offset shadows, sharp cut-paper edges; refs: Picasso (*Three Musicians*, *Still Life with Chair Caning*), Braque papier colle
- brand: Art & Illustration; fictional browser-based digital collage studio (e.g. *Facet* for composing cubist artwork from fragmented planes and multiple perspectives); English copy in confident art-historical voice (e.g. "Compose like Picasso. Collage like Braque.")

## TOKENS
- light: `--bg-primary:#e8dcc3; --bg-secondary:#f2e9d8; --bg-tertiary:#d9c9a3; --text-primary:#1c1610; --text-secondary:#5c4f3a; --primary:#b5451f (sienna); --secondary:#2b4c6f (collage blue); --ochre:#c68a2e; --ink:#16130f; --text-on-primary:#f2e9d8 (constant); --text-success:#4f6b3a; --text-error:#8f2311; --border-default:#16130f; --border-success:#4f6b3a; --border-error:#8f2311; --facet-gradient:linear-gradient(115deg, rgba(181,69,31,0.14) 0 32%, rgba(43,76,111,0.12) 32% 61%, rgba(198,138,46,0.16) 61% 100%); --collage-paper:repeating-linear-gradient(4deg, rgba(22,19,15,0.04) 0 2px, transparent 2px 6px); --bg-image:var(--collage-paper), var(--bg-primary)`; never pure `#ffffff` (`#f2e9d8`/`#e8dcc3` ground; `#fefefe` only if unavoidable)
- dark: via `.dark` and `@media (prefers-color-scheme: dark)` (`:root:not(.light)`), `localStorage` key `cubism-theme`; `--bg-primary:#16130f; --bg-secondary:#241d14; --bg-tertiary:#322919; --text-primary:#f2e9d8; --text-secondary:#c8b795; --primary:#d0602e; --secondary:#6f9cc4; --ochre:#d99a3e; --ink:#f2e9d8 (chalk inversion: contours & facet shadows flip black to cream); --text-success:#a3c07a; --text-error:#e0705a; --border-default:#f2e9d8; --border-success:#a3c07a; --border-error:#e0705a; --shadow-md:0 6px 18px rgba(0,0,0,0.55); --collage-paper:repeating-linear-gradient(4deg, rgba(242,233,216,0.05) 0 2px, transparent 2px 6px); --facet-gradient:linear-gradient(115deg, rgba(208,96,46,0.18) 0 32%, rgba(111,156,196,0.14) 32% 61%, rgba(217,154,62,0.16) 61% 100%)`
- shape: `--radius-sm:0px; --radius-md:2px; --radius-lg:4px; --radius-pill:999px; --shadow-sm:3px 3px 0 var(--ink); --shadow-md:0 6px 18px rgba(22,19,15,0.28); --spacing-gap:24px; --z-dropdown:100; --z-modal:200; --z-toast:300`; retain source `--space-1`..`--space-24`
- motion: `--transition-fast:120ms; --transition-normal:240ms; --ease-standard:cubic-bezier(0.2, 0.8, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts via `<link>`: `--font-base:'Inter', sans-serif` (400/600/700); `--font-display:'Archivo Black', sans-serif` (or Oswald 600/700, overriding source Arial/Georgia for poster-grotesque Cubist character)
- scale: retain source `--text-xs`..`--text-5xl`; `h1` at `--text-4xl`/`--text-5xl`
- icons: Google Material Symbols Outlined stylesheet (`palette`, `layers`, `auto_awesome`, `arrow_forward`, `check`, `close`, `expand_more`, `star`, `dark_mode`, `light_mode`, `menu`)

## COMPONENT OVERRIDES
- btn: `.btn` `border:2px solid var(--ink); border-radius:var(--radius-sm); background:var(--bg-tertiary); color:var(--text-primary); box-shadow:var(--shadow-sm)`; variants `.btn--primary` (`var(--primary)` + `--text-on-primary`), `.btn--outline`, `.btn--ghost`, `.btn--danger` (deep brick, distinct in both themes); hover `translate(-1px,-1px)` + `4px 4px 0 var(--ink)`; active `translate(1px,1px)` + `1px 1px 0 var(--ink)`; focus-visible `2px solid var(--secondary)` offset `3px`; `.is-loading` rotating 2px-bordered square (`border-radius:0`)
- card: `.card` `background:var(--bg-secondary); background-image:var(--facet-gradient); border:2px solid var(--ink); border-radius:var(--radius-md); box-shadow:var(--shadow-md); gap:var(--spacing-gap); padding:var(--space-6)`; hover `translate(-2px,-2px)` + `5px 5px 0 var(--ink)`; focus-within `border-color:var(--secondary)`
- other: `.input` `background:var(--bg-secondary); border:2px solid var(--ink); border-radius:0; padding:var(--space-3) var(--space-4)`, focus `border-color:var(--primary); box-shadow:var(--shadow-sm)`, read-only `--bg-tertiary` dashed border; modal backdrop ink at 60% + `backdrop-filter:blur(3px)` (only sanctioned blur); BEM only (`block__element--modifier`); CSS organized via `@layer tokens, base, layout, components, utilities`

## SECTIONS
- header: Sticky nav; `var(--ink)` bg, cream text, `4px` `--ochre` bottom border (adapts via tokens in dark); `--font-display` wordmark + CSS faceted mark; anchors (Features, How It Works, Testimonials, Pricing, FAQ); theme toggle (`dark_mode`/`light_mode`); "Start free" CTA
- hero: 2-col desktop (copy + CSS collage), stacked mobile; skewed ochre badge (`skewX(-6deg)`, e.g. "Now in open beta"); `h1` + subheadline; `.btn--primary` ("Start collaging") + `.btn--outline` ("See how it works"); pure-CSS backdrop of 4-6 overlapping angled planes (sienna, blue, ochre, umber) with `2px` contour borders, `clip-path` polygons, slight rotations, `overflow:hidden` clipped, `aria-hidden="true"`
- features: `h2` + 1-line lede; 3 `.card` items (multi-perspective canvas, papier-colle texture library, contour-line engine) with Material Symbol inside faceted icon tile
- how_it_works: 3 staggered faceted panels at odd angles (slight `rotate`/`translate` offsets), oversized `--font-display` numerals (`01`/`02`/`03`), Material Symbol, title, description; connected by dashed CSS contour border on desktop, stacked on mobile
- testimonials: 3 cut-paper `<figure>`/`<blockquote>`/`<figcaption>` cards with slight rotations (`rotate(-1deg)`/`rotate(1deg)`), hard facet shadows, `--facet-gradient` wash, CSS-clipped monogram avatar tiles, 5-star `star` Material Symbol row
- pricing: 3 `.card` tiers (Sketchbook free, Atelier pro, Gallery studio); middle tier highlighted (`background:var(--primary); color:var(--text-on-primary)`, skewed ochre "Most popular" badge, `translateY(-8px)` desktop); `check` Material Symbols; 1 `.btn` CTA per tier
- faq: 5-6 product questions in accordion inside `.card`; `expand_more` icon rotates 180deg on open
- cta: Full-width clipped collage band (overlapping CSS planes); `h2`, supporting line, email signup form with ~800ms simulated submit and `--text-success` + check feedback
- footer: Dark ground in both themes (`var(--ink)` light; `#0d0b08` dark) with cream text and ochre hover underlines; brand + tagline, 3 columns (Product, Company, Resources), Material Symbol social links, copyright & legal bar

## DO / DONT
- do: Build all decorative planes, faceted marks, and monogram avatars with pure CSS (`clip-path`, `transform`, `linear-gradient`, `2px` borders, pseudo-elements) on `aria-hidden="true"` elements; bind all contour borders and facet shadows to `var(--ink)` for chalk inversion; clip angled sections with `overflow:hidden`
- dont: Never use inline SVGs, external image files, or non-Material icon fonts; never use pure `#ffffff` (`#f2e9d8`/`#e8dcc3` ground only); never contradict source tokens outside canonical token naming and the Google Fonts override
