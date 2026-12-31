# THEME: Claymation 3D
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Playful, tactile, 3D clay-rendered aesthetic (2020s 3D Illustration era); matte clay finishes, soft edges, warm colors, soft studio lighting, squishy micro-interactions
- brand: Realistic, polished English marketing copy in playful, warm tone; zero lorem ipsum, zero unrequested placeholders

## TOKENS
- light: Sky Blue `#AEE2F6` (or softened variant as `--bg-primary`); Warm Brown `#4A3B32` (`--text-primary`); Coral Orange `#FF8A5B`; Leaf Green `#7EC466`; Sunny Yellow `#FFD93D`; Soft Red `#E86F6F` (`--text-error`/`--border-error`/danger); `--bg-secondary` uses `#fefefe` (never pure `#ffffff`); define `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success` with verified AA contrast
- dark: "dimmed clay studio"; `@media (prefers-color-scheme: dark)` + `.dark` class; deep warm brown/charcoal backgrounds derived from `#4A3B32` with clay accent colors slightly desaturated via `filter: brightness` adjustments where appropriate; `localStorage` persistence
- shape: `--radius-sm: 16px`; `--radius-md: 24px`; `--radius-lg: 32px` (generous 20px+ soft edges; pill/generous inputs); `--shadow-sm`, `--shadow-md`, `--shadow-clay` (soft multi-layer diffuse ambient + tighter contact shadow) + subtle top-light `inset` `box-shadow` (matte only, no gloss); `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`, `--ease-squish` (`cubic-bezier(0.34, 1.56, 0.64, 1)`); `@keyframes squish` (`scaleX`/`scaleY` deformation with `--ease-squish`); staggered bounce-in entrances; `perspective(...)` + subtle `rotateX`/`rotateY` isometric/3D tilts; `prefers-reduced-motion` disables squish, bounce, and entrance animations

## TYPOGRAPHY & ICONS
- fonts: rounded friendly Google Font (e.g. `Baloo 2`, `Quicksand`, or `Nunito`) bound to `--font-base`
- scale: fluid sizing
- icons: Google Material Symbols/Icons exclusively (feature icons, step numbers, icon-based testimonial avatars, pricing checkmarks, FAQ chevrons, theme toggle)

## COMPONENT OVERRIDES
- btn: `.btn-primary`, `.btn-secondary`, `.btn-danger` (distinct Soft Red `#E86F6F`-derived in both themes); extruded matte clay slabs (`--radius-md`, `--shadow-clay`, no glossy gradients); hover `translateY(-2px)` + deepened clay shadow; active override: `scale(0.97)` + squish (`scaleX(1.03) scaleY(0.94)` feel) with `--ease-squish`
- card: `--bg-secondary`, soft borders, `--radius-lg`, `--shadow-clay`; hover `translateY(-4px)`; subtle "fingerprint imperfection" texture via layered CSS `radial-gradient` or noise-like background patterns (never external images)
- other: Tailwind CSS (`@layer`/`@apply` or utility mapping to CSS variables); consistent naming (BEM or fixed utility set, never mixed); pill/generously rounded inputs; CSS-only decorative clay blobs/shapes (`border-radius` + `--shadow-clay`)

## SECTIONS
- header: sticky; brand, nav, theme toggle (`aria-pressed`, `aria-label`)
- hero: CSS-built decorative clay blobs/shapes (`border-radius` + `--shadow-clay`) with `perspective()` + subtle `rotateX`/`rotateY` isometric tilt; bouncy entrance; headline, copy, CTAs
- features: 3 clay `.card`s with Material Symbol icons, soft studio lighting, squish hover
- how_it_works: 3 `.step` cards with Material Symbol step numbers, subtle perspective/tilt, bouncy entrance
- testimonials: clay `.card`s with icon-based Material Symbol avatars (no external images), quote, author
- pricing: 3 clay `.pricing-tier` cards with Material checkmark lists, CTAs, squish hover
- faq: clay-tile `.faq-item` accordion (`<details>/<summary>` or ARIA button + region, rotating Material chevron, CSS height transition, optional single-open with valid ARIA)
- cta: Final CTA with CSS decorative clay shapes and email capture `.input-group`
- footer: secondary link columns, copyright

## DO / DONT
- do: simulate matte soft studio lighting with diffuse multi-layer shadows and subtle `inset` top highlights; apply subtle CSS `radial-gradient` fingerprint texture on cards
- dont: use glossy gradients, pure `#ffffff` backgrounds (use `#fefefe`), raw inline SVGs, local icon files, or external images
