# THEME: Architectural Schematic
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: analytical, precise, clean, modern architecture, drafting paper (light) / blueprint (dark), floor plan lines, minimal, structured, dimension markers
- brand: fictional data-engineering platform (designing, documenting, validating, versioning data architectures like technical drawings); English copy only; Tailwind CSS CDN for structural flex/spacing/breakpoints + `style.css` BEM classes (`.card`, `.card__title`, `.card--featured`) bound to CSS variables

## TOKENS
- light: "Drafting Paper" (default); `--bg-primary: #F9F9F9`; `--bg-secondary: #FCFCFC` (Paper White; `#fefefe` if near-white needed, never `#ffffff`); `--text-primary: #222222`; `--text-secondary: #808080` (Pencil Grey); `--primary: #5B9BD5`; `--secondary: #4A90E2` (Drafting Blue); `--text-success: #1E7145`; `--text-error: #B3261E`; `--border-default: #DDDDDD`; `--border-error` / `--border-success` derived from hues; plus `--grid-line`, `--accent-strong`
- dark: "Blueprint Mode" (`@media (prefers-color-scheme: dark)` + `.dark` class on `<html>`); deep blueprint-blue canvas `--bg-primary` (`#0D2440` range), lighter blue surface `--bg-secondary`, light text `--text-primary` (`#EAF1F8` range), muted blue-grey `--text-secondary`, brightened accent `--primary` (`#7FB5E8` range), light line work for borders and blueprint grid
- shape: `--radius-sm: 0`; `--radius-md: 2px`; `--radius-lg: 4px`; minimal hairline `--shadow-sm`, `--shadow-md`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`; centered max-width container (~1200px)
- motion: `--transition-fast` (~120ms); `--transition-normal` (~240ms); `--ease-standard`; transforms, shimmer, and accordion height animations disabled under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Inter', 'Helvetica Neue', Helvetica, Arial, sans-serif` (400/500/600/700 via Google Fonts); `--font-mono: 'IBM Plex Mono', monospace` (400/500)
- scale: IBM Plex Mono uppercase (`letter-spacing: 0.08em-0.12em`) for annotations, dimension markers, figure tags (`FIG. 1.1`, `STEP 02`, `REV A`), and nav labels; annotation blocks use `border-left: 1px solid var(--border-default); padding-left: 20px;` for quotes, notes, and descriptions
- icons: Google Material Symbols Outlined (`square_foot`, `straighten`, `architecture`, `grid_on`, `design_services`, `schema`, `account_tree`, `deployed_code`, `storage`, `verified`, `dark_mode`, `light_mode`, `expand_more`)

## COMPONENT OVERRIDES
- btn: `.btn--primary` (Drafting Blue fill, Paper White text), `.btn--secondary`, `.btn--ghost` (transparent, 1px ink border), `.btn--danger` (distinct in both modes); 0-2px radius, 1px border; focus ring via `box-shadow`
- card: `.card` on `--bg-secondary`, `1px solid var(--border-default)`, CSS corner ticks/crosshair marks, mono `FIG.` label, minimal elevation; `.card--skeleton` shimmer; `.card--empty`
- other: subtle drafting grid via CSS `repeating-linear-gradient` (1px lines, ~32px cells, very low opacity); CSS-only dimension markers (pseudo-elements + borders, horizontal/vertical hairlines with end ticks + centered mono label e.g. `SECTION 02 - FEATURES`, `SCALE 1:100`, `GRID 8PT`) as section dividers/labels; 1px-2px technical line art everywhere; dashed logic-flow connectors

## SECTIONS
- header: sticky; wordmark, mono uppercase anchor nav links, `dark_mode`/`light_mode` toggle, mobile nav toggle, skip-to-content link
- hero: precision-focused headline (e.g. "Draft your data architecture with engineering precision."), subhead, primary + secondary CTAs; pure-CSS schematic illustration (nested bordered rectangles forming abstract floor-plan/data-pipeline diagram with dashed connectors and dimension callouts, no external images)
- features: 3 cards: Schema Blueprints; Dependency & Lineage Mapping; Versioned Revisions
- how_it_works: 3 steps connected by dashed logic flows: 01 Draft -> 02 Validate -> 03 Deploy
- testimonials: 3 realistic quotes from fictional data engineers/architects with annotation-block `border-left` styling
- pricing: 3 tiers with feature checklists (e.g. Draftsman Free, Studio Pro highlighted "Most Popular", Firm Enterprise)
- faq: 5-6 technical questions (integrations, exports, versioning, security, teams) in accessible accordion (`expand_more` rotates on open)
- cta: email capture `.input-group` with client-side validation and visible submit success state
- footer: secondary link columns (Product, Resources, Company, Legal) styled like an architectural title block + copyright

## DO / DONT
- do: build drafting grid, dimension markers, corner crosshairs, and hero schematic purely in CSS; keep `'Helvetica Neue', Helvetica, Arial, sans-serif` as system fallback after Inter
- dont: use heavy shadows, large radii (>4px), or external images for the hero schematic; mix BEM with non-BEM conventions
