# THEME: Kinetic Typography
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Typographic, Animated, Expressive, Dynamic, 2020s Modern; keywords: motion text, animated type, moving letters, dynamic, typing effect, morphing, scroll-triggered text; text IS the visual element (zero raster images); CSS stack: hand-authored CSS via `@layer reset, tokens, base, components, animations;` (no Tailwind/frameworks); JS animation: GSAP 3.x core + ScrollTrigger via cdnjs (`defer`, no SplitText plugin).
- brand: Typeflow (fictional kinetic typography design tool); real English copy, no lorem ipsum; both Light and Dark modes mandatory; `localStorage` key: `'kinetic-theme'`.

## TOKENS
- light: `:root`; `--bg-primary: #f6f4ee` (warm paper, never `#ffffff`); `--bg-secondary: #fefefe`; `--text-primary: #14141c`; `--text-secondary: #4f4f5c`; `--primary: #3a2fe0` (electric indigo); `--on-primary: #fefefe`; `--secondary: #c93a17` (vermillion accent); `--on-secondary: #fefefe`; `--text-success: #0e7a43`; `--text-error: #bb1f24`; `--border-default: #d8d4c8`; `--border-error: #bb1f24`; `--border-success: #0e7a43`; `--shadow-sm: 0 1px 2px rgba(20,20,28,.08)`; `--shadow-md: 0 10px 30px rgba(20,20,28,.14)`.
- dark: `:root.dark` + `@media (prefers-color-scheme: dark) { :root:not(.light) }` (synchronized); `--bg-primary: #101014`; `--bg-secondary: #1a1a22`; `--text-primary: #f4f2ea`; `--text-secondary: #a8a8b8`; `--primary: #8b8cff`; `--on-primary: #14141c`; `--secondary: #ff6a3d`; `--on-secondary: #14141c`; `--text-success: #3ecf8e`; `--text-error: #ff6b6b`; `--border-default: #2a2a35`; `--border-error: #ff6b6b`; `--border-success: #3ecf8e`; `--shadow-sm: 0 1px 2px rgba(0,0,0,.5)`; `--shadow-md: 0 10px 30px rgba(0,0,0,.6)`.
- shape: `--radius-sm: 6px`; `--radius-md: 12px`; `--radius-lg: 20px`; `--radius-pill: 999px`; `--spacing-gap: 1.5rem`; container max-width `1200px`; `--z-dropdown: 100`; `--z-modal: 1000`; `--z-toast: 1100`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(.4,0,.2,1)`; `--ease-out-expo: cubic-bezier(.16,1,.3,1)`; animate only `transform`, `opacity`, `filter`, and variable font axes; gate hidden-until-animated rules under `html.anim-ready` (added only when GSAP loads AND `prefers-reduced-motion: no-preference`).

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`: `Archivo` variable (`wdth,wght@62..125,100..900`, `--font-display`, enables width/weight morphing) and `Inter` variable (`wght@100..900`, `--font-base`).
- scale: hero headline `clamp(3rem, 10vw, 8.5rem)`, line-height `0.95` to `1.05`; fluid `clamp()` across `640px`, `1024px`, `1280px`.
- icons: Google Material Symbols (`Material Symbols Rounded`); glyphs: `bolt`, `speed`, `gesture`, `auto_awesome`, `star`, `check`, `expand_more`, `arrow_downward`, `menu`, `close`, `dark_mode`, `light_mode`, `progress`, `error`.

## COMPONENT OVERRIDES
- btn: pill radius (`--radius-pill`); `.btn--primary` (`--primary`/`--on-primary`); `.btn-danger` distinct in both themes; `.is-loading` renders rotating Material `progress` icon without changing button dimensions.
- card: `--bg-secondary`, `--border-default`, `--radius-lg`, `--shadow-sm` -> `--shadow-md` hover; `.card--skeleton` shimmer utility.
- other: Kinetic systems: (1) letter-splitter wraps words in `.kt-word` and letters in `.kt-letter` inside overflow-hidden line mask with class-driven stagger `.lt-01`..`.lt-30` in CSS (~35ms, `translateY(110%)` + rotation + blur, `--ease-out-expo`); (2) typing subline in DOM clipped from `width: 0` via `steps(N)` to `Nch` (hardcoded char count) + `steps(1)` blinking `border-right` caret; (3) rotating 3-word morph stack (`aria-hidden="true"` + `.sr-only` full sentence) animating `opacity`, `filter: blur()`, `scale`, and Archivo `font-variation-settings`/`font-weight`; (4) `.kt-gradient-text` (`linear-gradient(90deg, var(--primary), var(--secondary))`, prefixed + standard `background-clip: text`, >=3:1 stops in both modes); (5) GSAP ScrollTrigger hero timeline, batched reveals, and optional scrub-parallax outlined ghost words (`-webkit-text-stroke` + `@supports` fallback, `aria-hidden`).

## SECTIONS
- header: sticky (`--z-dropdown`), text wordmark, anchor nav (Features, How It Works, Testimonials, Pricing, FAQ), CSS-swapped sun/moon theme toggle, primary CTA, mobile `.nav__toggle` menu (`--z-modal`, `aria-expanded`, Esc/overlay close, focus managed); `scroll-margin-top` offsets.
- hero: oversized H1 (`clamp(3rem, 10vw, 8.5rem)`), letter-split entrance, 1 gradient-filled word, 1 morphing 3-word stack (e.g., "Move. Matter. Mesmerize."); `steps()` typing subline; short value paragraph; primary CTA + ghost CTA (to How It Works); bouncing scroll cue (`arrow_downward` + "Scroll").
- extra: pure-CSS infinite marquee strip between Hero and Features (duplicated content with `aria-hidden`, `translateX` keyframes, gated by `anim-ready`, paused on reduced motion).
- features: header with staggered letter reveal; 3 cards: gradient icon tile (Material Symbol), display-font title, description, "Learn more" text link.
- how_it_works: 3 numbered steps with giant outlined numerals (`01 02 03` via `-webkit-text-stroke` + fallback), staggered scroll-triggered rise+blur reveals, connected by decorative animated rule.
- testimonials: 1 featured large-quote card (oversized typographic quote glyph) + supporting grid; 5 `star` icons; fictional names/roles; pure-CSS gradient-circle initial avatars; scroll-staggered entrance.
- pricing: Monthly/Yearly toggle (`aria-pressed`, `.is-yearly` swaps CSS `display` spans, `aria-live="polite"` "Yearly pricing shown, save 20%"); 3 tiers: Starter (free), Pro (highlighted, "Most popular" badge, elevated card), Studio; `check` lists.
- faq: 6 English Q&As; `<button>` (`aria-expanded`, `aria-controls`) + `grid-template-rows: 0fr -> 1fr` transition, rotating `expand_more` chevron, single-open behavior.
- cta: giant `.kt-gradient-text` headline + email `.input-group` (simulated timeout loading -> success/error in `aria-live`).
- footer: flex-wrap columns (Product, Company, Resources), brand blurb, text/Material Symbol social links, auto-updating copyright year, "Back to top" link.

## DO / DONT
- do: place `<script src="script.js" defer>` in `<head>` so persisted theme applies before first paint; use Flexbox for layouts (`align-items: center` default) and Grid only for 2D card rows; add `overflow-x: clip` on `body`.
- dont: load GSAP SplitText plugin; use inline styles for stagger delays; use raster images, inline SVGs, or CSS frameworks; animate layout properties.
