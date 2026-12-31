# THEME: CAD-Inspired Blueprint
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Computer Aided Design technical engineering aesthetic; dark blueprint blue canvas, fine-line white vector mesh, mechanical gear motifs, CSS flowchart connectors, modular schematic blocks, gold guide-line annotations; dark-first default on initial visit regardless of `prefers-color-scheme`, then persist `theme` in `localStorage`
- brand: fictional collaborative CAD & engineering-data SaaS (e.g., DraftLine, VectorForge); real English copy; zero lorem ipsum

## TOKENS
- dark: `:root` default; `--primary: #E85D35` (accent orange); `--primary-strong: #C7431F` (AA contrast fallback); `--secondary: #FFD700`, `--guide-line: #FFD700` (guide-line gold); `--bg-primary: #1C4E80` (blueprint blue); `--bg-secondary: #16395F` (panel blue); `--text-primary: #FFFFFF`; `--text-secondary: #AAAAAA`; `--text-success: #4ADE80`; `--text-error: #FF6B6B`; `--border-default: rgba(255,255,255,0.30)`; `--border-error: #FF6B6B`; `--border-success: #4ADE80`; `--grid-line: rgba(255,255,255,0.10)` (`#FFFFFF1A`); `--grid-line-major: rgba(255,255,255,0.18)`
- light: `[data-theme="light"]`/`.light` "draft paper" variant; `--bg-primary: #F2F5F9`; `--bg-secondary: #E7EDF4`; `--text-primary: #16395F`; `--text-secondary: #5A6B7F`; `--grid-line: rgba(28,78,128,0.10)`; `--guide-line: #A67C00` (darkened for text); `--border-default: rgba(28,78,128,0.30)`; near-white capped at `#fefefe`/paper tones
- shape: sharp technical corners `--radius-sm: 2px`, `--radius-md: 4px`, `--radius-lg: 8px`; deep blue-black `--shadow-sm`, `--shadow-md` (`0 2px 8px rgba(6,20,38,0.35)`); `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`, `--z-modal: 1100`, `--z-toast: 1200`
- motion: `--transition-fast: 150ms`, `--transition-normal: 250ms`, `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; slow CSS rotation on decorative gears; disable gear rotation, transforms, and smooth scroll under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'JetBrains Mono', 'Consolas', 'Monaco', monospace`; load `JetBrains Mono` (400/500/700) via Google Fonts `<link>`; system fonts kept strictly as fallbacks
- scale: single `h1`, logical heading hierarchy; uppercase letter-spaced monospace button labels; monospace coordinate readouts (e.g., `X: 120.00 / Y: 45.00`)
- icons: Google Material Symbols Outlined only (`settings`, `precision_manufacturing`, `engineering`, `grid_on`, `straighten`, `hub`, `check`, `close`, `menu`, `format_quote`, `star`, `progress_activity`, `light_mode`, `dark_mode`); raw inline SVGs and local icon files forbidden

## COMPONENT OVERRIDES
- btn: uppercase letter-spaced monospace; focus `outline: 2px solid var(--secondary); outline-offset: 2px`; active `scale(0.97)`; loading spinner or rotating `progress_activity` preserving dimensions; `.btn--danger` visually distinct red in both themes
- card: `1px solid var(--border-default)`, `var(--bg-secondary)` surface, `--radius-md`, CAD corner "selection handle" ticks via `::before`/`::after`; hover `translateY(-2px)` + shadow shift + border shift toward `--guide-line`/`--primary`; `.card--featured` uses `--guide-line` border
- other: fixed `body::before` blueprint grid (`inset: 0`, `pointer-events: none`, negative z, 50px minor `--grid-line` + 250px major `--grid-line-major`); CSS gold dashed dimension lines with arrowheads and coordinate labels via borders/pseudo-elements; CSS flowchart connector lines/arrows as section dividers; `.input-group` focus uses gold outline ring; `.modal` opened by "Book a Demo" in Final CTA

## SECTIONS
- header: sticky; Material Symbol + wordmark logo; nav (Features, How It Works, Pricing, FAQ); `light_mode`/`dark_mode` toggle; "Get Started" `.btn--primary`; mobile `menu` disclosure at `--z-dropdown`
- hero: `h1`, subcopy, primary + outline CTAs; CSS schematic of modular blocks linked by flowchart lines, gold dimension-line annotations, slow-rotating `aria-hidden` gear icons, coordinate readout
- features: 3 `.card` items with Material Symbol icons, titles, and engineering copy
- how_it_works: 3 numbered steps (`01`/`02`/`03`) joined by CSS flowchart connector lines (horizontal desktop, vertical mobile)
- testimonials: 3 quote cards with `format_quote` icon, CSS initials avatars (no external images), name + role, `star` rating icons
- pricing: 3 tiers; middle `.card--featured` with `--guide-line` border and "MOST POPULAR" badge; `check`-icon feature lists; per-tier CTA
- faq: 5-6 accessible accordion items
- cta: blueprint "title block" panel (bordered cells mimicking a CAD drawing title block); email capture `.input-group`; "Book a Demo" button triggering `.modal`
- footer: secondary link columns (Product, Company, Resources), Material Symbol social icons, copyright, back-to-top link

## DO / DONT
- do: default to dark blueprint on first visit regardless of `prefers-color-scheme`; reserve `#E85D35` for large/bold text, icons, borders, and CTA fills with bold white text (use `--primary-strong` `#C7431F` where orange fails AA); bind all decorative grid/gear/annotation layers with `inset: 0`, `aria-hidden="true"`, `pointer-events: none`
- dont: use pure `#FFFFFF` backgrounds in light mode (use `#F2F5F9`/paper/`#fefefe`); use raw inline SVGs, local icon files, or external avatar images; let fixed blueprint layers cause horizontal overflow
