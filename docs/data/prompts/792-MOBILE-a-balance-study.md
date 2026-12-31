# THEME: MOBILE: a balance study
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s-digital Glassmorphism inspired by Alexander Calder's kinetic mobile sculptures; suspended glass discs, thin counterweight bars, drifting gradient color fields, asymmetric layouts balanced by whitespace/typography; keywords: calder, mobile, balance, glass, translucent, gradient, blur, animated, glassmorphism.
- brand: original English copy; voice: calm, precise, sculptural ("equilibrium", "counterweight", "suspension", "in motion, at rest"); no lorem ipsum.

## TOKENS
- light: default primary mode (`color-scheme: light` on `:root`, `<meta name="color-scheme" content="light dark">`); `--primary: #1c1e24`; `--secondary: #9a948a` (decorative-only on light: accents, borders, icons; never small body text); `--bg-primary: #f2f0ec`; `--bg-secondary: #faf9f6`; `--bg-muted: #eceae4`; `--text-primary: #1c1e24`; `--text-secondary: #2a2d36`; `--text-success` & `--border-success` deep green (e.g. `#2e6b3e`, >=4.5:1); `--text-error` & `--border-error` deep red (e.g. `#b3261e`, >=4.5:1); `--border-default: rgba(28,30,36,0.12)`; `--glass-bg: rgba(250,249,246,0.55)`; `--glass-bg-strong: rgba(250,249,246,0.75)`; `--glass-border: rgba(28,30,36,0.08)`; radial blobs from `#eceae4` / `#f2f0ec` / `rgba(154,148,138,...)`.
- dark: `html.dark` + `@media (prefers-color-scheme: dark)` guarded by `html:not(.light)` (`color-scheme: dark`); `--primary: #faf9f6`; `--secondary: #9a948a`; `--bg-primary: #1c1e24`; `--bg-secondary: #2a2d36`; `--bg-muted` derived slate (e.g. `#232630`); `--text-primary: #faf9f6`; `--text-secondary` lightened taupe from `#9a948a` (e.g. `#b9b3a8`, >=4.5:1); brighter success/error (e.g. `#8fd6a3`, `#f2b8b5`); `--border-default: rgba(250,249,246,0.14)`; `--glass-bg: rgba(42,45,54,0.55)`; `--glass-bg-strong: rgba(42,45,54,0.75)`; `--glass-border: rgba(250,249,246,0.12)`; dark blobs `#2a2d36` + taupe glows.
- shape: `--radius-sm: 10px`, `--radius-md: 18px`, `--radius-lg: 28px`; `--shadow-sm` / `--shadow-md` (low-alpha ink in Light; deeper black alpha in Dark); `--spacing-gap: 1.5rem`; `--z-header: 80`, `--z-dropdown: 100`, `--z-modal: 200` (reserved), `--z-toast: 300` (reserved); `.container` max-width ~1120px; `.glass` recipe (`-webkit-backdrop-filter` + `backdrop-filter: blur(18px) saturate(140%)`, `1px solid var(--glass-border)`, `var(--radius-lg)`, `@supports not (backdrop-filter: blur(1px))` near-solid fallback).
- motion: `--transition-fast: 150ms`, `--transition-normal: 300ms`, `--ease-standard: cubic-bezier(0.22, 1, 0.36, 1)`; Calder discs/bars rotate/drift keyframes staggered 8-20s alternate; slow-drifting radial blobs; `html { scroll-behavior: smooth; }` with `scroll-padding-top`; optional `IntersectionObserver` `.in-view` (content visible without JS); `prefers-reduced-motion: reduce` disables keyframes, minimizes transitions, sets `scroll-behavior: auto`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts via `<link>` with `preconnect`: `--font-display: 'Space Grotesk', sans-serif`, `--font-base: 'Inter', sans-serif`.
- scale: fluid `clamp()` headings; mobile-first `min-width` breakpoints (640px, 1024px); card rows `flex-wrap: wrap` (`flex: 1 1 300px`), zero overflow at 320px.
- icons: Google Material Symbols (Rounded); `font-variation-settings: 'FILL' 1` for filled glyphs (e.g. `star`); `light_mode`/`dark_mode` toggle; rotating `progress_activity` or CSS ring spinner; `check_circle`, `error`, `expand_more`, `format_quote`, `star`, `check`.

## COMPONENT OVERRIDES
- btn: `.btn` (`--radius-md`, `--transition-normal`); `.btn--primary` (solid `--primary` + paired text), `.btn--secondary` (`--glass-bg-strong`, blur, `--glass-border`), `.btn--ghost` (text link), `.btn--danger` (distinct in both themes); `.is-loading` + `aria-busy="true"` fixed-size spinner slot.
- card: `.card` glass on `--bg-secondary`, `--border-default`, `--shadow-sm`; `.card--featured` highlighted pricing tier (elevation, accent border, badge); `.card--skeleton` & `.card--empty` defined in `style.css` (not rendered on static page).
- other: clean custom CSS (no framework, no build step) in native `@layer` blocks (`tokens`, `base`, `layout`, `components`, `utilities`); BEM + `[aria-expanded]`, `[aria-invalid]`, `:focus-visible`, `:disabled`, `.is-loading`, `.in-view`, `.dark`, `.light`; `localStorage` key `mobile-theme`; FAQ `<button class="faq__question">` using `grid-template-rows: 0fr -> 1fr` + rotating `expand_more`; mobile nav glass dropdown at `--z-dropdown` (focus returns to toggle on close).

## SECTIONS
- header: sticky glass bar; wordmark "MOBILE" + small "a balance study" tagline; anchor nav (Features, How It Works, Testimonials, Pricing, FAQ); theme toggle; mobile menu button.
- hero: full-viewport; glass kicker pill, single `<h1>`, supporting paragraph, `.btn--primary` + glass `.btn--secondary`; pure-CSS Calder mobile (`aria-hidden="true"`, `pointer-events: none`): suspended glass discs & thin bars (8-20s staggered rotate/drift) over slow-drifting radial-gradient blobs.
- features: eyebrow, `<h2>`, lede; 3 `.card` items in flex-wrap row; Material Symbol in glass circle, title, description.
- how_it_works: 3 glass step cards joined by thin CSS counterweight beam (horizontal desktop, vertical or hidden mobile); numbered disc, icon, title, description.
- testimonials: 3 glass quote cards: `format_quote`, filled `star` rating (`aria-label="Rated 5 out of 5"`), quote text, CSS initials avatar circle, name + role.
- pricing: 3 thematic tiers (e.g. Drift / Balance / Ensemble); middle `.card--featured` with "Most balanced" badge + elevation; price + billing period; `check`-icon feature list; per-tier `.btn`.
- faq: 5 thematic Q&As (what MOBILE is, balance method, dark mode, pricing, privacy) via `grid-template-rows` accordion.
- cta: wide glass panel; headline, support line, `.input-group` email form (loading -> success/error + `aria-live`), privacy microcopy.
- footer: brand + one-line descriptor; secondary link columns (Explore / Company / Legal, `href="#"` permitted only here); bottom bar with copyright + "Back to top" link.

## DO / DONT
- do: contain/clip decorative layers for 320px width; document `align-items: center` exceptions (`.input-group` `stretch`, mobile vertical step/beam connectors); resolve theme as first action in `script.js`.
- dont: never use pure white (`#ffffff`) or pure black (`#000`); use `#fefefe` only if extra near-white needed; never use `#9a948a` for small body text in Light; do not invent modals or toasts (`--z-modal` / `--z-toast` reserved only); no raster images, inline SVGs, emoji-as-icons, inline `<style>`, or `on*=` handlers.
