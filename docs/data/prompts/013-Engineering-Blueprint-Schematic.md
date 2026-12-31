# THEME: Engineering Blueprint Schematic
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Technical, precision, engineered, modern industrial; engineer's drafting sheet with dark blue paper, cyan schematic linework, orange annotation accents, monospaced type; keywords: blueprint, schematic, engineering, technical, grid, angular, wireframe, cyan, dark blue
- brand: Data & Engineering platform (precision data pipelines, telemetry, observability); technical English copy; dark-first theme (dark is default and dominant; light mode is a drafting-paper variant, never generic light)

## TOKENS
- dark: default `:root`; `--bg-primary: #0b1623` (drafting paper); `--bg-secondary: #0f1e2e` (elevated panel); `--text-primary: #f0f0f0`; `--text-secondary: #8b9bb4` (dim annotation); `--primary: #ff9f30` (orange CTAs, highlights, annotations); `--primary-contrast: #0b1623`; `--secondary: #4dd0e1` (schematic cyan wireframes, leader lines, focus rings); `--grid-line: #1c2b3a`; `--grid-size: 20px`; `--text-success: #00ff9d`; `--text-warning: #ff9f30`; `--text-error: #ff5252` (derived); `--border-default: #1c2b3a`; `--border-success: #00ff9d`; `--border-error: #ff5252`; `--glow-cyan: 0 0 10px rgba(77,208,225,.28)`
- light: Drafting Paper variant (loads if `prefers-color-scheme: light` with no stored choice, or toggled); `--bg-primary: #fefefe` (never `#ffffff`); `--bg-secondary: #eef2f7`; `--text-primary: #0b1623`; `--text-secondary: #46586e`; `--grid-line: #d8e1ea`; `--primary: #b45309`; `--primary-contrast: #fefefe`; `--secondary: #0e7490`; `--text-success: #00875a`; `--text-error: #d32f2f` (darkened for WCAG AA)
- shape: `--radius-sm: 0`; `--radius-md: 2px`; `--radius-lg: 4px` (angular sharp corners); `--shadow-sm: 0 2px 8px rgba(0,0,0,.35)`; `--shadow-md: 0 8px 24px rgba(0,0,0,.45)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`; container max-width ~72rem
- motion: `--transition-fast: 150ms`; `--transition-normal: 250ms`; `--ease-standard: cubic-bezier(.4, 0, .2, 1)`; glow/pulse/float animations gated behind `@media (prefers-reduced-motion: no-preference)`; reduced-motion preserves opacity-only feedback

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'JetBrains Mono', monospace` (400/500/700; headings, nav, buttons, labels, annotations); `--font-body: 'Inter', sans-serif` (400/500; long-form copy in Testimonials/FAQ)
- scale: fluid `clamp()` headings; uppercase letter-spaced annotation labels ("FIG. 01", "SECTION A-A", "REV 2.4")
- icons: Google Material Symbols (Outlined) only; glyphs: `schema`, `precision_manufacturing`, `monitoring`, `task_alt`, `terminal`, `hub`, `insights`, `speed`, `expand_more`, `close`, `dark_mode`, `light_mode`

## COMPONENT OVERRIDES
- btn: sharp corners; uppercase JetBrains Mono label; `.btn--primary` (`--primary` fill, `--primary-contrast` text), `.btn--secondary` (transparent, 1px `--secondary` border/text), `.btn--ghost`, `.btn--danger`; focus `outline: 2px solid var(--secondary); outline-offset: 2px`; hover brightness/shadow + subtle glow
- card: sharp corners; `--bg-secondary`, 1px `--border-default`, `.corner-brackets` (`::before`/`::after` L-shaped borders in `--primary` or `--secondary`); hover `translateY(-2px)`, border `--secondary`, `--shadow-md` + `--glow-cyan`; focus-within border shifts to `--primary`
- other: `.blueprint-grid` (`linear-gradient` 20px grid on `body`, reinforced in Hero/CTA); `.leader-line` (pseudo-element `border-left` + `border-bottom` elbows ending in uppercase `--text-secondary` labels); `.input-group` cyan focus ring; "Request Demo" modal (`role="dialog"`, triggered by Header CTA and Pricing Enterprise CTA); custom CSS (optional `@layer`) + strict BEM

## SECTIONS
- header: sticky; wordmark + technical Material Symbol; anchor links (Features, How It Works, Pricing, FAQ) with cyan underline-offset hover/focus; theme toggle (`dark_mode`/`light_mode`); `.btn--primary` "Request Demo"; <768px hamburger (`--z-dropdown`)
- hero: 2-col flex; eyebrow + `.leader-line` ("DWG NO. ENG-2025 · REV 2.4 · SCALE 1:1"); H1 + subheadline; `.btn--primary` "Start Building" + `.btn--secondary` "View Documentation"; CSS-only exploded-view wireframe (1px `var(--secondary)` bordered divs, dashed connectors, `translate`/`rotate` offsets, `--glow-cyan`, "FIG. 01 - PIPELINE SCHEMATIC"); status strip (pulsing success dot + "ALL SYSTEMS NOMINAL")
- features: drawing title block header ("FIG. 02 - SYSTEM CAPABILITIES"); 3 `.card`s with framed Material Symbol plate, index (`SYS-01`..`SYS-03`), title, description, "View spec ->" link; topics: precision data pipelines, real-time telemetry, automated quality gates
- how_it_works: "ASSEMBLY INSTRUCTIONS" framing; 3 steps with oversized outlined numerals `01`/`02`/`03` joined by pure-CSS dashed cyan connector (horizontal desktop, vertical mobile); title + description
- testimonials: 3 field/inspection report cards: quote, divider, author (name, role, company), metadata row with `task_alt` success icon ("VERIFIED · 99.99% UPTIME")
- pricing: "PROCUREMENT SPECIFICATIONS"; 3 tiers (Draft, Engineer, Enterprise); middle tier highlighted (orange `--primary` border, "RECOMMENDED SPEC" label, elevated shadow, `.btn--primary`); outer tiers `.btn--secondary`; Enterprise CTA opens modal; optional monthly/annual toggle (`aria-pressed`, `aria-live`)
- faq: 5-6 native `<details>`/`<summary>` items; rotating 180deg `expand_more`, smooth reduced-motion-aware open/close
- cta: full-width panel with intensified `.blueprint-grid` + `.corner-brackets`; H2, copy, email `.input-group` + `.btn--primary` (focus -> invalid -> valid -> loading -> success flow)
- footer: brand + tagline, secondary link groups (Product, Company, Resources), Material Symbol social icons, copyright + drafting annotations ("SHEET 1 OF 1 · SCALE 1:1")

## DO / DONT
- do: keep `:root` dark by default; make light mode a Drafting Paper variant (`#fefefe` + darkened AA accents); build wireframes, leader lines, corner brackets purely in CSS; apply `.blueprint-grid` to body/Hero/CTA
- dont: use `#ffffff`, inline SVGs, images, or local icon files; mix utility CSS frameworks with BEM; hardcode hex outside `:root`; render a generic light theme
