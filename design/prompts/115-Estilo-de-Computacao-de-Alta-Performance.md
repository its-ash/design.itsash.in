# THEME: High-Performance Computing Style (Estilo de Computacao de Alta Performance)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Dark Tech & Cyber; 2026+ HPC Dominance; powerful, technical, modern, cutting-edge, efficient; performance red accents on pure black, CSS processor die visualizations, server-rack module panels, data/heat flow animations
- brand: Fictional 2026+ next-gen data-center server processor line (invent one coherent product name, tagline, spec numbers across all sections); realistic technical English copy, no lorem ipsum

## TOKENS
- light: none (Dark-Only exception: permanent dark theme in `:root`; no light palette, no theme toggle, no `localStorage`, no `prefers-color-scheme`)
- dark: `:root` permanent; `--primary: #ED1C24` (Performance Red); `--secondary: #00BFFF` (Electric Blue); `--bg-primary: #000000`; `--bg-secondary: #111111`; `--bg-elevated: #1A1A1A`; `--text-primary: #FFFFFF`; `--text-secondary: #C0C0C0` (Silver); `--text-muted: #CCCCCC` (fine print); `--text-success: #00FF00`; `--text-error: #ED1C24`; `--border-default: #333333`; `--border-error: #ED1C24`; `--border-success: #00FF00`; `--border-accent: #00BFFF`; `--shadow-glow-red: 0 0 24px rgba(237,28,36,0.35)`; `--shadow-glow-blue: 0 0 24px rgba(0,191,255,0.30)`; `--shadow-inset: inset 0 0 15px rgba(0,0,0,0.7)`; `--glow-text-red: 0 0 8px rgba(237,28,36,0.5)`; faint red radial glow + subtle CSS grid/scanline gradient texture
- shape: `--radius-sm: 2px`, `--radius-md: 4px`, `--radius-lg: 8px` (sharp technical corners); `--shadow-sm`, `--shadow-md` (deep black); `--spacing-gap`; `--z-dropdown: 100`, `--z-modal: 1000`, `--z-toast: 1100`
- motion: `--transition-fast: 150ms`, `--transition-normal: 300ms`, `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `@keyframes chip-glow` (`animation: chip-glow 5s linear infinite alternate` pulsing red heat glow); hero 3D `perspective: 1200px`, `transform-style: preserve-3d`, subtle idle `rotateX`/`rotateY` tilt (optional JS pointer tilt); data-flow moving gradient dash pulses; IntersectionObserver counters + scroll reveals; `prefers-reduced-motion: reduce` disables all motion and snaps counters to final values

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Roboto', sans-serif` (400/500/700/900) for body/display; `--font-mono: 'Roboto Mono', monospace` (400/500/700) for metrics, data readouts, overline labels (`// MODULE 01 - COMPUTE`), technical annotations
- scale: fluid `clamp()` sizing; heavy display H1 with `text-shadow: var(--glow-text-red)` on key words
- icons: Google Material Symbols (Outlined) with variable settings (`FILL`, `wght`, `GRAD`, `opsz`); signatures: `speed`, `bolt`, `hub`, `star`, `check`, `menu`, `close`, `arrow_upward`, `mail`, `rss_feed`

## COMPONENT OVERRIDES
- btn: `.btn--primary` (red `--primary` fill, bold white text, red glow hover), `.btn--secondary` (transparent, 1px silver border, white text), `.btn--danger`; electric blue focus ring
- card: `--bg-secondary`, `1px solid var(--border-default)`, `border-left: 3px solid var(--primary)`, `var(--shadow-inset)`, `--radius-md`; hover `translateY(-2px)` + intensified border/glow + icon glow
- other: pure-CSS processor die (bordered square module, inner CSS grid of core cells, glowing traces, bracket corners); bottom-right `.toast` region (`--bg-elevated`, red border, `--z-toast`); optional fixed back-to-top button (`arrow_upward`, `--z-dropdown`); `<details>`/`<summary>` or ARIA button FAQ with `grid-template-rows: 0fr -> 1fr`; conditional Demo modal if added

## SECTIONS
- header: slim sticky; CSS-built square die logo mark + product name; nav (Features, How It Works, Testimonials, Pricing, FAQ); red `.btn--primary` CTA (anchors to Final CTA + focuses input); scroll adds translucency/blur + bottom border; mobile hamburger vertical flex list
- hero: full-viewport black + faint red radial glow + CSS grid/scanline; Roboto Mono overline (`// NEXT-GEN SERVER PROCESSORS - 2026`), heavy H1 with `--glow-text-red` keywords, silver subheadline, `.btn--primary` + `.btn--secondary`; 3D CSS processor die (`chip-glow` + data-flow pulses); 3-4 mono counting metrics (e.g., `128 CORES`, `9.8 TFLOPS`, `5.0 GT/s`, `2.1x EFFICIENCY`, final SR-only/`aria-live` once without announcing every tick)
- features: mono overline, H2, 3 `.card` rack modules (`speed`, `bolt`, `hub`) covering raw performance, energy efficiency, scalability/reliability
- how_it_works: 3 mono steps (`01`/`02`/`03`, e.g., Deploy -> Orchestrate -> Scale) with Material icons; horizontal flex row on desktop with animated gradient-dash data-flow connector, vertical on mobile
- testimonials: 3 `.card`s with `border-left: 3px solid var(--primary)`, silver quote, optional `star`s, CSS monogram avatar (bordered circle, red accent), white name, mono role + company
- pricing: 3 `.card`s (e.g., Single Node / Cluster / Data Center); middle highlighted (red border, `--shadow-glow-red`, mono `MOST POPULAR` red badge, slight elevation, `.btn--primary`; others `.btn--secondary`); mono price, `check` (`--text-success`) / muted dash icons; CTA click triggers loading + `aria-live` toast or scroll to Final CTA
- faq: mono overline + H2; 5-6 realistic Q&As (performance, compatibility, power/cooling, support, deployment)
- cta: full-width black + red radial glow, centered flex col, glowing H2, `.input-group` email + `.btn--primary` (simulated loading -> green check + `aria-live` confirmation)
- footer: logo mark + 1-line desc; 3-4 link columns (Product, Resources, Company, Legal; `href="#"` allowed here); `mail`/`rss_feed` or text social links; mono `--text-muted` copyright/fine print; optional back-to-top

## DO / DONT
- do: reserve `--primary` red `#ED1C24` for accents, large display text, glows, and UI borders; use `--secondary` electric blue for focus rings; keep body text white/silver on `#000000`/`#111111`
- dont: add light mode or theme toggle; use red `#ED1C24` for small body copy; use images or inline SVGs; announce every counter animation tick to screen readers
