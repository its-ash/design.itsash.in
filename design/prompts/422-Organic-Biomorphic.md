# THEME: Organic / Biomorphic
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: nature-inspired, fluid, hand-tuned; flowing curves, asymmetric blobs, wave dividers, soft natural palettes, rounded everything; never a rigid rectangle grid
- brand: fictional wellness/nature brand; realistic English wellness/nature copy; no lorem ipsum

## TOKENS
- light: --bg-primary:#f6f1e7; --bg-secondary:#ffffff (#fefefe if near-white needed); --surface-strong:#eee6d6; --border-default:#dccdb0; --text-primary:#2f3b2a; --text-secondary:#5c6b53; --primary:#6f8f4e; --secondary:#d98b5f (accent); --clay:#e7c9a9; --text-success/--border-success:#6f8f4e; --text-error/--border-error:#b5482f
- dark: @media (prefers-color-scheme: dark) + .dark (class overrides media); --bg-primary:#1c2418; --bg-secondary:#263020; --surface-strong:#2f3b2a; --border-default:#4a5a40; --text-primary:#f0ead9; --text-secondary:#b8c4a8; --primary:#8fae6a; --secondary:#e0a377; --clay:#4a3a28
- shape: --radius-sm:16px; --radius-md:28px; --radius-lg:44px; --radius-pill:999px; --radius-blob:60% 40% 55% 45% / 45% 55% 40% 60%; --shadow-sm:0 2px 8px rgba(47,59,42,0.08); --shadow-md:0 8px 24px rgba(47,59,42,0.12); --shadow-lg:0 20px 48px rgba(47,59,42,0.16); --spacing-gap:24px; --z-dropdown:1000; --z-modal:1100; --z-toast:1200
- motion: --transition-fast:0.15s; --transition-normal:0.25s; --ease-standard:cubic-bezier(0.34,1.2,0.4,1)

## TYPOGRAPHY & ICONS
- fonts: --font-display:'Fraunces',serif; --font-sans:'Quicksand',sans-serif
- scale: Hero Fraunces --text-4xl desktop / --text-2xl mobile
- icons: Google Material Symbols; glyphs eco, spa, water_drop, wb_sunny, favorite, arrow_forward, check_circle, light_mode/dark_mode; zero inline <svg> in HTML (--wave-divider uses CSS SVG data-URI recolored per adjacent section)

## COMPONENT OVERRIDES
- btn: --radius-pill / rounded; .btn--primary (--primary fill + #f6f1e7 light text); :focus-visible ring via --primary; .btn--danger distinct in both modes
- card: --shadow-md; hover translateY(-2px) + --shadow-lg; feature cards rotate through 2-3 asymmetric --radius-blob mixes so no two match
- other: BEM everywhere (.card, .card__title, .card--featured, .btn--primary); pill theme toggle (light_mode/dark_mode); .input-group newsletter in footer or final CTA

## SECTIONS
- header: minimal bar/controls featuring pill theme toggle (light_mode/dark_mode)
- hero: full-width --bg-primary; flex row desktop (text + large --radius-blob shape), column mobile; badge pill above Fraunces headline, copy, .btn--primary + secondary button; bottom --wave-divider data-URI into next section
- features: 3 .card items with varied asymmetric blob radii; Material Symbol in --clay circular chip, Fraunces title, --text-secondary copy
- how_it_works: 3 steps horizontal desktop, vertical mobile; numbered pill badge (01/02/03), icon, title, copy; soft curved dashed/organic connector on desktop only (>=768px)
- testimonials: 2-3 <figure>/<blockquote>/<figcaption> cards; asymmetric blob radii; --surface-strong alternating with --bg-secondary; initials in --clay circle, name + role
- pricing: 3 tiers; middle .card--featured (--shadow-lg, --primary border or filled header, "Most popular" badge, .btn--primary); others .btn; check_circle feature list
- faq: <button aria-expanded> accordion; CSS max-height/grid-template-rows transition; rotating chevron Material Symbol
- cta: full-width dark --primary band with #f6f1e7 light text, Fraunces headline, single --bg-primary .btn with dark text, --wave-divider top and bottom
- footer: dark inverted scheme (--text-primary dark bg, light text); brand block, 2-3 link columns (Product, Company, Support), Material Symbol social links, copyright

## DO / DONT
- do: pair light fills with --text-primary and dark fills (--primary, footer) with #f6f1e7; validate WCAG AA in both light and dark modes; vary blob radii across feature cards
- dont: never use rigid rectangle grids; never put inline <svg> in HTML (wave dividers must be CSS data-URIs); never mix BEM with other conventions
