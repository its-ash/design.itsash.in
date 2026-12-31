# THEME: ZELLIGE - The Mosaic Maker
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s contemporary artistic/creative; sunlit Moroccan glazed ceramic wall; warm parchment, deep espresso ink, embossed neumorphic clay relief, translucent glass over kaleidoscopic tile fields; keywords: tiled, mosaic, mandala, glass, translucent, gradient, blur, grid-layout; light primary mood with mandatory full dark mode.
- brand: ZELLIGE; browser-based mosaic art studio (sketch on tile grid, mirror into mandala symmetries, pick glazes, preview on surfaces, export cut maps); concrete English copy only.

## TOKENS
- light: `--primary: #241a12`; `--secondary: #a08c6e`; `--accent: #cbb994`; `--on-primary: #f2e6d0`; `--bg-primary: #f2e6d0`; `--bg-secondary: #e8dcc8`; `--bg-glass: rgba(232,220,200,0.55)`; `--text-primary: #241a12`; `--text-secondary: #8a795f`; `--text-success: #2e6b4f`; `--text-error: #96382a`; `--border-default: rgba(36,26,18,0.14)`; `--border-success: rgba(46,107,79,0.5)`; `--border-error: rgba(150,56,42,0.5)`; near-white max `#fefefe` (never `#ffffff`).
- dark: `.dark` on `<html>` + `@media (prefers-color-scheme: dark)` + `localStorage`; `--bg-primary: #221810`; `--bg-secondary: #2e2216`; `--bg-glass: rgba(46,34,22,0.55)`; `--primary: #e8dcc8`; `--on-primary: #241a12`; `--text-primary: #f2e6d0`; `--text-secondary: #cbb994`; `--text-success: #7fb89a`; `--text-error: #e08a7a`; `--border-default: rgba(242,230,208,0.16)`; deep black + faint warm glow shadows; re-tinted mosaic/gradient layers.
- shape: `--radius-sm: 6px`; `--radius-md: 14px`; `--radius-lg: 24px`; `--shadow-sm`, `--shadow-md` (neumorphic dual: warm-dark `rgba(36,26,18,0.10)` + light `rgba(255,255,255,0.65)`); `--spacing-gap: clamp(1.25rem, 3vw, 2rem)`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `--z-header: 90`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; hover transforms `<=4px`.

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Fraunces', serif` (headings); `--font-base: 'Inter', sans-serif` (body); Google Fonts `<link>` only.
- scale: fluid `clamp()` scale; multi-col sections use CSS Grid 3 cols `>=1024px` -> 1 col `<768px`.
- icons: Google Material Symbols (Rounded) exclusively (`light_mode`/`dark_mode`, `star`, `check`, `close`, social links).

## COMPONENT OVERRIDES
- btn: `.btn--primary`, `.btn--ghost`, `.btn--glass` (translucent + blur for overlay bands), `.btn--danger`; `:active` `scale(0.97)` + inset neumorphic press shadow; `.is-loading` swaps label for CSS-only `conic-gradient` spinner disc without dimension shift; disabled adds grayscale filter.
- card: glazed glass tiles (`--bg-glass` + `backdrop-filter: blur(12px) saturate(1.15)` + `-webkit-backdrop-filter` + `@supports not (backdrop-filter: blur(1px))` fallback to `--bg-secondary`, 1px `--border-default`, `--radius-lg`, `--shadow-sm`); interactive hover `translateY(-2px)` + `--shadow-md` + `saturate()` increase; `:focus-within` border `--accent`; `.card--skeleton` translucent gradient sweep; `.empty-state` Material Symbol in raised neumorphic tile.
- other: custom CSS only (no framework required), BEM only (`.btn`, `.card`, `.section`, `.container`, `.input-group`); FAQ `<button aria-expanded aria-controls>` with `grid-template-rows: 0fr -> 1fr` + 180deg chevron rotation; modal omitted unless overlay demo added (`--z-modal`); restrict `backdrop-filter` to header, cards, and CTA panel; mobile-safe fallback for fixed decorative bgs.

## SECTIONS
- header: sticky glass (`--z-header`); "ZELLIGE" wordmark; anchors (Features, Process, Pricing, FAQ); `light_mode`/`dark_mode` toggle; primary CTA; `<768px` hamburger dropdown at `--z-dropdown`.
- hero: full-viewport; blurred pure-CSS mandala medallion (`radial-gradient` + `repeating-conic-gradient` rings + `filter: blur()`) behind content; Fraunces `h1` + 1-sentence value prop; `.btn--primary` "Start tiling" (`#pricing`) + `.btn--ghost` "See how it works" (`#process`); 4-cell CSS Grid mini stat strip (`aspect-ratio: 1`, neumorphic: "200+ glazes", "8-fold symmetry", "1,200+ makers", "SVG cut maps"); scroll cue.
- features: `#features`, 3 glass `.card`s (3->1 grid) with Material Symbol in raised neumorphic `aspect-ratio: 1` tile: Symmetry Engine, Glaze Library, Surface Studio; staggered decorative star/diamond `::before`/`::after` gradient ornaments between cards.
- how_it_works: `#process`, 3 steps (3->1 grid) connected by gradient pseudo-element line (hidden on mobile); neumorphic `aspect-ratio: 1` number tiles: `01 Sketch a tile`, `02 Tessellate & mirror`, `03 Fire & export`.
- testimonials: `#testimonials`, 3 glass quote cards (3->1 grid): monogram avatar tile (styled initials, no photos), quotes from mosaic artist, interior designer, tile workshop owner, 5 Material `star` icons + sr-only rating.
- pricing: `#pricing`, 3 tiers (3->1 grid): Apprentice (Free: 3 projects, core glazes, PNG export), Artisan ($12/mo, featured: `--shadow-md`, `--accent` border, "Most chosen" badge, slight desktop elevation; unlimited projects, full glaze library, SVG + cut maps, surface previews), Atelier ($29/mo: team seats, brand colorways, API access, priority rendering); Material `check` lists.
- faq: `#faq`, 5-6 accordion items (2-3 sentence answers): skill level, export formats, commercial licensing, real-material tile sizes/cut guides, collaboration, refunds.
- cta: full-width low-opacity `repeating-conic-gradient` mosaic backdrop with blurred edges; centered glass panel (`h2`, 1-line pitch, `.input-group` email capture, ~700ms `.is-loading` -> `.is-success` `aria-live`).
- footer: 4 cols -> stacked: brand blurb + wordmark; Product (Features, Process, Pricing, FAQ); Studio (Gallery, Glazes, Journal, Workshops); Legal (Privacy, Terms, Licenses); Material Symbol social row; dynamic JS copyright year.

## DO / DONT
- do: build pure CSS mosaic fields (`repeating-linear-gradient`, `repeating-conic-gradient`), Grid, Flexbox, `backdrop-filter`, CSS filters, transitions, transforms, gradients, box-shadows, border-radius, `aspect-ratio`; pair embossed shadows with borders, icons, or text.
- dont: use `#ffffff`, raw hex outside `:root`/theme blocks, image assets, inline `<svg>`, emoji icons, or `backdrop-filter` outside header/cards/CTA panel.
