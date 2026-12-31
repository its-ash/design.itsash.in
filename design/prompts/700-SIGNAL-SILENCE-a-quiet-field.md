# THEME: SIGNAL & SILENCE: a quiet field
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Space/Cosmic, 2020s Contemporary; vast calm cosmic field (silence) with precise cyan pulses, constellation points, warm golden accents, frosted glass, blur; quiet & precise, never neon-cluttered; Light "Dawn Field" default, Dark "Deep Field" mandatory
- brand: English copy in a quiet, precise voice carrying the signal/silence metaphor across every section; clean custom CSS in `style.css` with strict BEM (no utility framework); pure-CSS star fields, constellations, and pulse rings (no images, no inline SVGs)

## TOKENS
- light: "Dawn Field": `--bg-primary:#DCEBFF`; `--bg-secondary:#F2F8FF` (`#fefefe` max near-white, never `#ffffff`); `--primary:#070B1A` + `--on-primary:#DCEBFF`; `--secondary:#FFD9A8`; `--accent:#7FE3FF` (decorative only in light mode: glows, borders, gradients, pulse rings; never body text); `--text-primary:#070B1A`; `--text-secondary:#3C4A6B`; `--text-success:#0F7B5F`; `--text-error:#B3261E`; `--border-default:rgba(7,11,26,0.14)`; `--border-success`/`--border-error` derived; `--focus-ring:#1187A8`; `--surface-glass:rgba(254,254,254,0.55)`
- dark: "Deep Field" (`html.dark`): `--bg-primary:#070B1A`; `--bg-secondary:#0E1732`; `--primary:#7FE3FF` + `--on-primary:#070B1A`; `--secondary:#FFD9A8`; `--accent:#7FE3FF` (accent text permitted on dark); `--text-primary:#DCEBFF`; `--text-secondary:#9FB4D9`; `--border-default:rgba(220,235,255,0.16)`; `--focus-ring:#7FE3FF`; `--surface-glass:rgba(220,235,255,0.07)`; soft cosmic shadows + subtle cyan glow
- shape: `--radius-sm:8px`, `--radius-md:14px`, `--radius-lg:24px`; `--shadow-sm`, `--shadow-md`; `--spacing-gap` (fluid/clamp); `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`; glass surfaces `backdrop-filter:blur(14px)` with `@supports not (backdrop-filter: blur(1px))` solid higher-opacity fallback
- motion: `--transition-fast:150ms`, `--transition-normal:300ms`, `--ease-standard:cubic-bezier(0.22,1,0.36,1)`; keyframes: `twinkle`, `drift`, `pulse-ring`, `float`, `shimmer`, `spin`; IntersectionObserver `.is-in-view` reveals gated behind `html.js` (content visible without JS); reduced-motion disables decorative keyframes and guards `scroll-behavior:smooth`

## TYPOGRAPHY & ICONS
- fonts: `--font-display`: Space Grotesk (headlines); `--font-base`: Inter (body)
- scale: fluid `clamp()` sizing; Hero display headline uses `background-clip:text` gradient + subtle `text-shadow` glow on one accent phrase only
- icons: Google Material Symbols Outlined (`dark_mode`, `light_mode`, `satellite_alt`, `blur_on`, `graphic_eq`, `format_quote`, `check`, `expand_more`); zero inline SVGs, local icon files, or emoji; star fields via layered radial-gradients/`box-shadow` dots, constellations via thin gradient pseudo-elements

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--primary`/`--on-primary`), `.btn--ghost` (glass surface + `1px --border-default`); focus ring from `--focus-ring` (outline + box-shadow); CSS border-circle spinner or rotating Material Symbol on load; `.btn--danger` distinct in both themes if added
- card: Glass `.card` (`blur(14px)`, `--surface-glass`, `--border-default`, `--shadow-sm`, `--radius-lg`); hover `translateY(-2px)` + shadow/glow shift; `focus-within` border highlight; `.card--skeleton` shimmer; reusable `.empty-state` (Material icon + guidance)
- other: Flexbox macro/micro layouts (`align-items:center` default; document exceptions for top-aligned footer cols & mobile vertical step connector); omit modal unless needed (`role="dialog"`, focus trap if added); theme toggle uses dynamic `aria-label` ("Switch to dark mode"/"Switch to light mode") + `aria-pressed`

## SECTIONS
- header: Sticky translucent glass bar (`backdrop-filter`, `z-index:var(--z-dropdown)`): "SIGNAL & SILENCE" wordmark, anchor links (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, mobile accessible disclosure menu
- hero: `min-height:100svh`; layered bg: palette gradient, 2-3 `drift` blurred aurora blobs, `twinkle` radial-gradient CSS star field, sparse thin pseudo-element constellations; content: glass kicker pill (Material icon + microcopy), Space Grotesk H1 (gradient text + glow on 1 accent phrase), paragraph, `.btn--primary` + `.btn--ghost`, signal visual (`aria-hidden="true"` concentric `pulse-ring` scale/fade circles radiating from `satellite_alt` icon)
- features: 3 glass cards in `flex: 1 1 280px` wrapping row -> column on mobile; Material icon (`satellite_alt`, `blur_on`, `graphic_eq`) in gradient-rimmed circle, title, 2-3 lines copy, staggered reveal
- how_it_works: 3 numbered glass circles (`01`/`02`/`03`) joined by gradient connector line animating/filling on reveal; icon + title + copy; mobile connector vertical + `align-items:flex-start`
- testimonials: 3 glass quote cards: `format_quote` icon, `<blockquote>` + `<figcaption>`, pure-CSS gradient-initial avatar circle, author name/role, quiet themed quote
- pricing: 3 tiers (e.g. "Echo" free, "Signal" pro, "Field" studio); middle tier highlighted (gradient border technique, "Most popular" glass badge, stronger shadow/scale, `.btn--primary`; sides `.btn--ghost`); 3-5 `check` features
- faq: 5 accordion items: `<button aria-expanded aria-controls>` heading + CSS `grid-template-rows: 0fr -> 1fr` panel, `expand_more` rotates 180deg
- cta: Large glass panel over star field, gradient headline, email `.input-group` (~1s simulated loading -> button success state + `aria-live="polite"` message; inline error icon + `--text-error` text)
- footer: Flex columns (mobile stacks; top-aligned exception): brand + 1-line desc, 2-3 link groups (Product, Company, Support), copyright + legal micro-links

## DO / DONT
- do: Wrap glass surfaces in `@supports not (backdrop-filter: blur(1px))` solid fallback; gate scroll-reveal hidden initial state behind `html.js` so content renders without JS; keep cyan `#7FE3FF` decorative only in light mode
- dont: Use any CSS utility framework (raw custom CSS + BEM only); use `#ffffff`, inline SVGs, raster images, emoji icons, or lorem ipsum; rely on color alone for validation or state
