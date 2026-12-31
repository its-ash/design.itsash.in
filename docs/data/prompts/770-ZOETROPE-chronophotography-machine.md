# THEME: ZOETROPE - Chronophotography Machine
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Neumorphism (soft-UI), 2020s Digital; blends vintage-cinema warmth with extruded/inset surfaces, generous radii, warm cream-and-brown palette, subtle machine motion, gold glow accents; keywords: zoetrope, chronophotography, neumorphism, animated, gradient
- brand: ZOETROPE; fictional chronophotography machine capturing motion as sequential frame slices rendered into looping Muybridge-style chronophotographs; complete English copy referencing chronophotography, motion capture, frame sequencing, looping; no lorem ipsum

## TOKENS
- light: default presentation (`localStorage` -> `prefers-color-scheme` -> Light): `--bg-primary: #e8dcc8` (warm cream, never `#ffffff`); `--bg-secondary: #efe4d1` (within +-4% lightness of bg so shadows create relief); `--primary: #1c1410`; `--secondary: #8a795c`; `--text-primary: #1c1410`; `--text-secondary`: darkened derivative of `#8a795c` passing 4.5:1 on cream (e.g. `#6b5c45`); raw `#8a795c` for icons, borders, decorative accents, large display text only; gold `#e8c98f` for gradients/glows/highlights (never text on cream); `--border-default: rgba(28,20,16,.12)`; near-whites derived from `#fefefe` (`rgba(254,254,254,...)`)
- dark: `@media (prefers-color-scheme: dark)` + `.dark` class: `--bg-primary: #120c08`; `--bg-secondary: #1c1410`; `--text-primary: #e8dcc8`; `--text-secondary: #8a795c`; accent `#e8c98f`; `--border-default: rgba(232,220,200,.12)`; `--neu-light` must be gold/cream-tinted low-alpha so dual-shadow relief reads on near-black
- shape: `--text-success`, `--text-error` warm-tinted WCAG AA in both themes & distinct from `#e8c98f`; `--border-error`, `--border-success`; `--gradient-accent: linear-gradient(135deg, #e8c98f, #8a795c)`; `--neu-light`, `--neu-dark` (top-left light source), `--shadow-out` (extruded), `--shadow-in` (pressed), `--glow` (e.g. `0 0 24px rgba(232,201,143,.45)`); `--radius-sm`, `--radius-md` (>=12px), `--radius-lg` (>=24px); `--shadow-sm`, `--shadow-md`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; continuous keyframe zoetrope drum rotation; staggered `animation-delay` gold glow/opacity pulse across chronophotograph strip; IntersectionObserver scroll reveals; `prefers-reduced-motion: reduce` makes all motion static/instant

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-display`: Space Grotesk (500/700); `--font-base`: Inter (400/500/700)
- scale: fluid `clamp()` typography; `aspect-ratio` + `max-width` scaling visuals; `scroll-margin-top` on sections
- icons: Google Material Symbols (Rounded) exclusively: `aperture` (logo), `light_mode`/`dark_mode`, `menu`, `motion_photos_on`, `grid_view`, `replay`, `star` (`'FILL' 1`), `check`, `expand_more`, `photo_camera`, `mail`, `rss_feed`

## COMPONENT OVERRIDES
- btn: `.btn-primary` (`--gradient-accent` bg, `--primary` dark text, `--shadow-out`), `.btn-secondary` (neumorphic surface, theme text), `.btn-ghost` (border only), `.btn-danger` (distinct in both modes if used); hover brightness/shadow shift + subtle gold glow; `:focus-visible` visible CSS-var ring/glow (never neumorphic shadow change alone); active `scale(0.97)`; loading without dimension change
- card: `.card`, `.card--skeleton` (shimmer keyframes); `--bg-secondary` flat-toned surface, 1px `--border-default`, `--radius-lg`, `--shadow-out`, `--spacing-gap` padding; hover elevation/glow or `translateY(-2px)`; focus-within border/glow highlight; empty state with large Material icon + guidance text
- other: Tailwind layout/spacing OR custom CSS `@layer`/`@apply` (pick one) + BEM (`.input-group`, `.accordion`, `.badge`); `.input-group` focus uses inset `--shadow-in` + gold ring; mobile nav drawer overlay at `--z-modal` (blur + dark tint, `Esc`/backdrop close, focus trap)

## SECTIONS
- header: sticky neumorphic soft bar (subtle bottom shadow, backdrop blur); "ZOETROPE" wordmark + `aperture` icon, anchor links (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, primary CTA "Start Capturing"; mobile `menu` button -> overlay drawer
- hero: 2-col flex row (stacks on mobile); left: eyebrow chip ("The chronophotography machine"), `<h1>` with `--gradient-accent` `background-clip: text`, subcopy, `.btn-primary` "Start Capturing" + `.btn-secondary` "See It in Motion" (smooth-scrolls to How It Works), stat strip ("12 frames · 1/1000s slices · endless loops"); right: pure-CSS zoetrope drum (`aspect-ratio: 1/1`, `border-radius: 50%`, layered `conic-gradient` frame segments, CSS `mask-image`/`-webkit-mask-image` `repeating-linear-gradient` viewing slits, slow keyframe rotation, inset neumorphic center hub, resting `--glow`) + horizontal chronophotograph strip beneath (8-12 small neumorphic frame tiles with staggered `animation-delay` gold glow/opacity pulse); soft radial glow wash behind hero
- features: 3 neumorphic `.card` items: inset circular icon well (`motion_photos_on`, `grid_view`, `replay`), `h3`, 2-3 sentences (motion-slice capture, frame-true sequencing, instant loop rendering)
- how_it_works: 3 numbered stages (`01` / `02` / `03`): extruded number circles, icon, title, copy (position subject -> calibrate frame slices -> spin and loop); flex row desktop, vertical timeline mobile
- testimonials: 3 neumorphic quote cards: 5 `star` icons (`'FILL' 1`), quote, CSS initials-avatar circle (no images), invented name + role
- pricing: 3 tiers: Reel (Free), Drum ($19/mo, highlighted: "Most Popular" badge, gradient border, stronger `--glow`, slight raise, `.btn-primary`), Studio ($49/mo); outer tiers `.btn-secondary`; `check` feature lists; all pricing CTAs anchor to Final CTA
- faq: 4-6 Q&As accordion: `<button aria-expanded aria-controls>` + 180deg `expand_more` chevron + CSS `grid-template-rows: 0fr -> 1fr` panel
- cta: full-width soft panel with radial gold glow wash: `<h2>`, supporting line, `.input-group` email form; submit -> loading -> simulated async success (`--text-success` + icon) or inline error (`--text-error` + icon + error border) via `aria-live`, double-submit blocked
- footer: flex columns (Product, Resources, Company, Legal e.g. Frame Gallery, Capturing Guide, Press Kit, Terms of Service), Material Symbol social icons (`photo_camera`, `mail`, `rss_feed`), logo, tagline, copyright with current year

## DO / DONT
- do: keep `--bg-secondary` within +-4% lightness of `--bg-primary` in light mode so dual shadows create relief; keep neumorphic surfaces flat-toned (gradients on accents, glows, backdrops only); demonstrate `aspect-ratio` and CSS Masks (`mask-image`) on drum/strip
- dont: never use `#ffffff` anywhere; never use `#8a795c` or `#e8c98f` as small body text on cream `#e8dcc8`; never use real brand SVGs for social icons; no images or inline SVGs for the zoetrope drum
