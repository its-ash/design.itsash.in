# THEME: Blueprint / Technical Drawing
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Data & Engineering, drafting heritage; grid paper, dimension lines, crosshair ticks, callouts, monospace annotations; straight edges (`0px` radius); Full Light ("Drafting Paper": blue ink on paper) + Full Dark ("Cyanotype": white line-work on cyanotype blue).
- brand: Invented product `DraftLine` (data-pipeline design, versioning, and observability platform for data engineering teams); realistic English copy with plausible metrics; no lorem ipsum.

## TOKENS
- light: "Drafting Paper" (`:root` + `.light`): `--bg-primary:#f2f7fc` (never `#ffffff`); `--bg-secondary:#e6eff9`; `--bg-elevated:#dcebf8`; `--primary:#0d3b66`; `--secondary:#8a5a00` (amber ink); `--accent:#ffb703` (decorative line-work only, never text on light); `--text-primary:#0d3b66`; `--text-secondary:#33597e`; `--text-success:#0e7a3f`; `--text-error:#b3261e`; `--border-default:#135a96`; `--border-success:#0e7a3f`; `--border-error:#b3261e`; `--grid-line:rgba(13,59,102,0.10)`; `--card-bg:rgba(254,254,254,0.7)`; `--shadow-sm:0 1px 0 rgba(13,59,102,0.18)`; `--shadow-md:0 2px 8px rgba(13,59,102,0.16)`; `--shadow-lg:0 6px 18px rgba(13,59,102,0.20)`.
- dark: "Cyanotype" (`.dark` + `@media (prefers-color-scheme: dark)`, class wins): `--bg-primary:#0d3b66`; `--bg-secondary:#0f4a7d`; `--bg-elevated:#135a96`; `--primary:#ffffff`; `--secondary:#ffb703`; `--accent:#ffb703`; `--text-primary:#eaf4ff`; `--text-secondary:#9fc4e6`; `--text-success:#7be3a2`; `--text-error:#ff8f8f`; `--border-default:#bcd9f0`; `--border-success:#7be3a2`; `--border-error:#ff8f8f`; `--grid-line:rgba(234,244,255,0.14)`; `--card-bg:rgba(255,255,255,0.03)`; `--shadow-sm:0 1px 0 rgba(255,255,255,0.15)`; `--shadow-md:0 2px 8px rgba(0,0,0,0.35)`; `--shadow-lg:0 6px 18px rgba(0,0,0,0.4)`.
- shape: `--radius-sm:0px; --radius-md:0px; --radius-lg:0px; --radius-pill:2px`; `--spacing-gap:1rem`, `--space-1` (4px) to `--space-24` (96px); `--dim-line:1px dashed var(--text-secondary)`; `--bg-grid` (2 `linear-gradient` layers over `--grid-line` at `24px 24px`, optional major grid every `120px` on `body`); `--z-dropdown:100; --z-modal:200; --z-toast:300`; near-white `#fefefe` only, never `#ffffff` page bg.
- motion: `--transition-fast:120ms`; `--transition-normal:200ms`; `--ease-standard:linear` (drafting aesthetic); disable transforms, shimmer, smooth scroll, and accordion animation under `prefers-reduced-motion: reduce`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Archivo` (400/500/600/700/800, `--font-base`/`--font-display`) + `IBM Plex Mono` (400/500/600, `--font-mono`); plain CSS (`.nav`, `.btn`, `.btn--primary`, `.card`, `.input`, `.badge` + BEM), no CSS frameworks.
- scale: `--text-xs` (`0.75rem`) to `--text-5xl` (`4rem`); H1 `clamp(--text-3xl, ..., --text-5xl)` tight-tracked; body `--text-base` line-height `1.6`; mono labels/callouts/buttons/wordmark/card titles uppercase (`0.06-0.08em` tracking).
- icons: Google Material Symbols Outlined (`light_mode`, `dark_mode`, `schema`, `account_tree`, `monitoring`, `format_quote`, `star`, `check`, `expand_more`, social links); zero inline SVGs, local icons, or emoji icons.

## COMPONENT OVERRIDES
- btn: mono uppercase, 1px solid border, `--radius-pill` (`2px`), transparent default; `.btn--primary` filled `--primary`, text `--bg-primary`; hover `rgba(255,255,255,0.08)` dark / `rgba(13,59,102,0.06)` light; focus-visible `2px solid var(--secondary); outline-offset:2px`; active `scale(0.97)`; `.btn--danger` via `--border-error`/`--text-error`.
- card: `border:var(--dim-line); border-radius:0; padding:var(--space-6); background:var(--card-bg)`; corner crosshair `+` tick marks via `::before`/`::after`; mono uppercase titles; hover `translateY(-2px)` + shadow shift; `:focus-within` border -> `--secondary`; `.card--skeleton` (`~600ms` initial paint on features) + `.card--empty`.
- other: `.field`/`.input` focus ring `box-shadow:0 0 0 1px var(--secondary)`; all blueprint flourishes (crosshair ticks, dimension arrowheads, connectors, grids) strictly CSS pseudo-elements/backgrounds (zero extra DOM nodes/SVGs); `.accordion` dashed separators, `expand_more` 180deg rotation at `--transition-normal`; optional pricing detail modal (`--z-modal`).

## SECTIONS
- header: sticky (`--z-dropdown`), semi-transparent blurred theme bg, dashed bottom border; mono wordmark `DRAFTLINE`, anchor links, theme toggle ("Switch to dark/light theme"), primary CTA "Start Drafting", mobile hamburger (`--z-dropdown`).
- hero: `SEC. 01 - HERO` (every section opens with monospace `SEC. 0X - ...` index over dashed rule, `--space-24` rhythm, `1200px` max container); 2-col desktop: left mono eyebrow `"DWG NO. 001 - DATA INFRASTRUCTURE"`, H1 (`"Draft your data pipelines like blueprints."`), subcopy, primary + secondary CTAs, mono line `"SCALE 1:1 · REV A · SHEET 1/1"`; right CSS-only schematic pipeline (`INGEST -> TRANSFORM -> SERVE` nodes, dashed borders, dimension arrowheads, mono callouts); optional `"TRUSTED BY DATA TEAMS AT"` mono text wordmarks.
- features: `SEC. 02 - FEATURES`; 3 `.card`s (`schema`, `account_tree`, `monitoring` in dashed squares), mono `FIG. 0X` callout, versioned schemas / lineage / live telemetry; `~600ms` skeleton reveal on load.
- how_it_works: `SEC. 03 - HOW IT WORKS`; `01 DRAFT`, `02 REVIEW`, `03 DEPLOY` in dashed squares; horizontal pseudo-element dimension-line arrowhead connectors on desktop, vertical on mobile.
- testimonials: `SEC. 04 - FIELD REPORTS`; 3 quote `.card`s with plausible data-engineering metrics, mono attribution (`- NAME · ROLE, COMPANY`), optional `format_quote` and 5 `star` icons.
- pricing: `SEC. 05 - PRICING`; Monthly/Annual segmented toggle (`aria-pressed`, `aria-live`); 3 tiers: `DRAFT` (free), `STUDIO` (featured: accent dashed border, `.badge` `"RECOMMENDED SPEC"`, elevation, `.btn--primary`), `ENTERPRISE`.
- faq: `SEC. 06 - FAQ`; 5-6 data-engineering Q&As (residency, integrations, versioning, pricing, onboarding, SLAs).
- cta: `SEC. 07 - START DRAFTING`; styled as engineering drawing title block (dashed grid rows of mono metadata: `PROJECT / DATE / REV / SHEET`) framing H2, copy, and `.field`/`.input` email form.
- footer: brand block + mono tagline, Product/Company/Resources columns, Material Symbol social links, bottom bar `© 2025 DRAFTLINE` + `REV A` + legal links.

## DO / DONT
- do: build all crosshairs, dimension arrowheads, grids, and the hero pipeline schematic strictly with CSS pseudo-elements and backgrounds; keep `border-radius:0` on containers and `2px` on `.btn`.
- dont: use `#ffb703` for text on light surfaces, `#ffffff` as page bg, CSS frameworks, inline SVGs/images/emojis, or extra DOM nodes for blueprint decorations.
