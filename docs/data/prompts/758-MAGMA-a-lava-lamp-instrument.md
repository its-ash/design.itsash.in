# THEME: MAGMA - a lava lamp instrument
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Digital neumorphism fused with lava-lamp warmth; soft extruded/inset surfaces, dual box-shadows, large radii (24px+), radial gradients, blur, glow, slow morphing micro-animations
- brand: MAGMA (fictional analog/digital hybrid playable lava lamp instrument converting heat and wax motion into ambient sound); original English product copy only

## TOKENS
- light: default mode; `--bg-primary:#e8d8e8` (neumorphic base, never pure white; `#fefefe` only if near-white needed); `--bg-secondary:#d8c9d8` (raised/inset surfaces); `--text-primary:#0e0a10`; `--text-secondary:#3a2c34`; `--primary:#ff6a2e` (lava accent; add darker hover tone if contrast fails); `--secondary:#3a2c34`; `--lava-a:#ff6a2e`; `--lava-b:#d8c9d8`; `--glow:0 0 40px rgba(255,106,46,0.35)`; `--text-success`, `--text-error`, `--border-default`, `--border-success`, `--border-error`
- dark: `.dark` on `<html>` + `@media (prefers-color-scheme:dark)` fallback; `--bg-primary:#0e0a10`; `--bg-secondary:#241a20`; `--text-primary:#e8d8e8`; `--text-secondary:#d8c9d8`; `--primary:#ff6a2e` (retained with increased glow); `--lava-a:#ff6a2e`; `--lava-b:#3a2c34`; enforce dark/light contrast pairings in both modes
- shape: `--radius-sm`, `--radius-md`, `--radius-lg` (24px+); `--shadow-out` (extruded: top-left light + bottom-right dark derived from mode bg/text tones), `--shadow-in` (inset pressed), `--shadow-sm`, `--shadow-md`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; slow 6-12s lava blob morph keyframes (`border-radius` + `filter:blur()`); freeze to static gradient under `prefers-reduced-motion:reduce`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` binding `--font-display` (`Sora` or `Space Grotesk`) + `--font-base` (`Inter`)
- scale: fluid `clamp()` display/body sizing
- icons: Google Material Symbols Rounded only (`dark_mode`/`light_mode`, `star`, check marks, chevron, feature/status glyphs)

## COMPONENT OVERRIDES
- btn: `.btn-primary` lava gradient + `--glow`; secondary `.btn` extruded `--shadow-out` on `--bg-secondary`; active `--shadow-in` + `scale(0.97)`; `.btn-danger` distinct in both modes
- card: `.card` extruded `--bg-secondary`, `--shadow-out`, `--radius-lg`, subtle `--border-default` stroke so edges stay perceivable; hover `translateY(-2px)` + intensified glow/shadow; `focus-within` border highlight
- other: `.input-group` flex column with `aria-live="polite"` error feedback; toast pattern (`--z-toast`, `aria-live`) for footer link feedback; no unrequested popups

## SECTIONS
- header: sticky neumorphic bar; MAGMA wordmark, section anchor links, `dark_mode`/`light_mode` toggle (`aria-pressed`, `aria-label`), keyboard-accessible mobile collapse (`aria-expanded`)
- hero: 2-part flex; left: headline, subheadline, dual CTAs (`.btn-primary` "Pre-order" + neumorphic `.btn` "Watch it flow"); right: pure-CSS animated lava lamp of layered divs (`border-radius` morph keyframes, `filter:blur()`, radial gradients blending `--lava-a`/`--lava-b`, `--glow`, 6-12s cycle)
- features: 3 neumorphic cards (e.g. "Heat-Reactive Sound Engine", "Hand-Blown Glass Chamber", "Analog-Digital Hybrid Controls") with 1 Material Symbol each, hover lift, `focus-within` highlight
- how_it_works: 3-step numbered stepper (01 "Warm the wax", 02 "Play the flow", 03 "Shape the drone") with subtle connecting lava-gradient line and hover micro-animations
- testimonials: 3 inset neumorphic cards (`--shadow-in`), styled-initial avatars (no external images), 5-star Material Symbol `star` ratings, original quotes
- pricing: 3 equal-height flex tiers (e.g. "Ember", highlighted middle "MAGMA Classic" with lava-gradient border/glow + "Most Popular" badge, "Inferno Studio"), price, Material Symbol check list, `.btn-primary`/`.btn` CTA
- faq: >=5-item accordion (`<button aria-expanded>` + region or `<details>`/`<summary>`), CSS expand/collapse animation, rotating chevron Material Symbol
- cta: full-width neumorphic panel with lava-glow gradient, headline, `.input-group` email capture with loading -> success/error `aria-live="polite"` feedback (no page reload)
- footer: multi-column flex layout; MAGMA logo, Product/Company/Support/Social link groups, copyright, real/labeled anchors (no unlabeled `#`), toast feedback pattern

## DO / DONT
- do: default to light mode (`#e8d8e8`) with full dark-mode parity; pair subtle `--border-default` strokes on neumorphic surfaces; verify `#ff6a2e` contrast on `#e8d8e8` and `#0e0a10`; default flex containers to `align-items:center` unless commented; strict BEM (e.g. `.hero__lamp`, `.card__title`, `.pricing__tier--featured`)
- dont: never use pure white `#ffffff` as neumorphic base; never use inline SVGs, local icon files, inline `style="..."`, inline `<script>`, Lorem ipsum, or unrequested popups
