# THEME: HERBARIUM: folio XII
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: scientific 2020s-contemporary botanical archive; aged specimen plates, catalog annotations, translucent glass panels over warm sepia gradients; effects: Blur, Glass, Neumorphism, Gradients, 3D/Parallax, Hover Effects.
- brand: original English copy themed to herbarium (specimens, folios, cataloging, botanical research); no lorem ipsum.

## TOKENS
- light: default primary mode; `--bg-primary: #efe6d0` (aged parchment cream); `--bg-secondary: #f6f0e1` (elevated cream); `--text-primary: #262017`; `--text-secondary: #46392a`; `--primary: #262017` (deep sepia ink); `--secondary: #3d3428`; gradient layer tokens from `#2c2318`, `#3a2f22`, `#46392a`, and cream; `--text-success: #4d6b34` (muted botanical green); `--text-error: #9c3f2b` (clay red); `--border-default: rgba(38, 32, 23, 0.14)`, `--border-error` & `--border-success` derived; `--surface-glass: rgba(254, 254, 254, 0.45)`.
- dark: `.dark` + `@media (prefers-color-scheme: dark)`; `--bg-primary: #262017`; `--bg-secondary: #2c2318`; `--text-primary: #efe6d0`; `--text-secondary: #d8cba9`; `--primary: #efe6d0`; `--surface-glass: rgba(61, 52, 40, 0.55)`; `--border-default: rgba(239, 230, 208, 0.18)`; recomputed `--shadow-neu` so embossing stays visible.
- shape: `--radius-sm: 2px` (specimen-label corners), `--radius-md: 10px`, `--radius-lg: 20px` (glass panels); `--shadow-sm`, `--shadow-md`; `--shadow-neu-light` / `--shadow-neu-dark` (light: `6px 6px 14px rgba(38,32,23,0.18), -6px -6px 14px rgba(254,254,254,0.75)`); `--spacing-gap`; `--z-dropdown: 1000`, `--z-modal: 1050`, `--z-toast: 1100`.
- motion: `--transition-fast: 150ms`, `--transition-normal: 300ms`, `--ease-standard: cubic-bezier(0.22, 1, 0.36, 1)`; keyframes `float` (hero plates), `shimmer` (skeletons), `spin` (loading), `fadeUp` (IntersectionObserver reveal); pointer parallax (`--px`/`--py` JS custom properties consumed via CSS `calc()` transforms) + subtle scroll parallax on decorative layers, disabled on touch devices and `prefers-reduced-motion`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts via `<link>`: `--font-display: 'Cormorant Garamond'` (600/700), `--font-base: 'Inter'` (400/500/600), `--font-mono: 'IBM Plex Mono'` (catalog numbers, annotation labels).
- scale: mobile-first fluid sizing; multi-column rows collapse below `768px`.
- icons: Google Material Symbols only (`eco`, `biotech`, `auto_stories`, checks, chevrons, close, sun/moon toggle, social icons); rotating Material Symbol or CSS spinner on loading buttons.

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-primary`, `.btn-ghost`, `.btn-danger` (distinct in both themes); focus ring visible over neumorphic surfaces; loading without dimension change.
- card: `.card` using `--bg-secondary` or `--surface-glass` with `-webkit-` + `backdrop-filter: blur(14px) saturate(1.1)` (`@supports` solid fallback), 1px `--border-default`, `--shadow-sm/md`; hover `translateY(-2px)` + shadow shift.
- other: Tailwind CSS (CDN/build) or clean custom CSS with `@layer`/`@apply`; BEM + generic `.btn`, `.card`, `.input-group`, `.glass-panel`, `.neu-badge`; FAQ `<button>` single-open accordion (`grid-template-rows` or `max-height`) with rotating chevron; optional modal (`--z-modal`, `Esc`/overlay close, focus trap); imagery uses `https://picsum.photos/seed/<seed>/<w>/<h>.jpg` placeholders only.

## SECTIONS
- header: fixed glass bar (`backdrop-filter`, `--z-dropdown`), serif "HERBARIUM - folio XII" logo, anchors (Features, Process, Testimonials, Pricing, FAQ), theme toggle, primary CTA; mobile Material Symbols hamburger glass dropdown.
- hero: `min-height: ~100svh`; layered sepia/cream radial+linear gradients + CSS `filter: blur()` pseudo-element color blobs; 2-3 floating glass "specimen plates" (mono catalog labels e.g. `FOL. XII · PLATE 012`) animated with `float` + `--px`/`--py` pointer parallax; serif `<h1>`, subheadline, primary filled CTA + secondary ghost CTA, scroll cue.
- features: 3 glass cards (`eco`, `biotech`, `auto_stories`), hover lift, `fadeUp` reveal.
- how_it_works: 3 steps with `01 / 02 / 03` neumorphic markers connected by flex line, staggered reveal.
- testimonials: 3 glass specimen-annotation cards (mono citation numbers, serif pull-quotes), author name + role, picsum avatars.
- pricing: 3 tiers (e.g. Seedling, Botanist, Institution); middle tier highlighted ("Most Collected" badge, elevated shadow); check-icon lists; per-tier `.btn`.
- faq: 6 items, single-open accordion.
- cta: full-width glass panel over deep gradient band; headline + email capture form (loading -> success, `aria-live="polite"`).
- footer: multi-column flex collapsing on mobile; brand blurb + mono "FOLIO XII" stamp; secondary columns (Product, Company, Resources, Legal) with in-page or `#` hrefs; Material Symbols social icons; copyright bar.

## DO / DONT
- do: use `#fefefe` if near-white needed; emboss step markers/badges/toggles with dual `--shadow-neu` while keeping AA contrast.
- dont: never use `#ffffff`; no pointer parallax on touch devices or `prefers-reduced-motion`; never rely on shadow alone to communicate state; no inline SVGs, local icons, or mixed naming outside BEM.
