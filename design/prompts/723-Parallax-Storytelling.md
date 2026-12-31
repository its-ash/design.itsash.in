# THEME: Parallax Storytelling
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s modern narrative, scroll-driven, immersive, layered, cinematic storytelling
- brand: invent one coherent fictional storytelling/journaling platform with name, logo text, consistent voice, and real English marketing copy; Tailwind CSS utilities + generic component classes (`.btn`, `.btn-primary`, `.btn-danger`, `.card`, `.input-group`, `.chapter`, `.layer`) via `@layer`/`@apply` bound to CSS vars (do not mix BEM)

## TOKENS
- light: `--primary`, `--secondary`, `--bg-primary` (mood-fitting warm/cool tint like soft paper, pale sky, or muted cream, never `#ffffff`, `#fefefe` max), `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; narrative gradients `--gradient-hero`, `--gradient-layer-1`..`--gradient-layer-5`, `--gradient-cta`
- dark: `.dark` + `prefers-color-scheme:dark`; every parallax layer, gradient, and section-scoped `.chapter--*` palette has a full designed dark variant (no inverted filter); pre-paint theme init from `localStorage` / `prefers-color-scheme`
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`; parallax depth `--z-layer-1`..`--z-layer-5`, `--z-header`, `--z-dropdown`, `--z-modal`, `--z-toast`; `overflow-x:hidden` on body/parallax containers
- motion: `--transition-fast` (~150ms), `--transition-normal` (~300ms), `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; single `rAF` loop with lerp smoothing + passive scroll listener driving `transform:translate3d(0, calc(var(--scroll-progress) * var(--layer-speed)), 0)`; `will-change:transform` only while actively animating; single IntersectionObserver `.js-reveal` (staggered `transition-delay` tokens, `unobserve` after reveal); optional `scroll-snap-type:y proximity` on viewport-fitting containers only; reduced motion disables parallax, sticky pinning, scroll snap, smooth scroll, and reveal transforms

## TYPOGRAPHY & ICONS
- fonts: Google Fonts cinematic display (e.g. Fraunces or Playfair Display) -> `--font-display` for chapter headlines; body (e.g. Inter) -> `--font-base`
- scale: fluid `clamp()` sizing; one `<h1>` in Hero, logical `<h2>` per section
- icons: Google Material Symbols; decorative parallax artwork built via CSS gradients, `clip-path` polygons, `border-radius`, `box-shadow` (no inline SVGs/images); avatars = CSS gradient circles with initials

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-primary`, `.btn-danger` (distinct in both themes); Hero secondary CTA or Final CTA primary + newsletter submit run loading -> success simulation
- card: `.card` using `--bg-secondary` + shadow tokens; static-content safe (shimmer/empty optional unless async)
- other: `.chapter--*` local token re-scoping preserving AA contrast in both themes; top-of-viewport scroll progress bar (`role="progressbar"`, `aria-valuemin/max/now`); conditional modal (only if added, e.g. "Watch the story", full open/loading/success/error/close states; omit if unused)

## SECTIONS
- header: fixed translucent/blurred (`backdrop-filter`), top-edge scroll-progress bar, brand, smooth-scroll anchors, theme toggle, mobile hamburger disclosure
- hero: `min-height:100svh`, 3-5 stacked CSS parallax layers (`aria-hidden="true"`, `pointer-events:none`, normal-flow top content layer), `<h1>` in `--font-display`, subheadline, primary CTA (scrolls to Pricing) + secondary CTA, animated Material scroll cue
- features: 3 cards (row -> column), Material icon, staggered scroll reveal
- how_it_works: 3 steps with `position:sticky` visual while steps scroll past; IntersectionObserver highlights active step with token styles; static/visible under reduced motion
- testimonials: 3 quote cards, CSS-gradient initial avatars, Material `star` ratings, names & roles
- pricing: 3 tiers, middle tier featured (badge + elevation); monthly/yearly billing toggle (`aria-pressed`, polite `aria-live` price announcement); each tier CTA implements full states
- faq: 5-6 real questions, rotating Material chevron, `grid-template-rows` or `max-height` transition
- cta: cinematic closing chapter with 3-5 parallax gradient layers, headline, primary button (loading -> success simulation), newsletter `.input-group`
- footer: multi-column flex (brand blurb, Product, Company, Resources/Legal), Material social icons (`aria-label`), copyright, back-to-top

## DO / DONT
- do: apply theme before first paint; keep foreground text outside `perspective:1px` containers (avoid subpixel blur) with `scale()` compensation if used; apply `.js-reveal` hidden initial state only via JS so no-JS stays 100% visible
- dont: move parallax layers with `top`/`margin`; mix BEM into the utility+generic class convention; let `scroll-snap-type` trap scrolling; ship a half-built modal
