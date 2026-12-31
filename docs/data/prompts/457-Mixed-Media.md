# THEME: Mixed Media
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 20th-century collage art translated to web; overlapping torn paper scraps, washi tape, push pins, painted swatches, photo fragments, asymmetric balanced compositions, layering, slight rotation
- brand: Invent one consistent digital mixed-media collage studio name (online tool combining photos, paint textures, paper scraps, typography); all English copy, zero lorem ipsum

## TOKENS
- light: default in `:root`: `--primary: #B5854B` (Kraft Brown: decorative layers, tape, borders, large display >= 24px ONLY), `--secondary: #2C3E6B` (Ink Blue: primary btn bg, links, secondary text), `--bg-primary: #F5F0E8` (Off-White paper; never `#ffffff`), `--bg-secondary: #FAFAF5` (Torn Paper White; `--torn-white: #FAFAF5`; `#fefefe` only if genuinely required), `--text-primary: #2C2C2C` (Charcoal), `--text-secondary: #2C3E6B`, `--text-success: #2E7D32` (darkened Marker Green, text only), `--text-error: #B03A3A` (darkened Accent Red, text only), `--border-default: #B5854B`, `--border-error: #D94F4F`, `--border-success: #4CAF50`; decorative `--accent-red: #D94F4F`, `--tape-yellow: #E8D5A0`, `--ink-blue: #2C3E6B`, `--torn-white: #FAFAF5`, `--marker-green: #4CAF50`
- dark: via `@media (prefers-color-scheme: dark)` (guarded so `.light` overrides) and `.dark` on `<html>`: `--primary: #D4A86A`, `--secondary: #8FA3D9`, `--bg-primary: #211E1A` (charcoal black paper), `--bg-secondary: #2C2823`, `--text-primary: #F5F0E8`, `--text-secondary: #D9B98A`, `--text-success: #81C98C`, `--text-error: #F08A8A`, `--border-default: #8A6F45`, `--border-error: #E4686D`, `--border-success: #66BB6A`, `--accent-red: #E4686D`, `--marker-green: #66BB6A`; `--tape-yellow: #E8D5A0` unchanged; `localStorage` persistence with `prefers-color-scheme` fallback
- shape: `--radius-sm: 2px`, `--radius-md: 4px`, `--radius-lg: 8px`; `--shadow-sm: 2px 2px 5px rgba(0, 0, 0, 0.1)`, `--shadow-md: 4px 6px 14px rgba(0, 0, 0, 0.16)`; `--spacing-gap: 1.5rem`; `--tilt-a: -2deg`, `--tilt-b: 1.5deg`, `--tilt-c: -0.75deg`; decorative collage z-index 1-10, `--z-dropdown: 1000`, `--z-modal: 2000`, `--z-toast: 3000`
- motion: `--transition-fast: 150ms`, `--transition-normal: 300ms`, `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `prefers-reduced-motion: reduce` disables transitions, shimmer, and sets all tilts/transforms to `none`; mobile (< 768px) reduces tilts <= 1deg or none

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-serif: 'Libre Baskerville', serif` (headlines, editorial moments, pricing figures), `--font-hand: 'Caveat', cursive` (annotations, eyebrow labels, taped notes, signatures, step numbers), `--font-base: 'Inter', sans-serif` (body copy, UI labels, buttons, forms)
- scale: fluid sizing; text containers never rotated more than +-1deg (larger tilts for decorative scraps only)
- icons: Google Material Symbols Outlined (`dark_mode`, `light_mode`, `menu`, `star`, `check`, `expand_more`, `close`); tape and push pins implemented as pure CSS (never inline SVG)

## COMPONENT OVERRIDES
- btn: Primary uses `--secondary` bg / `--bg-primary` text (light) and `#D4A86A` bg / `#211E1A` text (dark); `.btn--danger` Accent Red based; focus ring renders above all collage layers; optional subtle tilt or taped-label treatment preserving 44x44px target
- card: Torn-paper scrap (`--bg-secondary`, 8-14 point irregular `clip-path: polygon()` with >= 3 variants, `--shadow-sm`, `border: none`, `.tape` or `.pin`, slight tilt); hover `translateY(-2px)` + deeper shadow + tilt straightens toward `0deg`; `.card--featured` middle pricing tier elevated scale/offset, higher stacking (below `--z-dropdown`), taped Caveat "Most Popular" label
- other: `.tape` pseudo-elements (`rgba(232, 213, 160, 0.85)`, torn `clip-path` ends, slight rotation, `repeating-linear-gradient` fiber texture, `--shadow-sm`); `.pin` circle (`radial-gradient` highlight + drop shadow); CSS-only paper grain, canvas weave, and photo-tint textures via layered `repeating-linear-gradient`/`repeating-radial-gradient`; inputs styled as lined notebook paper or taped fields (`novalidate` + JS validation); `.faq__question` `<button aria-expanded>` paper-note with tape (`grid-template-rows: 0fr -> 1fr` or `max-height`)

## SECTIONS
- header: Sticky slim bar on semi-transparent paper texture, serif wordmark + Caveat accent, anchor links, theme toggle (`dark_mode`/`light_mode`), mobile `menu` dropdown (`--z-dropdown`), visually-hidden skip-link
- hero: Full-viewport asymmetric collage: oversized serif headline on torn paper scrap (slight tilt), overlapping taped CSS "photograph" fragment (photo-tint texture), Caveat annotation + arrow pointing to primary CTA ("Start Collaging") + secondary outline CTA ("See How It Works"), scattered tape/pins (`aria-hidden="true"`, `pointer-events: none`)
- features: 3 torn-paper scrap cards with Material icon on taped/pinned chip, serif title, Inter body; desktop staggered vertical offsets and alternating tilts (`--tilt-a/b/c`)
- how_it_works: 3 mini collage cards connected by dashed marker line (`border-top: 2px dashed var(--primary)`, horizontal desktop, vertical mobile); step numbers ("01", "02", "03") in Caveat on taped chips
- testimonials: 3 taped notes / polaroid cards: CSS-textured "photo" area, quote, Caveat customer signature, filled Material `star` icons in Marker Green/Tape Yellow + visually-hidden "Rated 5 out of 5", alternating tilts +-2deg
- pricing: 3 scrap cards; middle tier elevated + taped Caveat "Most Popular" label; `check` icons in Marker Green; serif prices; per-tier CTA
- faq: 5-6 real Q&As in paper-note accordion
- cta: Full-width Ink Blue painted-swatch banner with torn edges, serif headline + Caveat accent, newsletter email form
- footer: Charcoal (light) / deepened paper (dark) surface with torn top edge (`clip-path`), brand wordmark, 4 link groups (Product, Company, Resources, Legal), Material Symbol social icons, copyright

## DO / DONT
- do: Consistent section headings (Caveat eyebrow on taped chip + `Libre Baskerville` `<h2>` on torn scrap, `aria-labelledby`, `scroll-margin-top`); `overflow-x: clip` on `body` and wrap collage compositions in `position: relative` containers; Tailwind or `@layer`/`@apply` with strict BEM
- dont: No `#ffffff`; no Kraft Brown `#B5854B` on small text or small button labels (decorative / borders / display >= 24px only); no inline `<svg>` for tape/pins; no external/local image assets; no > +-1deg rotation on text containers
