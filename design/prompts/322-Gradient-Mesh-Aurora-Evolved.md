# THEME: Gradient Mesh / Aurora Evolved
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: complex multi-color mesh gradients, aurora/northern-lights flow, iridescent overlays, holographic shimmer, prismatic morphing
- brand: 1 coherent fictional product matching the theme (e.g., real-time gradient/mesh design engine for creative teams); English copy only; zero lorem ipsum

## TOKENS
- light: `--primary: #0066FF` (anchor blue for links/focus); `--secondary: #FF00FF`; aurora stops: `--aurora-cyan: #00FFFF`, `--aurora-magenta: #FF00FF`, `--aurora-yellow: #FFFF00`, `--aurora-blue: #0066FF`, `--aurora-green: #00FF66`; `--text-on-gradient: #0a0b16` (dark ink for bright aurora surfaces); light bg cool aurora-tinted near-white (e.g., `#f4f6fc`, `#fefefe` fallback, never `#ffffff`); `--accent-text` darkened per-theme variant (`>= 4.5:1`, never raw neon stops as text on light bg); `--aurora-opacity` softened, `--aurora-blend: normal`; `--star-color` contrast-tuned; `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`, `--glass-bg`, `--glass-border`
- dark: dual-mode mandatory (`.dark` class + `@media (prefers-color-scheme: dark)` with class precedence); full-saturation mesh (`--aurora-opacity`, `--aurora-blend: screen`), stronger `--glow`; `--accent-text` aurora cyan; contrast-tuned `--star-color`; light text on dark surfaces
- gradients: `--gradient-aurora` (5-stop linear-gradient ~135deg, `background-size: 200% 200%` for `background-position` animation); `--gradient-accent` (2-3 stop for buttons/badges); `--gradient-holo` (conic-gradient cycling all 5 stops); >= 4 `radial-gradient` mesh field variables with soft transparent falloff in fixed full-viewport aurora layer
- shape: `--radius-sm` (~8px), `--radius-md` (~14px), `--radius-lg` (~22px); `--shadow-sm`, `--shadow-md`, `--glow` (colored aurora shadow at low alpha); `--spacing-gap`; `--z-dropdown` (sticky header + mobile menu), `--z-modal`, `--z-toast`
- motion: `--transition-fast` (~150ms), `--transition-normal` (~300ms), `--ease-standard` (`cubic-bezier(0.4, 0, 0.2, 1)`), `--aurora-duration` (~20s+ ambient loops); alternating `background-position`/`transform` keyframes per mesh layer; slow `hue-rotate` filter loop on 1 accent layer/element; animate only `transform`, `opacity`, `filter`, `background-position`; `prefers-reduced-motion: reduce` disables aurora flow loops, hue-rotation, transforms, smooth scroll (opacity-only transitions allowed)

## TYPOGRAPHY & ICONS
- fonts: `--font-display`: Space Grotesk (500/600/700); `--font-base`: Inter (400/500/600); Google Fonts `<link>` + `preconnect` with fallback stacks
- scale: fluid `clamp()` type scale; `.text-gradient` (`background-clip: text` + animated `background-position` + solid fallback color) ONLY on display-size keywords (hero keyword, section eyebrows), never body text
- icons: Google Material Symbols (Rounded), filled via `font-variation-settings: 'FILL' 1` (e.g., stars); glyphs: `light_mode`, `dark_mode`, `menu`, `close`, `gradient`, `blur_on`, `auto_awesome`, `animation`, `palette`, `arrow_forward`, `format_quote`, `star`, `check`, `expand_more`, `progress`, `check_circle`, `error`; pure CSS visuals only (overrides SVG/canvas spec: zero `<svg>`, `<canvas>`, or image files; avatars are CSS gradient circles with initials)

