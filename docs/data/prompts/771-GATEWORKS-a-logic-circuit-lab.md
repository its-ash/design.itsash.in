# THEME: GATEWORKS - a logic circuit lab
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Industrial/Technical, 2020s contemporary; precision lab-bench aesthetic; monochrome charcoal/slate palette, crisp 1px borders, small radii, grid-aligned layout, generous whitespace; signature effect: hover feedback on every interactive element
- brand: GATEWORKS, browser-based logic circuit design & simulation (drag-and-drop gates AND/OR/NOT/XOR/NAND, live truth tables, waveform simulation, Verilog/PNG export, shareable links, classroom mode); precise engineer-to-engineer English copy; mono microcopy (`// SECTION_LABELS`, `0 | 1` bits, `AND · OR · XOR` tags); fictional plausible testimonials; no external images or SVGs

## TOKENS
- light: default/canonical; `--bg-primary:#e8e8f0` (never `#ffffff`); `--bg-secondary:#fefefe`; `--bg-inset:#c8ccd8` (inset panels, code chips, hero visual canvas); `--primary:#14161c` (pairs w/ light text); `--secondary:#262a34` (dark bands e.g. final CTA, pairs w/ light text); `--text-primary:#14161c`; `--text-secondary:#5a5f70`; `--border-default:#c8ccd8`; `--text-success:#1b7f3c`; `--border-success:#1b7f3c`; `--text-error:#b3261e`; `--border-error:#b3261e`
- dark: `@media (prefers-color-scheme: dark)` + `[data-theme="dark"]` / `[data-theme="light"]`; `--bg-primary:#14161c`; `--bg-secondary:#262a34`; `--bg-inset:#2e3340`; `--primary:#c8ccd8` (inverts, pairs w/ `#14161c`); `--secondary:#2e3340`; `--text-primary:#e8e8f0`; `--text-secondary:#c8ccd8`; `--border-default:#2e3340` (interactive borders brighten to `#5a5f70` on hover); `--text-success:#4ade80`; `--border-success:#4ade80`; `--text-error:#ff8a80`; `--border-error:#ff8a80`
- shape: `--radius-sm:2px`; `--radius-md:6px`; `--radius-lg:10px`; `--shadow-sm`; `--shadow-md`; `--spacing-gap:1.5rem`; `--spacing-section:clamp(4rem, 8vw, 7rem)`; `--z-dropdown:100`; `--z-modal:1000`; `--z-toast:1100`
- motion: `--transition-fast:120ms`; `--transition-normal:240ms`; `--ease-standard:cubic-bezier(0.2, 0, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Space Grotesk'` (600/700 headings); `--font-base:'Inter'` (400/500/600 body); `--font-mono:'JetBrains Mono'` (400/500 technical accents, eyebrows, footnotes)
- scale: fluid `clamp()`; body `16-18px`; hero `h1` `clamp(2.25rem, 5vw, 3.75rem)`
- icons: Material Symbols Outlined (variable font via `font-variation-settings`); glyphs: `memory`, `developer_board`, `grid_view`, `rule`, `show_chart`, `design_services`, `monitoring`, `ios_share`, `format_quote`, `check`, `expand_more`, `close`, `dark_mode`, `light_mode`, `progress_activity`, `error`, `mail`, `forum`, `arrow_forward`

## COMPONENT OVERRIDES
- btn: `--radius-sm`, `--font-base`; hover `translateY(-2px)` + brightness/shadow shift; active `scale(0.97)`; `.is-loading` rotates `progress_activity`; `.btn--primary`, `.btn--secondary`, `.btn--danger`
- card: `--bg-secondary`, `1px` `--border-default`, `--radius-md`, `--shadow-sm`; hover `translateY(-2px)`, `--shadow-md`, border brightening
- other: Flexbox layout (`align-items:center` default); BEM naming exclusively; Hero "Watch the Demo" modal (`role="dialog"`, `aria-modal="true"`, loading spinner -> error fallback w/ retry) showing CSS-animated logic-gate/truth-table visual (`0|1` mono bits, pulsing traces, `aria-hidden="true"`)

## SECTIONS
- header: sticky solid bg w/ `1px` bottom border (`--z-dropdown`); Space Grotesk "GATEWORKS" + `memory` icon; links Features, How It Works, Pricing, FAQ (color shift + underline slide hover); theme toggle (`dark_mode`/`light_mode`); compact `.btn--primary` "Start Building"; mobile disclosure menu
- hero: 2-col flex (text left, visual right; stacked mobile; `align-items:center`); mono eyebrow `// LOGIC CIRCUIT LAB`; `h1`, subheadline, primary CTA (to `#pricing`), secondary "Watch the Demo" (modal); visual: CSS-drawn circuit board on `--bg-inset` (`repeating-linear-gradient` grid, bordered trace lines, pulsing node dots, gate chips w/ Material Symbols, `aria-hidden`); optional mono stat chips (`14 gate types · 0 setup · 100% in-browser`)
- features: eyebrow `// FEATURES`, heading, intro; 3 cards: Visual Gate Builder (`grid_view`), Truth Table Engine (`rule`), Live Waveform Simulation (`show_chart`); icon tile, mono tag (`AND · OR · XOR`), `h3`, copy, "Learn more" link
- how_it_works: 3 steps w/ mono numerals `01 / 02 / 03`, CSS pseudo-element connector line, icons (`design_services`, `monitoring`, `ios_share`): Design (drag gates) -> Simulate (run signals, live truth tables) -> Ship (export Verilog/PNG or share link); flex row desktop, column mobile
- testimonials: 3 cards w/ `format_quote`, quote, author, role, mono company label, CSS initials-avatar circle
- pricing: 3 tiers w/ mono codes: BREADBOARD (`$0`: 3 boards, 8 basic gates, 1 collaborator, community projects), FAB (`$19/mo`, highlighted "MOST POPULAR" mono badge, stronger border, `--shadow-md`, slight elevation: unlimited boards, all 14 gate types, waveform simulator, Verilog export, 5 collaborators), FOUNDRY (`$49/user/mo`: FAB + shared component libraries, version history, SSO, priority support); `check` lists, CTAs to Final CTA form; mono footnote (`* Prices in USD, per month`)
- faq: 5 items (installation-free browser use, export formats, classroom/education use, trial limits, team discounts); `grid-template-rows: 0fr -> 1fr` panel, `expand_more` 180deg rotation
- cta: inverted band (light `--secondary` `#262a34` dark surface + light text; dark elevated `--bg-secondary` + `--border-default`); headline, copy, email `.input-group` (loading -> "You're on the list" + `check` icon)
- footer: subtle top border; brand block (logo, 1-line mission, `mail`, `forum`, generic social icon); 3 columns: Product (Features, Pricing, Changelog), Resources (Docs, Truth Table Guide, Community), Company (About, Careers, Contact); bottom bar w/ mono `© 2025 GATEWORKS` + Privacy/Terms; underline slide hovers

## DO / DONT
- do: draw all circuit/truth-table motifs in pure CSS (borders, gradients, pseudo-elements); use `aria-current` on active nav links; style `.btn--danger` distinctly in both modes
- dont: use `#ffffff` as page background; use inline SVGs, local image files, or emoji icons; invent extra components beyond listed sections
