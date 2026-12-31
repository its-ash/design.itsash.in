# THEME: ALBA: Balloon Festival at Dawn
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Glassmorphism hot-air balloon festival at dawn; blurred translucent panels over layered dawn gradients, soft elevation, generous radii, floating balloon orbs.
- brand: `ALBA` (`© 2025 ALBA Balloon Festival`); polished English copy (dawn, first light, wind, wonder); no lorem ipsum; no external images or URLs.

## TOKENS
- light: canonical default (`:root`); `--primary: #6a5560` (deep mauve fill + near-white text); `--primary-soft: #967f8a`; `--primary-alt: #7a5f6a`; `--secondary: #b06a7e` (dawn rose: accents, focus rings, badges); `--accent-peach: #e8a490`; `--accent-gold: #ffd9a0`; `--bg-primary: #f6ebe6` (warm dawn near-white; `#fefefe` only where near-white surface needed, never `#ffffff`); `--bg-secondary: rgba(255, 250, 244, 0.55)` (glass tint); `--text-primary: #3b2c33` (deep plum ink); `--text-secondary: #6a5560`; AA `--text-success` (~`#2f7d5a`), `--text-error` (~`#b3261e`); `--border-default`, `--border-success`, `--border-error`; `--glass-bg`, `--glass-border`, `--glass-highlight`, `--glass-blur: 16px`, `--glass-saturation` (1.4).
- dark: pre-dawn night in `.dark` + `@media (prefers-color-scheme: dark)` (`localStorage` key `"alba-theme"` read as first statements of `script.js`, defaulting to light when unset and no OS preference); deep plum `--bg-primary` (~`#221922`), `--bg-secondary` (~`rgba(64, 46, 58, 0.5)`), `--text-primary` (~`#f5ecef`), `--text-secondary` (~`#c9b4bf`), glass border `rgba(255,255,255,0.12)`, brightened peach/gold accents, lightened success/error; primary buttons invert to light fill (e.g. `--accent-gold` or lightened mauve) with dark ink text.
- shape: `--radius-sm: 10px`; `--radius-md: 18px`; `--radius-lg: 30px`; `--shadow-sm`, `--shadow-md`, layered `--shadow-glass`; `--spacing-gap`; `--z-dropdown: 100`, `--z-nav: 900`, `--z-modal: 1000`, `--z-toast: 1100`; breakpoints `640px`, `900px`, `1200px`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; 8-14s alternating float keyframes on balloon orbs; IntersectionObserver reveals; bounce scroll-cue chevron; `prefers-reduced-motion` disables float/bounce loops, makes reveals instant, minimizes transitions.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` + `preconnect` + `display=swap`; `--font-display: 'Poppins'` (600/700); `--font-base: 'Inter'` (400/500).
- scale: fluid `clamp()` type and spacing; Tailwind Play CDN (`https://cdn.tailwindcss.com`) for layout scaffolding only, with component classes in `style.css` `@layer components` referencing `var(--...)`; strict BEM.
- icons: Google Material Symbols (Rounded variable font: `FILL`, `wght`, `opsz`); glyphs: `wb_twilight`, `celebration`, `groups`, `expand_more`, sun/moon toggle; no inline SVGs, emoji icons, or local icon files.

## COMPONENT OVERRIDES
- btn: `.btn--primary` (mauve solid light / inverted light fill + dark ink dark); `.btn--secondary` (glass/outline); `.btn--ghost`; `.btn--danger` distinct in both themes (e.g. `"Clear selection"` in booking modal); `--secondary` `:focus-visible` ring.
- card: `.card` glass surface (`backdrop-filter: blur(var(--glass-blur)) saturate(1.4)` + `-webkit-`, `@supports` raised-alpha fallback, `--bg-secondary`, `--border-default`, `--radius-md` / `--radius-lg` on major panels); hover `translateY(-2px)` + `--shadow-md`; `:focus-within` border `--secondary`; `.card--skeleton` shimmer; `.card--empty`.
- other: reusable booking `.modal` (`--z-modal`, `Clear selection` `.btn--danger`, tier preselection via `data-tier`, `.is-loading` submit -> success state); bottom glass toast region (`--z-toast`, `aria-live="polite"`, success/error, auto-dismiss); FAQ `grid-template-rows: 0fr -> 1fr` + `expand_more` 180deg.

## SECTIONS
- header: sticky glass navbar (`--z-nav`), `"ALBA"` wordmark, anchors (Features, How It Works, Testimonials, Pricing, FAQ), sun/moon theme toggle (`aria-pressed`, `aria-label="Toggle dark mode"`), `"Get Tickets"` `.btn--primary` opening booking modal; `<=640px` links collapse into accessible disclosure (`button` + `aria-expanded` + panel).
- hero: `min-height: 100svh` (`100vh` fallback); centered glass panel with `h1` (`"Rise with the sun."`), subhead, meta line with Material Symbols (dates, location, admission), `.btn--primary` `"Reserve Your Dawn"` (modal) + `.btn--secondary` `"Explore the Festival"` (anchor); sun-glow radial near horizon; bouncing scroll-cue chevron.
- features: 3 glass cards (1 col -> 3 cols `>=900px`) with icon in glass circle, `h3`, 2-3 sentence copy: `wb_twilight` **Sunrise Mass Launch**, `celebration` **Night Glow Spectacle**, `groups` **Festival Village**.
- how_it_works: 3 numbered glass tiles (`01 Pick your dawn`, `02 Arrive before first light`, `03 Lift off at sunrise`) with icon, `h3`, copy; gradient connector line on desktop, stacked on mobile.
- testimonials: 3 glass cards with quote, initials over CSS gradient circle avatar, name, role; demonstrate `.card--skeleton` shimmer (~400ms) on initial load before reveal with zero layout shift.
- pricing: 3 glass tiers (`Dawn Pass`, `Sky Pass`, `Alba VIP`); middle tier `.card--featured` with gradient border and `"Most Popular"` badge (includes star icon); tier name, price, per-person note, 4-5 `check` features, CTA opening booking modal with `data-tier` preselected.
- faq: 5 accordion items (weather/wind policy, refunds, accessibility, what to bring, parking & shuttles).
- cta: wide glass panel with gradient glow, headline (`"The sky is calling."`), `.input-group` email capture + `.btn--primary` (simulated ~1s `.is-loading` -> `.is-success` + toast `"You're on the list - see you at first light."`).
- footer: secondary link groups (`Explore`: section anchors; `Info`: Safety Guidelines, Travel & Parking, Accessibility, Press Kit; `Legal`: Privacy, Terms), contact line with Material Symbols, plain-text social links (no SVG brand logos), `© 2025 ALBA Balloon Festival`.
- extra: fixed multi-layer body dawn gradient (light: `#ffd9a0` -> `#e8a490` -> rose-mauve haze; dark: deep plum night + faint horizon glow) + 3-5 slow-floating blurred radial-gradient `"balloon"` orbs (`filter: blur()`, 8-14s float) + soft hero horizon sun-glow (`aria-hidden="true"`, `pointer-events: none`).

## DO / DONT
- do: read `"alba-theme"` first in `script.js`, defaulting to light when absent and no OS preference; tint glass toward text color if needed for AA contrast over gradients; prevent overflow with `min-width: 0` + `flex-wrap`.
- dont: use `#ffffff`, external images, or `overflow-x: hidden` as a layout-bug crutch; use dark text on dark primary button in dark mode; hardcode hex colors in Tailwind utilities; use inline SVGs or emoji icons.
