# THEME: Denim and Industrial Craft
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Tactile, durable, textured, heritage craft era; raw selvedge denim & hand-riveted workshop aesthetic; keywords: denim, fabric, jeans, texture, stitch, craft, industrial, copper, rugged
- brand: Heritage denim workshop brand (raw selvedge jeans, hand-riveted goods; e.g. "Heritage Craft - Est. 1948"); Deep Indigo dark theme is signature & default, paired with a complete Raw Canvas light theme

## TOKENS
- dark: Deep Indigo (signature & default when no preference detectable; `@media (prefers-color-scheme: dark)` + `.dark` precedence over `.light`); `--bg-primary: #223C63` (Indigo Denim); `--bg-secondary: #1A2B45` (Dark Wash); `--text-primary: #FFFFFF`; `--text-secondary: #C9D4E6`; `--primary: #DCB35C` (Thread Gold, hover `#f0c36d`); `--text-on-primary: #1A2B45`; `--stitch: #DCB35C`; `--rivet-copper: #B87333`; `--leather: #8B4513`; `--text-success: #7FC8A9` (patina green); `--text-error: #F08A8A` (brick red)
- light: Raw Canvas; `--bg-primary: #F1EDE3` (heavy cotton canvas, never `#ffffff`; `#fefefe` if near-white needed); `--bg-secondary: #E8E2D3`; `--text-primary: #1A2B45`; `--text-secondary: #44536B`; `--primary: #8B4513` (Leather Brown); `--text-on-primary: #FFF6E8`; `--stitch: #8B6914`; `--rivet-copper: #B87333`; `--text-success: #2E7D5B`; `--text-error: #B3261E`
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px` (rugged minimal rounding); `--shadow-sm: 0 2px 4px rgba(0,0,0,0.25)`; `--shadow-md: 0 4px 6px rgba(0,0,0,0.3)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`; `--z-modal: 1100`; `--z-toast: 1200`; signature border `2px dashed #DCB35C` (`var(--stitch)`)
- motion: `--transition-fast: 150ms`; `--transition-normal: 280ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `prefers-reduced-motion` disables shimmer, transforms, and texture motion

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Roboto Slab', serif` (400/500/700); optional complementary `'Barlow', sans-serif` (500/600) for nav labels, buttons, micro-copy
- scale: fluid `clamp()` typography; uppercase letter-spaced workwear-tag button labels; multi-layer `text-shadow` embroidered thread-depth effect on hero H1
- icons: Google Material Symbols exclusively; glyphs: `dark_mode`, `light_mode`, `check_circle`, `error`, `format_quote`, `star`, `check`, `menu`, `close`

## COMPONENT OVERRIDES
- btn: `.btn--primary` (Thread Gold in dark / Leather Brown in light, `--text-on-primary` text), `.btn--secondary` (transparent ghost with `2px dashed var(--stitch)` border), `.btn--danger` (brick red); uppercase workwear tags; `--radius-sm`; hover `--shadow-md` + copper glint on rivet pseudo-elements
- card: `.card` with `--bg-secondary`, subtle `--border-default` + inner dashed stitch pseudo-border, `--radius-md`, `--shadow-sm`, `::before`/`::after` radial-gradient `#B87333` copper rivet corner dots with inset shadow; focus-within brightens stitch border; equal-height grids may use `align-items: stretch`
- other: CSS-only textures (no images/data URIs/SVG): denim twill (`+-45-60deg` 1-2px `repeating-linear-gradient` indigo strands), light canvas weave (crosshatch `repeating-linear-gradient`), leather patches (`#8B4513` surface + cream stitched border); "Get Started" / plan selection modal (indigo backdrop, `--z-modal`); toasts at `--z-toast`; BEM with ASCII class names and ordered CSS sections (tokens -> textures -> base/reset -> components -> page sections -> utilities -> media queries)

## SECTIONS
- header: sticky, gains solid/blur denim background on scroll; leather-patch logo (wordmark + Material Symbol), nav links, theme toggle, `.btn--primary` CTA; mobile `menu` drawer (`--z-dropdown`)
- hero: full-viewport denim twill background; embroidered H1 (`text-shadow` thread depth) with gold dashed stitched-underline keyword span; subcopy; `.btn--primary` + `.btn--secondary` ghost-stitch CTA; leather heritage patch badge ("Heritage Craft - Est. 1948"); flex row of trust stats
- features: 3 patch-style `.card`s with copper Material Symbol icons, rivet corners, stitched borders (Selvedge Denim, Copper Riveting, Hand Stitching)
- how_it_works: 3 steps with numbered copper rivet badges `01`/`02`/`03` joined by dashed stitch line (collapses to vertical stitched timeline on mobile)
- testimonials: 3 cards with leather-patch initial avatars, `format_quote` icon, name/role, `star` ratings
- pricing: 3 tiers (Essential, Atelier, Bespoke); middle tier featured with leather "Most Popular" patch, gold stitched border, slight scale; `check` icon feature lists; wired CTAs (featured tier opens modal)
- faq: 5-6 accordion items (sizing, care, repairs, returns, shipping) with stitched divider lines & rotating chevron
- cta: full-width stitched-border banner with headline, newsletter `.input-group` (full validation/loading/success/error + `aria-live` toast at `--z-toast`), plus modal-opening CTA
- footer: stitched top border; brand block, secondary link columns (Product, Company, Support, Legal), Material Symbol social icons, copyright

## DO / DONT
- do: default to Deep Indigo dark theme while delivering complete Raw Canvas light theme; synthesize twill, canvas weave, leather patches, and copper rivets purely in CSS pseudo-elements/gradients; preserve `2px dashed #DCB35C` stitch aesthetic
- dont: use image files, data URIs, inline SVGs, or `#ffffff` in light mode; add extra visual-only HTML elements for rivets/stitches; mix naming conventions or use non-ASCII class names