## COMPONENT OVERRIDES
- css_arch: dependency-free custom CSS with `@layer tokens, base, layout, components, utilities;` (no external CSS framework); strict BEM (`block__element--modifier`); fixed vocabulary `.btn`, `.card`, `.input-group`, `.section`, `.container`, `.badge`, `.faq-item`, `.holo-border`, `.text-gradient`
- btn: `.btn--primary` uses animated `--gradient-aurora` with subtle dark overlay atop stops + `--text-on-gradient` ink (`>= 4.5:1`), hover slides `background-position`; `.btn--secondary` glass/outline; `.btn--ghost`; `.btn--danger` unmistakably destructive in both themes and distinct from magenta aurora; `border-radius: var(--radius-md)`
- card: `.card--glass` (`--glass-bg`, `--glass-border`, `backdrop-filter: blur()`, `@supports` solid `--bg-secondary` fallback); hover `translateY(-2px)` + `.holo-border` reveal; focus-within shifts border to aurora-blue glow; `--radius-lg`
- other: `.holo-border` 1px `--gradient-holo` frame via conic-gradient + double-mask (`content-box`/`border-box` composite); `.faq-item` native `<details>`/`<summary>` with `expand_more` rotating 180deg on `[open]` + `grid-template-rows` `0fr->1fr` or fade/slide; `.skeleton` shimmer; `.card--empty`

## SECTIONS
- header: sticky glass (strengthens via `.is-scrolled`), gradient wordmark, anchor nav (Features, How It Works, Testimonials, Pricing, FAQ) with gradient underline hover, `light_mode`/`dark_mode` toggle, compact `.btn--primary` CTA; mobile `menu`/`close` dropdown at `--z-dropdown`
- hero: intensified local aurora background; gradient-bordered badge chip; `h1` (`clamp()`) with 1 `.text-gradient` morphing keyword; subheadline; `.btn--primary` ("Start free") + `.btn--secondary` glass ("See how it works"); optional 3-metric stats strip (`--text-secondary`) and/or CSS abstract product-visual panel in glass frame
- features: eyebrow + `h2` + intro; 3 `.card--glass` items (row->col); 48px gradient icon circle with ink Material Symbol, `h3`, copy, "Learn more" link + `arrow_forward`; hover lift + `.holo-border`
- how_it_works: 3 steps (e.g., generate, morph/blend, export) in flex row joined by horizontal gradient connector pseudo-element (vertical on mobile); gradient number circle (1/2/3, ink numerals) or icon, `h3`, copy
- testimonials: 3 glass cards (row->col); `format_quote` accent, quote, 5-star row (filled `star` with `--star-color`), CSS gradient-circle avatar with initials, name + role (`--text-secondary`)
- pricing: 3 static tiers (Free / Pro / Studio, no billing toggle), equal-height flex row (`align-items: stretch` comment); tier name, display price + "/month", `check` list (`--text-success`), CTA; middle tier highlighted with `.holo-border`, `--glow`, extra padding, absolute gradient "Most popular" badge + ink text, `.btn--primary` (others `.btn--secondary`)
- faq: 5-6 native `<details class="faq-item">`/`<summary>`, max-width ~760px centered, flex `space-between`, `expand_more` rotating 180deg on `[open]`
- cta: full-width intensified aurora panel with inner glass scrim for contrast; `h2` with gradient keyword, paragraph, inline email `.input-group` + `.btn--primary` (row->col); JS validation -> loading -> success ("You're on the list" style) or error (`aria-live`)
- footer: `--bg-secondary` + top border; wrapping flex row: brand column (wordmark, 1-line blurb, row of 5 small gradient swatch dots) + 3 link columns (Product, Resources, Company); bottom bar (`space-between`): `(c) 2025` + product name, Privacy/Terms links; hover shifts to `--accent-text`

## DO / DONT
- do: build all mesh/aurora visuals in pure CSS radial-gradients + blend/filter loops; wrap text over mesh in glass scrims; pair bright aurora fills with `--text-on-gradient: #0a0b16`; organize CSS with `@layer tokens, base, layout, components, utilities;` and BEM
- dont: emit `<svg>`, `<canvas>`, or image files; use external CSS frameworks; set raw neon aurora stops as text on light backgrounds; apply `.text-gradient` to body text; let `.btn--danger` blend with magenta accents
