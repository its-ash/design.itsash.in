# THEME: Swiss Modern
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1920s Bauhaus + 2024 Modern (Minimalism & Swiss); clean, precise, pure geometry, hard edges, visible 60px grid, asymmetric structure, single red focal accent
- brand: coherent fictional precision grid-based design tool; short, declarative, Swiss-precise English copy; no lorem ipsum

## TOKENS
- light: `--bg-primary: #ffffff` (explicit exception overriding `#fefefe` rule), `--bg-secondary: #f5f5f5`, `--primary: #000000`, `--on-primary: #ffffff`, `--secondary: #ff3300` (single red accent), `--grey-medium: #cccccc`, `--text-primary: #000000`, `--text-secondary: #333333`, `--text-success: #0a7d33`, `--text-error: #d40000`, `--border-default: #000000`, `--border-success: #0a7d33`, `--border-error: #d40000`, `--grid-line` (light grid stroke)
- dark: mandatory override (reversing source "No") under `@media (prefers-color-scheme: dark)` + `.dark`; `--bg-primary: #0a0a0a`, `--bg-secondary: #141414`, `--text-primary: #fefefe`, `--text-secondary: #cccccc`, `--primary: #fefefe`, `--on-primary: #000000`, `--border-default: #fefefe`, `--grid-line: rgba(255,255,255,0.06)`, `--secondary: #ff3300` (>=4.5:1 vs `#0a0a0a` for large text/accents), brighter `--text-error`/`--text-success` for AA
- shape: `--radius-sm: 0px`, `--radius-md: 0px`, `--radius-lg: 0px` (sharp corners), `--shadow-sm: 4px 4px 0 var(--primary)`, `--shadow-md: 8px 8px 0 var(--primary)` (hard Bauhaus offset), `--spacing-gap: 1.5rem`, `--grid-size: 60px`, `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`
- motion: `--transition-fast: 150ms`, `--transition-normal: 200ms`, `--ease-standard: cubic-bezier(0.25, 0.25, 0, 1)`; `prefers-reduced-motion` disables transforms/shimmer/smooth-scroll, keeps opacity-only fades

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Archivo` (700, 800 -> `--font-display`; uppercase kickers with wide tracking), `Nunito` (400, 700 -> `--font-base`)
- scale: Hero `h1` `clamp(2.5rem, 6vw, 5rem)` Archivo 800; stepped Archivo `h1` -> `h2` -> `h3` hierarchy; generous whitespace
- icons: Google Material Symbols (`menu`, `close`, `check`, `expand_more`, `arrow_forward`, `dark_mode`/`light_mode`, `format_quote`); CSS-only decorative geometry (`.geo-shape { position: absolute; }`, `.geo-circle { border: 2px solid var(--primary); border-radius: 50%; }`, `.geo-rect { border: 2px solid var(--secondary); }`) marked `aria-hidden="true"` + `pointer-events: none`; no inline SVG

## COMPONENT OVERRIDES
- btn: `.btn` sharp corners, Archivo 700 uppercase with letter-spacing; `.btn-primary` (`--primary` fill / `--on-primary` text), `.btn-accent` (`#ff3300` fill / white text), `.btn-outline` (2px `--border-default` border, transparent fill), `.btn-danger`; hover background inversion or `--shadow-sm`; focus `2px solid var(--secondary)` + `2px` offset; active `scale(0.97)`
- card: `.card` `2px solid var(--border-default)`, `--bg-secondary` or white surface, `0px` radius, no soft blur shadows; hover `translateY(-2px)` + `--shadow-sm` (desktop only); focus-within border shifts to `--secondary`
- other: flat kebab-case naming matching spec (`.accent-red`, `.grid-visible`, `.geo-shape`, `.geo-circle`, `.geo-rect`, `.btn`, `.btn-primary`, `.card`, `.card-featured`, `.input-group`, `.faq-item`, `.theme-toggle`; no BEM, no camelCase); `.grid-visible` 60px x 60px linear-gradient grid; `.input-group` 2px `--border-default`, white surface, Nunito text, 2px red focus ring; modal rules govern mobile nav overlay; Tailwind Play CDN layout utilities mapped to CSS vars

## SECTIONS
- header: sticky white surface, 2px black bottom border, CSS geometric logo (red square + black circle + Archivo wordmark), links (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, mobile menu overlay trigger
- hero: `.grid-visible` bg, asymmetric 7/5 flex split (copy left, `.geo-circle`/`.geo-rect`/rules composition right), `clamp(2.5rem, 6vw, 5rem)` Archivo 800 `h1` with 1 word in `.accent-red`, Nunito lede, `.btn-primary` + `.btn-outline`, 3-metric grid-aligned stats strip
- features: red uppercase kicker + Archivo `h2`; 3 `.card`s in asymmetric grid (middle card `translateY` offset on desktop); CSS geometric icon or Material Symbol + Archivo `h3` + Nunito body; 1 card carries red accent detail
- how_it_works: 3 steps in flex row (col mobile), giant Archivo numerals `01 / 02 / 03` (1 in `.accent-red`), connected by 2px line (horizontal desktop, vertical mobile), step title + 1-sentence body
- testimonials: 3 staggered/asymmetric `.card`s; `.geo-circle` initials avatar, red `format_quote` icon, Archivo 700 name + Nunito `--text-secondary` role
- pricing: 3 `.card` tiers (3-col -> 1-col); middle `.card-featured` has 2px red border, `--shadow-md`, red "Most popular" tag, `.btn-accent`; others `.btn-outline`/`.btn-primary`; Archivo name/price + Nunito feature list with `check` icons
- faq: 5-6 `<button aria-expanded aria-controls>` accordion items (not modal), CSS `grid-template-rows: 0fr -> 1fr` at `--transition-normal`, 180deg rotating `expand_more`
- cta: inverted block (`#000000` light / `--bg-secondary` + white border dark), oversized white Archivo headline with 1 `.accent-red` word, `.geo-shape` accents, `.input-group` email form + `.btn-accent` + `aria-live` inline feedback
- footer: inverted (`#000000` light / `#141414` dark), Product / Company / Legal columns, Material social icons, copyright, repeated small geometric logo mark

## DO / DONT
- do: bind `.accent-red`, `.grid-visible`, `.geo-shape`, `.geo-circle`, `.geo-rect` to CSS variables so dark mode auto-inverts; keep 0px radii and hard offset shadows
- dont: use BEM or camelCase (flat kebab-case only), use SVG for geometric shapes, or add soft blur shadows
