# THEME: Techwear
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Cyber-utility / dark-ninja apparel subculture (2014-present); all-black technical fabrics, straps, buckles, matte tactical surfaces, waterproof urban-ninja futurism, hard utilitarian edges
- brand: Invent one consistent wordmark (e.g., `NOKT`) for nav, footer, `<title>`; tactical English copy with uppercase micro-labels, mono spec codes, action verbs (DEPLOY, CONFIGURE, GEAR UP); suggested H1: "BUILT FOR THE URBAN GRID."

## TOKENS
- light: `.light` on `<html>` ("Daylight" variant); `--bg-primary: #eceef0` (matte concrete, never `#ffffff`; `#fefefe` only for elevated surfaces); ink text `#141618`; muted gray `#565c61` (>=4.5:1); darken `--primary: #4d7c0f`, `--secondary: #c2410c` for text/border usage (bright acid green/orange fail as text on light bg; keep bright fills only with dark text); set `color-scheme` per theme; `localStorage` key `techwear-theme` (saved -> `prefers-color-scheme` -> dark fallback)
- dark: `:root` brand default; `--bg-primary: #0b0c0d`; `--bg-secondary: #17181a`; `--bg-tertiary: #212325`; `--text-primary: #eceeef`; `--text-secondary: #9aa0a4`; `--primary: #c8ff3d` (acid green: CTAs, focus, success); `--secondary: #ff5b2e` (safety orange: badges, alerts, danger); `--strap: #55595c` (stitch/seam lines); `--border-default: #35383b`; `--text-success: #c8ff3d`; `--border-success: #c8ff3d`; `--text-error: #ff5b2e`; `--border-error: #ff5b2e`; `--stitch-line: repeating-linear-gradient(90deg, var(--strap) 0 6px, transparent 6px 11px)`
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px`; `--radius-pill: 999px`; `--shadow-sm: 0 1px 3px rgba(0,0,0,.5)`; `--shadow-md: 0 4px 10px rgba(0,0,0,.55)`; `--shadow-lg: 0 12px 28px rgba(0,0,0,.6)`; `--spacing-gap: 24px` + `--space-1`..`--space-24`; `--z-nav: 30`; `--z-dropdown: 40`; `--z-modal: 50`; `--z-toast: 60`; max-width ~1200px; breakpoints ~640/768/1024px
- motion: `--transition-fast: 120ms`; `--transition-normal: 240ms`; `--ease-standard: cubic-bezier(0.3, 0, 0.15, 1)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts only (`<link>` + `preconnect`): `--font-display: 'Oswald', 'Inter', sans-serif` (500/600/700, condensed substitute for Eurostile); `--font-base: 'Inter', system-ui, sans-serif` (400-700, substitute for Neue Haas Grotesk); `--font-mono: 'JetBrains Mono', ui-monospace, monospace` (400/500/700)
- scale: fluid `clamp()` type scale; Oswald 700 uppercase `letter-spacing: .08em` on buttons; condensed uppercase display H1
- icons: Google Material Symbols (Outlined variable font): `water_drop`, `shield`, `construction`, `bolt`, `check_circle`, `close`, `menu`, `dark_mode`, `light_mode`, `expand_more`, `mail`, `arrow_forward`; zero inline SVGs, local files, or emoji

## COMPONENT OVERRIDES
- btn: `.btn` (tertiary fill, `--border-default`), `.btn--primary` (acid-green fill, `#0b0c0d` text, buckle-notch `clip-path: polygon(10px 0, 100% 0, 100% calc(100% - 10px), calc(100% - 10px) 100%, 0 100%, 0 10px)`), `.btn--ghost` (transparent, 1px border), `.btn--danger` (safety-orange fill); render notch `clip-path` on `::before` fill + larger `::after` ring layer while keeping button element unclipped so `:focus-visible { outline: 2px solid var(--primary); outline-offset: 2px; }` is never clipped
- card: `--bg-secondary`, 1px `--border-default`, `--radius-lg`, `--shadow-md`, inset `--stitch-line` via `::after` near bottom; hover on interactive cards (pricing, testimonials): `translateY(-2px)`, `--shadow-lg`, brightened border
- other: clean hand-written CSS in `style.css` + BEM (`.nav`, `.btn`, `.card`, `.input`, `.badge`), no CSS framework; `.input` uses `--bg-tertiary`, `--border-default`, `--radius-sm`, dashed `--strap` bottom border, mono uppercase `<label>`, focus ring `color-mix(in srgb, var(--primary) 25%, transparent)`; mobile nav drawer (`<768px`, `menu`/`close`, blur backdrop, `--z-modal`, focus trap); FAQ accordion (`grid-template-rows: 0fr -> 1fr`, `expand_more` 180deg rotation)

## SECTIONS
- header: sticky (`--z-nav`), `--stitch-line` `::after`, wordmark, anchor links (Features, Process, Pricing, FAQ), `dark_mode`/`light_mode` toggle, compact CTA
- hero: `min-height: 90svh`, condensed uppercase H1, 1-line subcopy, mono "spec readout" chips, primary + ghost CTA, CSS-only faint technical grid via `repeating-linear-gradient` (optional diagonal strap band)
- features: 3 cards; Material Symbol in square buckle plate, mono spec code (e.g. `MOD-01 // WATERPROOF`), title, copy
- how_it_works: 3 steps with mono numerals `01 / 02 / 03`, `--stitch-line` connectors (horizontal desktop, vertical mobile)
- testimonials: 3 quote cards; square buckle-plate initials avatar (no photos), name + role in mono
- pricing: 3 tiers; middle tier featured (`--primary` border, "MOST DEPLOYED" badge, `--shadow-lg`), check icon feature lists, per-tier CTA
- faq: 5-item accordion
- cta: full-width band with headline + email capture form (label, `.input`, submit with simulated loading -> success feedback)
- footer: 3 link columns (Product / Company / Support), social icon links, copyright, mono small print

## DO / DONT
- do: apply signature `--stitch-line` seam to nav, cards (`::after`), and input bottom borders; use pure CSS decoration only; audit >=4.5:1 contrast for acid green and safety orange in `.light`
- dont: apply `clip-path` directly to `.btn` (clips focus ring); use `#ffffff` light bg, glossy gradients, soft rounded shapes, inline SVGs, or external images
