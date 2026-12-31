# THEME: SPROUT STREET - pixel plant nursery
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1990s Digital Pixel Nursery; retro garden-software UI with chunky 2-4px solid borders, hard-edged zero-blur offset box-shadows, tiny border radii, pixel display fonts, butter-yellow highlights, optional `repeating-linear-gradient` dithering; Light default
- brand: Sprout Street (pixel plant nursery); authentic English copy with plant names, shipping, guarantee, pot sizes, returns

## TOKENS
- light: default; `--primary:#2a1f30`; `--secondary:#3a2a40`; `--plum-muted:#4a3a50`; `--plum-deep:#1c1420`; `--accent:#ffe08a`; `--bg-primary:#e8d8f0` (never `#ffffff`); `--bg-secondary:#fefefe`; `--text-primary:#2a1f30`; `--text-secondary:#4a3a50`; `--text-on-accent:#2a1f30` (dark text always on yellow); `--text-success:#2f6b3a`; `--text-error:#b03a3a`; `--border-default:#2a1f30`; `--border-success:#2f6b3a`; `--border-error:#b03a3a`; `--shadow-sm:3px 3px 0 0 var(--border-default)`; `--shadow-md:6px 6px 0 0 var(--border-default)`
- dark: `.dark` + `@media (prefers-color-scheme: dark) { :root:not(.light) }`, `color-scheme: dark`; `--bg-primary:#1c1420`; `--bg-secondary:#2a1f30`; `--text-primary:#e8d8f0`; `--text-secondary:#b9a8c8`; `--border-default:#4a3a50`; `--text-success:#86c98a`; `--border-success:#86c98a`; `--text-error:#f28b8b`; `--border-error:#f28b8b`; `--accent:#ffe08a` (unchanged); `--shadow-sm:3px 3px 0 0 #0e0a13`; `--shadow-md:6px 6px 0 0 #0e0a13`; `localStorage` key `sprout-theme`
- shape: `--radius-sm:0px`; `--radius-md:2px`; `--radius-lg:4px`; `--spacing-gap:1.5rem`; `--z-dropdown:100`; `--z-overlay:900`; `--z-modal:1000`; `--z-toast:1100`; 3px solid borders
- motion: `--transition-fast:120ms`; `--transition-normal:240ms`; `--ease-standard:cubic-bezier(0.2,0,0,1)`; `--ease-pixel:steps(4, end)`; `prefers-reduced-motion: reduce` disables transforms, shimmer, smooth scroll for instant state changes

## TYPOGRAPHY & ICONS
- fonts: `--font-display:"Press Start 2P", "VT323", monospace` (0.75-2rem, `line-height:1.4+`, slight tracking; h1/h2/h3, buttons, badges, prices, numbers); `--font-base:"VT323", monospace` (min `1.125rem`, `line-height:1.6`); Google Fonts `<link>` + `preconnect`
- scale: fluid `clamp()` sizing across 480/768/1024 breakpoints
- icons: Google Material Symbols Rounded (`potted_plant`, `water_drop`, `local_shipping`, `format_quote`, `check_circle`, `expand_more`, `dark_mode`, `light_mode`)

## COMPONENT OVERRIDES
- btn: 3px solid `--border-default`, `--radius-sm` (0px), `--shadow-sm`, `--font-display` uppercase; `.btn--primary` uses `--accent` bg + `--text-on-accent`; `.btn--ghost` transparent + `--text-primary`; hover `translate(-2px,-2px)` + `5px 5px 0 0` shadow lift; focus-visible 3px `--accent` outline (`outline-offset:3px`); active `translate(2px,2px) scale(0.98)` + `0 0 0 0` shadow (key press); loading = rotating 3px-bordered CSS pixel square or icon; `.btn--danger` uses `--text-error`/`--border-error`
- card: `--bg-secondary`, `3px solid var(--border-default)`, `--radius-md` (2px), `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md` + `--secondary` border shift; focus-within turns border `--accent`; `.card--skeleton` uses stepped gradient + `--ease-pixel`; `.card--empty` uses `potted_plant` + 1 line
- other: clean raw CSS only (`@layer tokens, base, layout, components, utilities`; NO utility-class framework); BEM only; JS strictly limited to theme toggle (`sprout-theme`), FAQ accordion (`grid-template-rows: 0fr -> 1fr`), and footer year; no modal; no form unless optional email in CTA (with full input state suite)

## SECTIONS
- header: fixed 44x44px top-right pixel theme toggle (`--z-overlay`) with standard border + hard shadow, swapping `dark_mode`/`light_mode` (`aria-pressed`, dynamic `aria-label` "Switch to dark theme"/"Switch to light theme"); no full navbar
- hero: `#hero`; centered flex column, `min-height:80vh`, lilac bg; pixel eyebrow badge ("EST. 199X - PIXEL NURSERY"); `--font-display` h1 with one butter-yellow highlighted word; `--font-base` subhead; `.btn--primary` "Browse the Seedlings" -> `#pricing`, `.btn--ghost` "How It Works" -> `#how-it-works`; optional pure-CSS single-element stacked `box-shadow` 1px pixel-plant sprite (`aria-hidden="true"`, `pointer-events:none`)
- features: `#features`; 3 `.card--feature` (row -> column <768px): `potted_plant`/`water_drop`/`local_shipping` inside bordered pixel badge, `h3`, 2-line copy
- how_it_works: `#how-it-works`; 3 steps with `--font-display` "01/02/03" badges, Material icons, short copy, desktop-only pseudo-element dashed connector line
- testimonials: `#testimonials`; 3 `.card--testimonial`: `format_quote`, quoted copy, reviewer name, role, CSS-only bordered square initials avatar
- pricing: `#pricing`; 3 `.card--pricing` tiers (e.g., Seedling/Sapling/Evergreen), `--font-display` price, `check_circle` feature lists, `.btn` with tier-specific `aria-label`; middle `.card--pricing--featured` elevated (scale/translate, `--shadow-md`, accent border) + "MOST POPULAR" badge (`--accent` bg, `--text-on-accent`)
- faq: `#faq`; 6 `.faq-item` accordions (`faq-item__trigger` + `faq-item__panel`, `expand_more`) covering shipping, plant guarantee, pot sizes, returns
- cta: `#cta`; full-width butter-yellow band (`--accent` bg, `--text-on-accent`), bold headline, 1 line, large `.btn--primary`
- footer: `--plum-deep` (`#1c1420`) band + light `--text-primary` in both themes; flex columns (`align-items: flex-start`) with brand blurb, Shop/Help/Legal links (`#features`/`#pricing`/`#faq` or `#`), 3-4 social icon links (`aria-label`), divider, `© <span id="year">2024</span> Sprout Street`, back-to-top `#hero`

## DO / DONT
- do: use zero-blur offset box-shadows and 2-4px solid borders; keep footer on `#1c1420` with light text in both themes; pair `--accent` yellow with `--text-on-accent`; apply `image-rendering: pixelated` if any raster is ever unavoidable
- dont: load Tailwind or any utility CSS framework; build a modal; add JS beyond theme toggle, FAQ ARIA, and footer year; use raster images, inline SVGs, or emoji icons; use `#ffffff` as page background
