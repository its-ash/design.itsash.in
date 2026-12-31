# THEME: KITE FESTIVAL - Paper Winds
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s contemporary festival aesthetic; airy, playful, colored tissue paper catching the wind; warm sunrise gradients, frosted-glass translucent panels, soft blurred backdrop glows, gentle floating motion
- brand: "Kite Festival - Paper Winds", an interactive browser game where players build, fly, and race physics-driven paper kites in a wind-swept festival world; original English festival/wind/flight marketing copy

## TOKENS
- light: default primary mode; `--primary: #ffb27a` (sunrise peach CTA base); `--secondary: #e88a9a` (blossom pink); `--accent-violet: #b06a9a`; `--accent-deep: #6a4a8a`; `--ink: #4a2438`; `--plum: #5a2440`; `--bg-primary: #fdf5ee` (never `#ffffff`; `#fefefe` only if near-white surface unavoidable); `--bg-secondary: rgba(255,255,255,0.55)` (glass + `backdrop-filter`); `--text-primary: #4a2438`; `--text-secondary: #6a4a8a`; `--border-default: rgba(74,36,56,0.14)`; `--grad-primary: linear-gradient(135deg, #ffb27a, #e88a9a, #b06a9a)`; `--text-success`/`--text-error`/`--border-success`/`--border-error` harmonized muted-green and warm-red passing WCAG AA
- dark: mandatory under `.dark` on `<html>`, `localStorage` key `kite-theme` (fallback `matchMedia('(prefers-color-scheme: dark)')`); deep plum backgrounds darkened from `#4a2438`/`#5a2440` (e.g. `#1f1018`, `#2a1420`); glass `rgba(90,36,64,0.45)` + blur; light text `#ffd9bd` / `#f6e7ea`; keep peach/pink gradient accents; gradient buttons (`#ffb27a` to `#e88a9a`) always use dark plum text
- shape: `--radius-sm: 8px`; `--radius-md: 14px`; `--radius-lg: 24px`; `--shadow-sm`/`--shadow-md` soft plum-tinted (e.g. `0 8px 24px rgba(90,36,64,0.12)`); `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`; Tailwind Play CDN for layout/spacing + plain CSS in `style.css` (no `@apply` in external CSS)
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4,0,0.2,1)`; staggered `float/sway` keyframes (8-16s); gentle pointer-parallax drift in `script.js`; `prefers-reduced-motion: reduce` disables parallax, floating, and spinners while keeping instant state feedback; `scroll-behavior: smooth` only under `prefers-reduced-motion: no-preference`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` Poppins (600-700) to `--font-display`, Inter (400-500) to `--font-base`
- scale: fluid `clamp()` typography; single hero `h1` with gradient text (`background-clip: text` on `--grad-primary`) + `filter: drop-shadow()` (avoid `text-shadow` bleed on transparent text; soft `text-shadow` on solid-color text)
- icons: Google Material Symbols (Rounded); glyphs: `kites` (logo, fallback `toys`/`air`), `air`, `cloud`, `toys`, `sports_esports`, `groups`, `palette`, `format_quote`, `star`, `check`, `close`, `menu`, `expand_more`, `play_arrow`, `check_circle`, `error`, `arrow_upward`, `light_mode`, `dark_mode`; decorative kites drawn purely in CSS (clip-path/borders + pseudo-element ribbon tails)

## COMPONENT OVERRIDES
- btn: `.btn` (`--radius-md`, `font-weight: 600`); `.btn-primary` (`background: var(--grad-primary)`, dark plum text, `--shadow-sm`, hover brightness lift + `translateY(-1px)` + `--shadow-md`); `.btn-glass` (`rgba(255,255,255,0.35)` light / plum glass dark, 1px `--border-default`, `backdrop-filter: blur(10px)`); focus-visible ring from `--primary` (2px offset); `.btn-danger` distinct warm-red in both themes; `.is-success`/`.is-error` paired with `check_circle`/`error`
- card: `.card` uses `--bg-secondary`, `backdrop-filter: blur(16px) saturate(1.4)` + `-webkit-backdrop-filter`, 1px `--border-default`, `--radius-lg`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md` + border tint shift; `:focus-within` border shifts to `--primary`; `.skeleton` shimmer keyframes for modal loading
- other: `.input-group` (column <640px, row >=640px, gradient-tinted focus ring, inline confirmation "You're on the list!"); Hero demo modal (`rgba(74,36,56,0.5)` + `blur(4px)`, `z-index: var(--z-modal)`, ~800ms `.skeleton` shimmer loading -> CSS-drawn drifting kites mini-scene); dash-modifier naming (`.btn`, `.btn-primary`, `.btn-glass`, `.btn-danger`, `.card`, `.input-group`, `.nav-link`, `.section-title`, `.badge-step`, `.kite`, `.kite-tail`, `.skeleton`)

## SECTIONS
- header: sticky glass bar (blur, translucent bg, bottom border); `kites` logo + wordmark, anchors (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle (`kite-theme`), compact `.btn-primary` CTA; mobile hamburger (`aria-expanded`/`aria-controls`) opens animated flex-column glass menu; `scroll-margin-top` on anchored sections
- hero: centered flex column; gradient `h1` (`--grad-primary` + `drop-shadow()`); `--text-secondary` subhead; `.btn-primary` "Play the Winds" (anchors to Features), `.btn-glass` "Watch how it flies" (opens demo modal); 3-5 CSS-drawn diamond kites (`.kite`, `.kite-tail`, staggered 8-16s float/sway + pointer parallax)
- features: 3 glass `.card`s with white Material Symbol inside `--grad-primary` circle badge, title, copy (physics-driven flight, festival multiplayer, kite crafting/customization)
- how_it_works: 3 steps in flex row (column mobile) with numbered gradient `.badge-step` (01/02/03), step icons, pure-CSS dashed connector line on desktop; copy: build your kite -> catch the wind -> rule the festival
- testimonials: 3 glass cards; tinted `format_quote`, quote, CSS gradient circle monogram avatar (no images), name + role, filled `star` icons + visually hidden "Rated 5 out of 5"
- pricing: 3 `.card`s; center tier "Festival Ace" elevated with gradient border (padding-box/border-box or pseudo-element), "Most Popular" badge, `.btn-primary`; side tiers `.btn-glass`; features marked with `check` vs `close`
- faq: 4-6 items via restyled `<details>/<summary>` or button+panel (`aria-expanded`/`aria-controls`); rotating `expand_more` chevron; smooth CSS height animation
- cta: deep plum gradient band (both modes) holding glass panel: headline, subcopy, `.input-group` email capture, `.btn-primary` submit (loading -> success `aria-live` confirmation), privacy note, reduced-scale kite silhouettes
- footer: deep plum gradient (`#4a2438` to `#5a2440`, deepened in dark mode) with light peach/rose text; logo + tagline, 2-3 secondary link columns (real anchors + `href="#"` only for unspecified pages), social Material Symbols with `aria-label`, copyright
- extra: fixed decorative global backdrop (`pointer-events: none`) behind all content with diagonal `--grad-primary` wash + 2 large blurred radial glow orbs (`filter: blur(60px)`, peach and violet, low opacity)

## DO / DONT
- do: draw kites purely with CSS clip-path/borders + pseudo-element tails; keep dash-modifier naming consistent; pair dark plum text with `#ffb27a` to `#e88a9a` gradient fills; use Tailwind Play CDN without `@apply` in `style.css`
- dont: use `#ffffff` page backgrounds, inline SVGs, local icon files, emoji icons, images/video in the demo modal, `text-shadow` bleed on transparent gradient text, or BEM mixed with dash modifiers
