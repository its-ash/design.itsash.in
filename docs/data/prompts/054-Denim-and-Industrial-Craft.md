# THEME: Denim & Industrial Craft
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Tactile, durable, textured; Heritage Craft era, Industrial & Mechanical utility; denim-style landing, jeans twill texture, gold stitching, copper rivets, leather patches, embroidered typography
- brand: Invented heritage denim workshop (e.g. "Rivet & Thread Denim Co."); rugged, confident, craft-focused English voice

## TOKENS
- light: omitted intentionally (dark-native theme); dual dark washes replace light/dark; if any near-white surface is ever needed, use `#fefefe` (never `#ffffff`)
- dark: Dark Wash default (`:root`) -> `--bg-primary: #223C63`; `--bg-secondary: #1A2B45`; `--bg-hover: #2C4E7E`; `--text-primary: #FFFFFF`; `--text-secondary: #f0c36d` (Thread Gold); `--primary: #DCB35C` (accent gold); `--secondary: #B87333` (Rivet Copper); `--leather: #8B4513` (Leather Brown); `--text-success: #9FD08A` (patina green); `--text-error: #F0927A` (rust); `--border-default: rgba(220,179,92,0.4)`; `--border-error: #D9704A`; `--border-success: #7BA86B`; `--stitch: #DCB35C`; Midnight Indigo (`html.wash-midnight`, `localStorage` key `denim-wash` = `dark`/`midnight`, fallback `prefers-color-scheme: dark -> midnight`) -> `--bg-primary: #1A2B45`, `--bg-secondary: #12213A`, `--bg-hover: #24395C` (all other tokens unchanged)
- shape: `--radius-sm: 4px`; `--radius-md: 8px`; `--radius-lg: 14px` (modest rugged radii); `--shadow-sm: 0 2px 4px rgba(0,0,0,0.25)`; `--shadow-md: 0 4px 6px rgba(0,0,0,0.3)`; `--shadow-lg: 0 12px 28px rgba(0,0,0,0.45)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`; `--z-modal: 1100`; `--z-toast: 1200`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `IntersectionObserver` `.is-visible` (fade + 8px rise); modal fade + scale `0.96->1`; disabled under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` + `preconnect`; `--font-base: 'Roboto Slab', serif` (headings, buttons, nav, labels) + `'Roboto'` for dense body copy
- scale: fluid `clamp()` sizing; uppercase `letter-spacing: 0.08em` on eyebrows, buttons, and nav items; embroidered H1 & section titles via layered `text-shadow` in `--text-secondary`/`--primary` (stepped 1px offsets + soft dark drop) on real selectable text
- icons: Material Symbols Rounded only: `content_cut`, `construction`, `verified`, `recycling`, `local_shipping`, `star`, `check`, `close`, `menu`, `contrast`, `mail`, `arrow_forward`, `expand_more`

## COMPONENT OVERRIDES
- btn: `.btn` uppercase `--font-base`, `transition: var(--transition-fast)`; variants `.btn--leather` (vertical `#8B4513`->darker gradient + fine stitch outline), `.btn--stitch` (transparent + `2px dashed var(--stitch)`), `.btn--copper` (solid `#B87333`), `.btn--danger` (rust, distinct in both washes); focus `outline: 2px solid var(--primary); outline-offset: 3px`; `.is-loading` uses rotating dashed gold ring
- card: patch cards on `--bg-secondary` with denim texture overlay, `2px dashed var(--stitch)` border, CSS-only corner copper rivets (`radial-gradient` layers `#B87333`->highlight->shadow or `::before`/`::after` dots), `--shadow-md`, `--radius-lg`; hover `translateY(-2px)` + `--shadow-lg`; focus-within brightens stitch to `--text-secondary`; skeleton uses fading indigo shimmer
- other: CSS-only textures: denim twill (`repeating-linear-gradient` ~45-63deg diagonals `#223C63`/`#1A2B45` low alpha + radial vignette on `body` & hero), canvas weave (0deg/90deg crosshatch gradients), `.stitch { border: 2px dashed var(--stitch); }` + `border-top` rule variant; optional `<=1deg` rotation on decorative patch badges only; toast region at `--z-toast`

## SECTIONS
- header: sticky denim-textured `--bg-primary`, stitched bottom border, leather-patch logo, nav links with stitch hover underline, wash toggle (`contrast`, "Dark Wash"/"Midnight Indigo", `aria-pressed`), `.btn--leather` CTA; collapses below `md` to `menu` dropdown (`--z-dropdown`)
- hero: denim twill backdrop; eyebrow; embroidered H1; subcopy; `.btn--leather` + `.btn--stitch` CTAs; stats strip (3 figures separated by rivet dots); patch-style heritage badge; scroll cue
- features: embroidered title + 3 patch cards with Material icon inside copper rivet circle (handcraft tailoring, riveted durability, sustainable raw denim)
- how_it_works: canvas weave band; 3 patch-style diagram cards with numbered copper rivet badges (`01`/`02`/`03`) joined by dashed gold "thread" line (horizontal desktop, vertical mobile)
- testimonials: 3 leather-patch quote cards; initials avatar in copper circle; 5 `star` icons with `sr-only` "Rated 5 out of 5"
- pricing: 3 tiers with `check` lists; stitched billing toggle (Single Pair / Bundle of Three) crossfading prices; middle tier `.card--featured` with leather "Best Seller" ribbon patch & elevated shadow; CTA opens confirmation modal (`--z-modal`) -> loading -> success -> toast
- faq: 5-6 item ARIA accordion, rotating `expand_more`, first item open by default
- cta: full-width denim panel, embroidered headline, email `.input-group` + `.btn--leather` (loading -> success -> toast), privacy microcopy
- footer: `--bg-secondary`, stitched top border, leather patch logo + tagline, 3 columns (Product, Company, Support), Material Symbol social links (`aria-label`), dynamic copyright year, back-to-top link

## DO / DONT
- do: implement Dark Wash + Midnight Indigo wash toggle (`denim-wash` key); render twill, canvas weave, stitches, copper rivets, leather gradients, and embroidered text purely in CSS; use BEM (`.btn--leather`, `.card__title`, `.input-group__error`, `.accordion__trigger`)
- dont: do not create a light-mode palette; no image assets, extra DOM nodes for rivets, inline SVGs, or emoji icons; no `#ffffff` surfaces
