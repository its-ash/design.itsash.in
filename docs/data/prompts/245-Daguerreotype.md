# THEME: Daguerreotype
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Cultural & Heritage; 1839-1860s early photographic aesthetic (Southworth & Hawes studio portraits, 1840s American daguerreotype cases); silvery monochrome with warm sepia-silver undertone, soft vignette falloff, oval/gilt-edge framing, quiet formal stillness (slow dignified fades and <=4px lifts; no bounce, elastic, or parallax)
- brand: invented 1850s photographic studio prospectus (e.g. "The Silver Plate Studio: Photographic Artists & Archivists, Est. 1845"); formal, reverent, quietly confident English copy; zero lorem ipsum

## TOKENS
- light: default; `--primary: #4a4238` (deep umber); `--secondary: #6b5a3f` (sepia); `--bg-primary: #d9d2c4` (aged paper-silver); `--bg-secondary: #eae5da` (near-white plate/card surface; `#ffffff` forbidden); `--text-primary: #2b2621`; `--text-secondary: #5c5347`; `--text-success: #45573a` (olive verdigris); `--text-error: #7a2f26` (madder oxide red); `--border-default: #6b5a3f`; `--border-success: #45573a`; `--border-error: #7a2f26`; supplementary: `--accent: #8a6d3a` (gilt), `--silver: #b8b2a0`, `--sepia: #6b5a3f`, `--surface-2: #c9c0ac`, `--vignette-gradient: radial-gradient(ellipse at center, transparent 40%, rgba(20,16,10,0.55) 100%)`, `--gilt-edge: 0 0 0 3px #8a6d3a, 0 0 0 5px #d9d2c4`, `--shadow-vignette: inset 0 0 60px rgba(20,16,10,0.45)`, `--shadow-plate: 0 6px 20px rgba(20,16,10,0.30)`, `--blur-soft-focus: 6px`
- dark: required & validated alongside light (source declared no modes); `.dark` + `@media (prefers-color-scheme: dark) { html:not(.light) { ... } }`; `--primary: #cfc7b6` (inverted silvered plate; `.btn--primary` flips text to `#221d17`); `--secondary: #8a7454`; `--bg-primary: #1b1813`; `--bg-secondary: #262019`; `--text-primary: #e8e2d4`; `--text-secondary: #a89e8c`; `--text-success: #a3b78d`; `--text-error: #d99184`; `--border-default: #4a4238`; `--border-success: #6d8257`; `--border-error: #a55a4e`; `--accent: #c9a86a` (brightened gilt); `--silver: #8f897a`; `--sepia: #8a7454`; `--surface-2: #322b21`; `--vignette-gradient: radial-gradient(ellipse at center, transparent 40%, rgba(0,0,0,0.70) 100%)`; `--gilt-edge: 0 0 0 3px #c9a86a, 0 0 0 5px #1b1813`; `--shadow-plate: 0 6px 20px rgba(0,0,0,0.55)`; `--shadow-sm: 0 2px 8px rgba(0,0,0,0.40)`; `--shadow-md: 0 6px 20px rgba(0,0,0,0.55)`; key `daguerreotype-theme`
- shape: `--radius-sm: 4px`; `--radius-md: 10px`; `--radius-lg: 40px`; `--radius-pill: 999px`; `--shadow-sm: 0 2px 8px rgba(20,16,10,0.18)`; `--shadow-md: 0 6px 20px rgba(20,16,10,0.30)`; `--spacing-gap: 24px`; `--space-1: 4px`..`--space-24: 96px`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; max-width `~1100px`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0.0, 0.2, 1)`; hero 600ms fade-and-rise

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Cormorant', 'EB Garamond', serif` (Cormorant 400/600/700 + italic); `--font-display: 'Playfair Display', 'Cormorant', serif` (Playfair Display 400/700/900 + italic); `--font-mono: ui-monospace, monospace`
- scale: `--text-xs`..`--text-5xl` + fluid `clamp()`; small-caps letter-spaced archival labels ("PLATE I", "EST. 1845")
- icons: Google Material Symbols Outlined (`dark_mode`, `light_mode`, `menu`, `close`, `photo_camera`, `history_edu`, `museum`, `schedule`, `auto_awesome`, `inventory_2`, `check`, `expand_more`); zero raw inline SVGs, local icon files, or emoji

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--ghost` (plus `.btn--danger` if any cancel action added); hover `translateY(-1px)` + `--shadow-plate`; focus `outline: 2px solid var(--accent); outline-offset: 3px`; active `scale(0.97)`; disabled `opacity: 0.5; filter: grayscale(0.6)`; loading CSS border-based `currentColor` spinner
- card: `.card` BEM; `--bg-secondary`, `box-shadow: var(--gilt-edge), var(--shadow-plate)`, `--radius-md`, signature `::after` `--vignette-gradient` overlay (`pointer-events: none`); hover `translateY(-2px)` + `--shadow-md`; `.card--skeleton` gradient shimmer; `.card--empty` centered Material Symbol + guidance text
- other: hand-authored custom CSS extended with BEM (`.nav`, `.btn`, `.card`, `.input`, `.badge`, `.faq__item`, `.faq__trigger`, `.faq__panel`); inputs focus `border-color: var(--accent)` + `0 0 0 2px rgba(138,109,58,0.35)` ring; pure-CSS oval plate portraits (`border-radius: 50%`, layered radial/linear gradients in `--silver`, `--sepia`, `--surface-2`, ringed by `--gilt-edge`, sparing `--blur-soft-focus` halos); thin sepia rule ornaments

## SECTIONS
- header: sticky `.nav` on `--bg-secondary`, `1px solid var(--sepia)` bottom border, `--z-dropdown`; `--font-display` wordmark, anchors (Features, Process, Testimonials, Pricing, FAQ), theme toggle, `.btn--primary` "Book a Sitting"; mobile `menu`/`close` toggle
- hero: `min-height: 85vh`, flex-centered, `--vignette-gradient` overlay; `.badge` ("The Daguerrean Manner · Est. 1845"), `--font-display` `h1` ("The Likeness, Held Still."), `--text-secondary` subheadline, `.btn--primary` "Book a Sitting" (-> Final CTA) + `.btn` "View the Process" (-> How It Works), large CSS-only oval gilt-framed plate portrait; 600ms fade-and-rise
- features: 3 `.card` components: Artisanal Plate Portraits (`photo_camera`), Archival Restoration (`history_edu`), Museum-Grade Preservation Cases (`museum`); gilt-ringed circular icon, `--font-display` title, refined English paragraph
- how_it_works: 3 steps labeled "Plate I / Plate II / Plate III" in small-caps gilt: The Sitting (`schedule`), The Plate (`auto_awesome`), The Case & Delivery (`inventory_2`); horizontal desktop with thin sepia connecting rule, vertical mobile
- testimonials: 3 `.card` portrait-case variants: CSS-only oval plate portrait at top, italic Cormorant quote, small-caps attribution (e.g. Mrs. Eleanor H. Whitcombe, Boston, 1852; The Hon. James A. Fairweather, Philadelphia, 1854; Miss Cordelia Ashworth, 1856)
- pricing: 3 cards: The Cabinet Card ($180), The Full Plate (featured, $420, `.badge` "Most Favored", strengthened gilt edge + slight elevation, `.btn--primary`), The Imperial Plate ($950); Material `check` feature lists; all CTAs anchor to Final CTA
- faq: 5 single-open-at-a-time accordion items (daguerrean portrait explanation, sitting duration, plate care/handling, studio travel, restoration turnaround; 2-3 sentence answers)
- cta: centered flex with `--vignette-gradient`, `h2` ("Sit for the Plate."), email `.input` + `.btn--primary` "Request a Sitting" -> `.btn--loading` -> `.btn--success` + `aria-live` ("Your request has been received. The studio shall reply within two days.")
- footer: `--bg-secondary`, top sepia border; brand block + 3 link groups (The Studio: About, Our Process, Visit; Collections: Portraits, Restorations, Cases; Information: Care & Handling, FAQ, Terms, Privacy) underlining on hover/focus; bottom copyright with dynamic year

## DO / DONT
- do: enforce quiet stillness (<=4px lifts, slow fades), pure-CSS oval gilt-framed plates, `::after` vignettes on hero/CTA/cards, and `.btn--primary` dark-mode text flip to `#221d17`
- dont: add grain, noise overlays, scratches, dust, scanlines, flicker, VHS/CRT artifacts, `#ffffff`, external image files, bounce/elastic/parallax motion, or inline SVGs
