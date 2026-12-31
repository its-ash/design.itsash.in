# THEME: Engineering Blueprint Schematic
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Modern Industrial; technical, precise, engineered; live engineering drawing aesthetic with drafting grid, hairlines, angular leader lines, exploded-view wireframes, mono annotations, title blocks, neon-like line visibility
- brand: single consistent fictional Data & Engineering telemetry/data platform (e.g., "STRATA"); realistic English copy, real-sounding names/roles, no lorem ipsum

## TOKENS
- dark: dark-only native theme in `:root` with `color-scheme:dark`; `--bg-primary:#0b1623`; `--bg-secondary:#0f1e2e`; `--bg-elevated:#142838`; `--text-primary:#f0f0f0` (~15:1 on bg); `--text-secondary:#8b9bb4` (~6:1); `--primary:#ff9f30`; `--secondary:#4dd8ff` (~10:1); `--accent:#ff9f30`; `--accent-ink:#0b1623` (~8.4:1 on `--primary`); `--grid-line:#1c2b3a`; `--text-success:#00ff9d`; `--text-warning:#ff9f30` (matches `--primary`, never color-only); `--text-error:#ff4d5e`; `--border-default:#1c2b3a`; `--border-accent:#ff9f30`; `--border-success:#00ff9d`; `--border-error:#ff4d5e`
- light: none (dark-only per spec; do NOT build light palette, toggle, or `localStorage` persistence; if `.light` ever added later, token-only override with `#fefefe` surfaces, never `#ffffff`)
- shape: angular geometry `--radius-sm:0`, `--radius-md:2px`, `--radius-lg:4px`; `--shadow-sm:0 1px 2px rgba(0,0,0,0.45)`, `--shadow-md:0 6px 20px rgba(0,0,0,0.55)`, `--shadow-glow-cyan:0 0 14px rgba(77,216,255,0.22)`, `--shadow-glow-accent:0 0 14px rgba(255,159,48,0.28)`; `--spacing-gap:1.5rem`; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`
- motion: `--transition-fast:120ms`, `--transition-normal:240ms`, `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; `@media (prefers-reduced-motion:no-preference) { html { scroll-behavior:smooth; } }`; `prefers-reduced-motion:reduce` disables transforms, shimmer, parallax, and smooth scroll (instant opacity only)

## TYPOGRAPHY & ICONS
- fonts: `'JetBrains Mono', 'Courier New', monospace` (`--font-base`, Google Fonts weights 400, 500, 700, 800 with `preconnect`, sole typeface); headings 700/800, body 400, micro-labels uppercase with `0.08em-0.15em` letter-spacing
- icons: Google Material Symbols (Outlined) only (`architecture`, `precision_manufacturing`, `straighten`, `grid_4x4`, `hub`, `bolt`, `memory`, `speed`, `verified`, `check`, `check_circle`, `error`, `close`, `menu`, `expand_more`, `format_quote`, `grade`, `progress_activity`); no inline SVG, local icon files, or emoji

## COMPONENT OVERRIDES
- btn: `--radius-sm` (0), uppercase 700 `0.08em` tracking; `.btn--primary` (`--primary` fill, `--accent-ink` text), `.btn--outline` (1px `--secondary` border, `--text-primary`), `.btn--ghost` (cyan text), `.btn--danger` (`--text-error` border/fill + warning icon, distinct from orange primary); `:focus-visible` `2px solid var(--secondary)` `outline-offset:2px`; `.is-loading` (`progress_activity` or CSS border spinner); `.is-success`/`.is-error` (`check_circle`/`error` + token color)
- card: `--bg-secondary`, `1px solid var(--border-default)`, relative crosshair/annotation pseudo-elements; hover `translateY(-2px)`, `--secondary` border, `--shadow-glow-cyan` + `--shadow-md`; `:focus-within` `--primary` border; `.card--skeleton` shimmer; `.card--empty`; variants `.card--feature`, `.card--step`, `.card--testimonial`, `.card--pricing`, `.card--pricing--featured`
- other: CSS drafting grid on `body` (`20px 20px` 1px `--grid-line` linear-gradients + optional `100px` major grid); corner registration crosshairs `+` via `::before`/`::after`; angular 1px dashed cyan elbow leader lines (`aria-hidden="true"`); mono dimension callouts (`±0.001`, `SCALE 1:1`, `REV A`, `FIG. 01`); section headers `SEC. 0X // <NAME>` + H2 + dashed rule; modal (`rgba(4,10,18,0.75)` gridded backdrop, `close` icon); FAQ accordion JS-collapsed on init (all answers visible without JS) via `grid-template-rows:0fr -> 1fr`; `.input-group__error` reserved `min-height`

