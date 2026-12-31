# THEME: Wabi-Sabi Anti-UX
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: handmade, imperfect, raw photography, tactile textures, anti-AI aesthetic (2025-2026 era); full-page `.paper-grain` overlay (`feTurbulence` `url(#grain)` or fractal noise pseudo-element at 5-10% opacity, `mix-blend-mode: multiply`, `pointer-events: none`); `.ink-bleed` shadows; layered `.watercolor-splash` radial gradients (`mix-blend-mode: multiply`); one tasteful intentional friction interaction (e.g., clickable hand-drawn scroll-down arrow or staggered scroll reveal <=1s delay, never blocking keyboard/content); light-only.
- brand: warm, human, imperfect English voice (short sentences, occasional handwritten annotations in Caveat); real copy across all 8 sections; no lorem ipsum.

## TOKENS
- light: `--primary: #1A1A1A` (Tinta Nanquim); `--secondary: #8B7355` (Sepia Quente); `--bg-primary: #F5F0E8` (Papel Cru); `--bg-secondary: #EDE6D9`; `--text-primary: #1A1A1A`; `--text-secondary: #4A4A4A` (Tinta Borrada); `--text-success: #7BA68C` (Aquarela Verde); `--text-error: #D4A0A0` (Aquarela Rosa); `--border-default: rgba(26,26,26,0.25)`; `--border-error`, `--border-success`; watercolor accents `--watercolor-blue: #6B9BD2`, `--watercolor-pink: #D4A0A0`, `--watercolor-green: #7BA68C`.
- dark: none (explicit Light-only exception; no dark mode toggle, no `prefers-color-scheme: dark`, no `.dark` class).
- shape: deliberately small radii `--radius-sm: 2px`, `--radius-md: 4px`, `--radius-lg: 8px`; irregular frame corners via uneven `clip-path` polygons or `border-radius: 255px 15px 225px 15px / 15px 225px 15px 255px`; `--shadow-sm`, ink-bleed `--shadow-md: 0 0 20px rgba(26,26,26,0.15)`; `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`; intentional off-grid tilt/offset utilities (`.tilt-left`, `.tilt-right`, `.offset-sm`, `-1deg` to `2deg`).
- motion: `--transition-fast: 120ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `prefers-reduced-motion` disables rotations, reveals, and grain animation.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts only; `--font-base: 'Libre Baskerville', serif` (body warmth); `--font-hand: 'Caveat', cursive` (handwritten accents, heading annotations, arrow labels, testimonial signatures).
- scale: fluid sizing; Libre Baskerville base paired with Caveat handwritten accents.
- icons: Google Material Symbols only for UI icons; exception permits inline stroke-only hand-drawn SVG doodles (leaf, star, coffee cup), arrows, and squiggly underlines (irregular paths, varied `stroke-dasharray`, no fill, styled via CSS classes with zero presentation attributes).

## COMPONENT OVERRIDES
- btn: irregular hand-drawn border style; hover intensifies `.ink-bleed` shadow + `rotate(0.5deg)`; focus dashed ink-style outline ring; active `scale(0.97)`; distinct `.btn-danger`-style action; animated Google Icon loading spinner.
- card: `--bg-secondary` paper tone, irregular hand-drawn borders, `.ink-bleed` shadow, distinct `-1deg` to `2deg` card tilts; hover `translateY(-2px)` + shadow shift.
- other: Tailwind CSS + custom CSS in `@layer`/classes (`.btn`, `.card`, `.input-group`, `.watercolor-splash`, `.ink-bleed`, `.paper-grain`); strict BEM (`.card__title`, `.card--featured`); dashed ink outline focus ring on inputs and green watercolor valid state; raw `https://picsum.photos` photography with `filter: saturate(0.6) contrast(0.95)`, slight rotation, and torn/irregular `clip-path` edges; paper-textured backdrop if modal is used.

## SECTIONS
- header: clean landing navigation (optional sticky/top bar + optional intentional scroll-down arrow cue).
- hero: headline with inline SVG squiggly underline, hand-drawn arrow pointing to CTA, raw desaturated/torn-edge `picsum.photos` image.
- features: 3 asymmetric tilted cards with stroke-only doodle icons.
- how_it_works: 3 numbered steps with hand-drawn connecting arrows.
- testimonials: rotated cards with real quotes and `Caveat` handwritten signatures.
- pricing: 3 tiers; middle tier emphasized with `.watercolor-splash` background.
- faq: accessible accordion (`<details>`/`<summary>` or ARIA widget) with hand-drawn expand indicators.
- cta: `.watercolor-splash` background, `.ink-bleed` CTA button, email capture.
- footer: secondary links and newsletter `.input-group` demonstrating all input states.

## DO / DONT
- do: keep `align-items: center` flex default while creating asymmetry via `.tilt-left`/`.tilt-right`/`.offset-sm` and margins; style decorative SVGs via CSS classes only; apply `.paper-grain`, `.ink-bleed`, and `.watercolor-splash`.
- dont: add dark mode or `.dark` overrides; use polished uniform large border-radii; put presentation attributes or `style="..."` on inline SVGs; use random per-load rotations or intentional friction exceeding ~1s delay.
