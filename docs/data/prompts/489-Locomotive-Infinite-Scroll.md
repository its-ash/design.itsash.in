# THEME: Locomotive Infinite Scroll
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Kinetic, fluid-motion showcase for a smooth-scroll animation library; demonstrates smooth scroll, parallax layers, scroll-driven reveals, kinetic type, and scroll progress.
- brand: Invented product name (e.g., Momentum, Glide, Flowstate); original, confident English product copy; zero lorem ipsum.

## TOKENS
- dark: (default) `--bg-primary:#1A1A2E`; `--bg-secondary:#16213E`; `--text-primary:#fefefe` (never `#FFFFFF`); `--text-secondary:#A29BFE`; `--primary:#6C63FF` (darken fill e.g. `#5B52E8` if `#fefefe` label <4.5:1); `--secondary:#A29BFE`; `--text-error`/`--border-error:#FF6B6B`; `--text-success`/`--border-success:#00D2FF`; `--accent-coral:#FF6B6B`; `--accent-mint:#00D2FF`; deep black shadows + subtle indigo glow
- light: `--bg-primary:#F0F0F5`; `--bg-secondary:#fefefe`; `--text-primary:#1A1A2E`; `--text-secondary` muted charcoal (e.g. `#3C3C55`); `--primary:#6C63FF` decorative/large, darkened indigo (e.g. `#4E46D4`) for text meaning; `--secondary:#6C63FF`; `--text-error`/`--border-error` darkened coral (e.g. `#D94F4F`); `--text-success`/`--border-success` darkened mint/teal (e.g. `#0090B8`); soft gray shadows
- shape: `--radius-sm:8px`; `--radius-md:16px`; `--radius-lg:24px`; `--spacing-gap:1.5rem`; `--z-header:900`; `--z-progress:950`; `--z-dropdown:1000`; `--z-modal:2000`; `--z-toast:3000`; `--progress:0`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.16,1,0.3,1)`; Locomotive Scroll CDN (`locomotive-scroll.css` + deferred `locomotive-scroll.min.js`), `<main data-scroll-container>`, `smooth:true`, `lerp:0.1` (or `duration:1.2`), `tablet:{smooth:false}`, `smartphone:{smooth:false}`; `data-scroll-speed` `0.1-0.8`; `data-scroll-offset` `10-20%`; `[data-scroll]` hidden (`opacity:0; translate3d(0,60px,0)`, `0.6s ease` / `0.8s var(--ease-standard)`) ONLY under `html.js` -> `.is-inview`, 100ms stagger delays, one-shot content reveals (repeat only on decorative parallax); `IntersectionObserver` fallback for native/touch/reduced-motion/no-JS; `scroll.update()` on resize, `fonts.ready`, image load, accordion toggle

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` (400-800) bound to `--font-base:'Inter',sans-serif`; hierarchy via weight, size, tracking
- scale: fluid `clamp()` typography across hero and sections
- icons: Google Material Symbols (Rounded or Outlined: `bolt`, `speed`, `layers`, `check_circle`, `arrow_downward`, `menu`, `close`, sun/moon); decorative `aria-hidden="true"`

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--secondary`, `.btn--danger`; CSS spinner or rotating Material Symbol on `.is-loading`
- card: `.card` variants `.card--feature`, `.card--step`, `.card--testimonial`, `.card--pricing`
- other: fixed scroll progress bar outside `<main data-scroll-container>` using `transform:scaleX(var(--progress))` (`transform-origin:left`, `--primary`, `scroll.y / scroll.limit`); `.input-group` blur/submit validation; FAQ `grid-template-rows:0fr -> 1fr` + 180deg chevron + `Esc` collapse + `scroll.update()`

## SECTIONS
- header: fixed outside `[data-scroll-container]` (`--z-header`); Material Symbol logo + wordmark, links via `scroll.scrollTo(target,{offset:-80})` (fallback `scrollIntoView`), theme toggle (`aria-label:"Toggle dark mode"`), CTA; on scroll gains `backdrop-filter:blur(10px)` + translucent `--bg-primary` + `--border-default` bottom border; mobile `menu`/`close` drawer (`--z-dropdown`); fixed scroll progress bar (`--z-progress`)
- hero: `100svh`; parallax gradient orbs (`#6C63FF`/`#00D2FF`/`#FF6B6B`) at `data-scroll-speed` `0.1-0.2`; kinetic 2-3 line headline at differential speeds (`0.3`/`0.45`/`0.6`) with optional `overflow:hidden` masked slide from `translate3d(0,100%,0)`; subheadline; 2 CTAs ("Get started" -> Pricing, ghost "See how it works" -> How It Works); bouncing `arrow_downward` cue
- features: horizontal scroll gallery (`data-scroll-section` + `data-scroll-direction="horizontal"`) with 3 `.card--feature` cards wider than viewport (overflow contained inside section); stacks vertically `<768px`, on touch, and under reduced motion
- how_it_works: `~300vh` region with inner panel pinned via `data-scroll-sticky` (`data-scroll-target`), `--section-progress` (`0-1`, `data-scroll-css-progress` or manual JS) filling vertical rail and activating 3 steps at `0.33`/`0.66` via `.is-active` (icon fill + border + weight); stats counters (e.g., "60 fps", "12 kB gzipped", "100% GPU-accelerated") animated ~1200ms exponential ease-out via `rAF` + `toLocaleString()` + `aria-live="polite"`; degrades to static stack on mobile/reduced motion
- testimonials: 3 `.card--testimonial` cards, 100ms stagger reveal, quote, name, role; Material Symbol `person` or seeded `picsum.photos` (`alt`, fixed aspect ratio, `scroll.update()` on load)
- pricing: 3 `.card--pricing` tiers; middle elevated ("Most popular" badge, `--primary` border, slight scale) across both themes; `check_circle` feature lists, CTA
- faq: 5-6 items (performance, a11y, browser support, framework integration, licensing); `scroll.update()` on toggle
- cta: full-bleed with parallax bg layer, headline, email capture `.input-group`
- footer: brand + tagline, 3 columns (Product, Resources, Company), Material Symbol social links with `aria-label`, dynamic copyright year, "Back to top" wired to scroll API

## DO / DONT
- do: author clean framework-free custom CSS (no Tailwind); initialize theme first in deferred `script.js` with `<meta name="color-scheme" content="light dark">`; disable Locomotive, parallax, horizontal/sticky modes, transitions, and counters under `prefers-reduced-motion: reduce`; keep CSS `scroll-behavior:smooth` for no-JS fallback only
- dont: place fixed header, progress bar, or toasts inside `[data-scroll-container]`; run `IntersectionObserver` inside `[data-scroll-container]` during smooth mode; run CSS `scroll-behavior:smooth` alongside Locomotive; use `#FFFFFF` pure white