## SECTIONS
- header: sticky translucent `--bg-primary` + `backdrop-filter:blur`, `border-bottom:1px solid var(--border-default)`, JS scroll shadow class; bordered square `architecture` logo + wordmark; uppercase micro-label nav links with dashed-underline hover; primary CTA; mobile hamburger (`menu`, `--z-dropdown`, `Esc` closes)
- hero: framed `1px solid var(--border-accent)` + corner crosshairs; 2-col flex (stacks <1024px); left: eyebrow `TECHNICAL BRIEF - REV A`, H1, subcopy, `.btn--primary` + `.btn--outline`, 3 hairline-separated dimension stats (`±0.001 TOLERANCE`, `99.98% UPTIME`, `4.2B PTS/DAY`); right: CSS-only exploded-view wireframe (1px solid/dashed `--secondary` boxes, crosshair ticks, dashed leader lines to `SENSOR ARRAY`/`DATA CORE`, Material icons, caption `FIG. 01 - SYSTEM OVERVIEW`, `aria-hidden="true"`)
- features: `SEC. 02 // FEATURES`; 3 `.card--feature` (`align-items:stretch` with CSS comment); bordered icon chip, H3, copy, `FIG. 0X` annotation (e.g., Precision Ingestion, Real-time Telemetry, Fail-safe Redundancy)
- how_it_works: `SEC. 03 // HOW IT WORKS`; 3 steps with bordered number chips (`01`, `02`, `03` + cyan corner tick), H3, copy, Material icon; horizontal dashed connector through chips on desktop, left dashed rail on mobile
- testimonials: `SEC. 04 // FIELD REPORTS`; 3 equal-height `.card--testimonial`: `format_quote`, quote, 5x `grade` icons + `5/5` text label, square CSS initials avatar + author/role/company, rotated `QC PASSED` success-bordered stamp (`aria-hidden="true"`)
- pricing: `SEC. 05 // PRICING`; 3 equal-height `.card--pricing` with plan code (`PLAN A-01 // MONITOR`), price + `/MO`, `check` list, CTA scrolling to Final CTA; middle `.card--pricing--featured` (`1px solid var(--border-accent)`, `PRIMARY SPEC` badge, `--shadow-glow-accent`, `.btn--primary`; side tiers `.btn--outline`); footnote below row
- faq: `SEC. 06 // FAQ`; 5-6 items separated by `1px dashed var(--border-default)`, rotating `expand_more` or `add`
- cta: framed `--bg-secondary` panel (`1px solid var(--border-accent)` + crosshairs); headline, subcopy, inline email `.input-group` (stacks <640px) + `.btn--primary` + `aria-live` status (`TRANSMISSION RECEIVED - CHECK YOUR INBOX`)
- footer: `--bg-secondary` + top border; brand block + `[ SYSTEMS NOMINAL ]` status chip (success dot + text); 3-4 link columns (Product, Company, Resources, Legal) hovering cyan + underline; back-to-top link; bottom title-block bar of bordered cells (`© 2025 <BRAND>`, `DOC NO. LP-001`, `REV A`, `SHEET 1 OF 1`, `DO NOT SCALE DRAWING`, wraps on mobile)

## DO / DONT
- do: organize `style.css` in `@layer`s (`reset -> tokens -> components -> sections`) and carry BEM-only classes in HTML (Tailwind consumed via `@apply`/`@layer`); pair `--text-warning` (`#ff9f30`) with icon/text; verify zero horizontal overflow at `320px`
- dont: build a light palette, light/dark toggle, or `localStorage` theme persistence; use inline styles, inline event handlers, inline SVGs, emoji icons, or external JS libraries
