# THEME: Bento Grids
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Modular Apple/Linear-inspired (2020s era); clean, organized, card-based hierarchy, 16-24px rounded corners, soft shadows, blurred backdrops, content-first
- brand: Invent one coherent fictional SaaS product (name + 1-line value prop) with concise, confident Apple-style English marketing copy; zero lorem ipsum

## TOKENS
- light: `--primary: #0071E3`; `--secondary: #2997FF`; `--bg-primary: #F5F5F7` (page bg, never `#FFFFFF`); `--bg-secondary: #FFFFFF` (explicit exception: permitted exclusively as bento card surface so cards read as white tiles on `#F5F5F7`; all other near-whites use `#fefefe`); `--text-primary: #1D1D1F`; `--text-secondary: #6E6E73`; `--text-success: #1D7A3E`; `--text-error: #D70015`; `--border-default: rgba(0,0,0,0.08)`; `--border-success: #1D7A3E`; `--border-error: #D70015`; `--header-bg: rgba(245,245,247,0.72)`
- dark: `.dark` class on `<html>` (`localStorage("theme")` -> `prefers-color-scheme`): `--primary: #0A84FF`; `--secondary: #64D2FF`; `--bg-primary: #0B0B0F`; `--bg-secondary: #1C1C22`; `--text-primary: #F5F5F7`; `--text-secondary: #A1A1A6`; `--text-success: #30D158`; `--text-error: #FF453A`; `--border-default: rgba(255,255,255,0.12)`; `--border-success: #30D158`; `--border-error: #FF453A`; shadows switch to deep blacks `rgba(0,0,0,0.4-0.55)`; `--header-bg: rgba(11,11,15,0.72)`; button labels >= 4.5:1 in both themes (e.g. `#2997FF` surface pairs with near-black label or inverted light surface)
- shape: `--radius-sm: 10px`; `--radius-md: 16px`; `--radius-lg: 20px`; `--shadow-sm: 0 1px 2px rgba(0,0,0,0.04), 0 4px 16px rgba(0,0,0,0.06)`; `--shadow-md: 0 8px 28px rgba(0,0,0,0.12)`; `--spacing-gap: 1rem`; `--z-dropdown: 100`; `--z-modal: 1000`; `--z-toast: 1100`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.25, 0.1, 0.25, 1)`; IntersectionObserver reveal (`.js`-gated on `<html>`: opacity `0->1`, `translateY(16px)->0`, 60-90ms stagger delays); disabled under `prefers-reduced-motion: reduce`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Inter', -apple-system, system-ui, sans-serif` (Google Fonts Inter weights 400, 500, 600, 700, 800, `display=swap`)
- scale: tight heading tracking (`-0.02em` to `-0.04em`), generous body line-height, fluid `clamp()` e.g. `h1 { font-size: clamp(2.5rem, 5vw + 1rem, 4rem); }`; `.container` max-width 1200px, `padding-inline: clamp(1rem, 4vw, 2rem)`, section `padding-block: clamp(4rem, 8vw, 6.5rem)`
- icons: Google Material Symbols (Rounded, `FILL` axis configured): `dark_mode`/`light_mode`, `menu`, `play_arrow`, `star` (`FILL 1`, `--primary` tint), `check_circle`, `expand_more`, `close`

## COMPONENT OVERRIDES
- btn: `.btn--primary`, `.btn--secondary` (ghost/tinted), `.btn--danger` (distinct in both themes); pill radius `999px`; `:focus-visible` `box-shadow` from `--primary`; active `scale(0.97)`; `.is-loading` (`aria-busy="true"`, CSS border-circle spinner or animated Material icon, fixed dimensions); `.is-success` / `.is-error`
- card: `.bento-card` (flex column, `--bg-secondary`, 1px `--border-default`, `--radius-lg`, `--shadow-sm`, padding >=1.5rem; hover `scale(1.02)` + `--shadow-md`; focus-within `--primary` border; `.skeleton` shimmer for demo modal; empty state pattern); macro `.bento-grid` (`grid-template-columns: repeat(auto-fit, minmax(260px, 1fr))`, `gap: var(--spacing-gap)`) with `.bento-card--wide` (`grid-column: span 2`) and `.bento-card--tall` (`grid-row: span 2`), collapsing to 1 col <640px
- other: pure custom CSS `@layer tokens, base, layout, components, utilities` + BEM only (no CSS frameworks, no CDN stylesheets, no inline-SVG favicon); `.input-group` email regex validation; `.modal` static product-demo panel with brief skeleton phase and blurred dark backdrop; `.toast` floating bento pill appended to `<body>`, `z-index: var(--z-toast)`, `aria-live="polite"`, ~4s auto-dismiss; soft radial gradient accents from `--primary`/`--secondary` at low opacity behind Hero and Final CTA (dimmed in dark mode)

## SECTIONS
- header: sticky frosted bar (`--header-bg` + `backdrop-filter: blur(16-20px)`, `-webkit-` fallback); wordmark + Material Symbol mark, inline nav links (Features, How it works, Pricing, FAQ) with animated hover, theme toggle, compact `.btn--primary` "Get started"; mobile `menu` button dropdown (`--z-dropdown`, closes on `Esc` & link click)
- hero: bento composition: large `.bento-card--wide` or 2x2 headline tile (`h1`, subcopy, `.btn--primary` "Get started" + `.btn--secondary` with `play_arrow` "Watch demo" -> modal) + 2-3 small 1x1 stat tiles (metric + label); soft radial accent backdrop; reveals on load
- features: asymmetric bento: one `.bento-card--wide` (2x1) flagship feature + two 1x1 cards; tinted icon badge (`--radius-md`), `h3`, 1-2 sentences; hover `scale(1.02)`
- how_it_works: 3 equal 1x1 bento cards: numbered pill chip (`01` / `02` / `03`), Material Symbol icon, `h3`, short copy
- testimonials: bento mix: one `.bento-card--wide` featured quote + two 1x1 quotes; 5 `star` icons (`FILL 1`, `--primary`), quote, circular text-only initials avatar (no images), name, role
- pricing: 3 cards in `repeat(auto-fit, minmax(280px, 1fr))`; middle tier featured: "Most popular" pill badge, `--primary` border, `--shadow-md`, desktop `translateY(-4px)`; `check_circle` feature lists; `.btn--primary` on featured, `.btn--secondary` elsewhere
- faq: `h2` + 5-6 accordion items: `<h3><button class="faq__trigger" aria-expanded="false" aria-controls="...">` + 180deg rotating `expand_more` + `.faq__panel` (`grid-template-rows: 0fr -> 1fr`, `overflow: hidden; min-height: 0`, `role="region"`, `aria-labelledby`)
- cta: full-width bento tile with soft accent backdrop, heading, copy, `.input-group` + `.btn--primary` submit (`empty -> invalid -> valid -> loading -> success`, fires `.toast`)
- footer: brand block (wordmark + 1-liner) + 3 text-link columns (Product, Company, Support); bottom bar with copyright + Privacy, Terms; text links only

## DO / DONT
- do: use CSS Grid for macro `.bento-grid` containers and Flexbox (`align-items: center` default) for all components/page-shell; gate reveals behind `.js` on `<html>`; organize `style.css` in `@layer` order
- dont: never use `#FFFFFF` outside bento card surfaces; never use CSS frameworks/CDN stylesheets; never add an inline-SVG favicon or social SVG icons; never hide content when JS fails or is disabled
