# THEME: SALT & EMBER - Braised Short Ribs
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Contemporary editorial culinary landing page ("low heat, long hours, deep flavor"); keywords: editorial, recipe, scroll, animated, glass, translucent, gradient, blur, grid-layout; oversized serif display type, numbered editorial section labels (e.g. "01 - The Cut"), asymmetric CSS Grids, warm glass panels over ember glows
- brand: SALT & EMBER (fictional editorial culinary brand); English copy in a warm culinary voice; zero lorem ipsum

## TOKENS
- light: default on first visit when no OS preference; `--bg-primary: #f2e8d8` (cream base; never `#ffffff`, `#fefefe` only if near-white needed); `--bg-secondary: #e6d9c3`; `--primary: #d9622b` (ember); `--secondary: #f0a35e` (amber); `--text-primary: #1c1712`; `--text-secondary`: ~72% mix of `#26201a` via `color-mix(in srgb, ...)`; deep surface `#26201a`; `--gradient-ember: linear-gradient(135deg, #d9622b, #f0a35e)`; `--text-on-accent: #1c1712` (mandatory on ember/amber fills in both themes); `--text-success: #2e6b4f`; `--text-error: #b3261e`; warm-tinted shadows e.g. `rgba(28,23,18,0.08)`
- dark: `.dark` on `<html>` + `@media (prefers-color-scheme: dark)` scoped to `:root:not(.light)`; `localStorage` key `salt-ember-theme`; `--bg-primary: #1c1712`; `--bg-secondary: #26201a`; `--text-primary: #f2e8d8`; `--text-secondary`: muted `#e6d9c3`; `#3a3128`-family borders; ember accents brightened if needed for AA; AA-compliant dark success/error, glass, and neumorphic shadow tokens
- shape: `--radius-sm: 8px`; `--radius-md: 16px`; `--radius-lg: 28px`; `--spacing-gap: 1.5rem`; `--blur-strength` for glass `backdrop-filter` + `-webkit-backdrop-filter` with `--glass-bg` and `--glass-border`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; 6-8s ambient hero pulse; `IntersectionObserver` `.is-visible` scroll reveal gated under `html.js` (reduced-motion guarded)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` + `preconnect`; `Fraunces` (variable serif) -> `--font-display` (headlines, section titles, prices); `Inter` -> `--font-base` (body, UI)
- scale: fluid `clamp()` scale with oversized editorial display headlines
- icons: `Material Symbols Rounded` via Google Fonts (`font-variation-settings`); glyphs: `dark_mode`, `light_mode`, `format_quote`, `star`, `check`, `expand_more`, `progress_activity`, `check_circle`, `error`, `close`

## COMPONENT OVERRIDES
- btn: `.btn--primary` uses `--gradient-ember` with `--text-on-accent` (`#1c1712`); `.btn--secondary` glass/ghost; `.btn--danger` deep-red fill clearly distinct in both themes
- card: `.card--glass` with `--glass-bg`, `--glass-border` hairline, `--radius-lg`, `--shadow-md`; `.card--featured` elevated with "Most Loved" icon+text badge
- other: neumorphic dual shadows (light + dark) on feature icon tiles, step markers, and pricing pills; low-alpha `#d9622b`/`#f0a35e` radial glows, per-section warm washes, `blur()`/`saturate()`/`sepia()` decorative orbs; standalone CSS organized in `@layer` (`reset -> tokens -> base -> components -> utilities`); zero image files (CSS-only visuals); pricing "Select" buttons pass `data-plan` into modal

## SECTIONS
- header: sticky glass blur; "SALT & EMBER" wordmark; anchor nav (Features, Method, Table Talk, Pricing, FAQ); `dark_mode`/`light_mode` toggle; "Reserve a Box" CTA; collapsible mobile menu
- hero: asymmetric CSS Grid split; display headline, editorial subcopy, dual CTAs ("Get the Recipe" -> pricing anchor, "Watch the Braise" -> method anchor) beside CSS-composed braising-pot artwork (`aspect-ratio` container, layered glass, ember glow, steam wisps, floating glass stat chips: "6 hrs low & slow", "Feeds 4")
- features: 3 glass cards on `repeat(auto-fit, minmax(260px, 1fr))` ("The Cut", "The Braise", "The Rest") with neumorphic icon tile, title, editorial copy
- how_it_works: 3 numbered steps (`01`, `02`, `03`) joined by an ember gradient connector line (vertical on mobile)
- testimonials: 3 quote cards with `format_quote`, quote, name + role, five `star` icons + sr-only "Rated 5 out of 5"
- pricing: 3 tiers ("The Cut - $18 · feeds 2", "The Braise - $34 · feeds 4" as `.card--featured` with "Most Loved" badge, "The Feast - $68 · feeds 6-8"); Fraunces prices, `check` feature lists, "Select" buttons opening modal
- faq: accessible accordion with 5-6 culinary Q&As and rotating `expand_more`
- cta: full-width glass panel over ember gradient containing newsletter email form
- footer: deep `#26201a` band; brand + tagline, 3 link columns (Recipe Journal, Company, Support), text-chip social links, legal line, back-to-top link

## DO / DONT
- do: default to Light mode on first visit when no system preference is set; compose every visual with CSS gradients, blur, glass layers, and Material Symbols; pair `#1c1712` text on all ember/amber fills
- dont: use `#ffffff` backgrounds; use `#f0a35e` for body text on cream; use image files, inline SVGs, emoji icons, or inline CSS/script anti-FOUC blocks
