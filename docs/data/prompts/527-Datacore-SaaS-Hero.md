# THEME: Datacore SaaS Hero
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 Linear-style dark SaaS; pure black canvas, purple glassmorphism surfaces, generous whitespace, restrained micro-interactions
- brand: Datacore (data infrastructure platform); English only; dark-only (`:root` dark values; Light mode marked "Not Recommended", no toggle required)

## TOKENS
- dark: `:root` (only theme); `--primary: #7b39fc`; `--primary-hover: #6a2ce0`; `--secondary: #2b2344` (navy); `--secondary-hover: #352b54`; `--accent: #f87b52` (orange; pair with dark text for AA); `--bg-primary: #000000`; `--bg-secondary: #2b2344`; `--text-primary: #fefefe`; `--text-secondary: rgba(232,228,245,0.72)`; `--text-success`; `--text-error`; `--border-default: rgba(164,132,215,0.5)`; `--border-error`; `--border-success`; `--glass-bg: rgba(85,80,110,0.4)`; `--glass-border: rgba(164,132,215,0.5)`
- light: none (dark-only; if toggle added voluntarily, persist in `localStorage` with `prefers-color-scheme` fallback)
- shape: `--radius-sm`; `--radius-md`; `--radius-lg`; `--shadow-sm`; `--shadow-md`; `--spacing-gap`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `--z-video: 0`; `--z-overlay: 1`; `--z-content: 2`; `--z-navbar: 100`; `--z-drawer: 200`; `--z-modal: 300`; `--z-toast: 400`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`; `--font-base: 'Manrope'` (body); `--font-heading: 'Inter'` (headings); `--font-button: 'Cabin'` (buttons); `--font-accent: 'Instrument Serif'` (400 italic, single keyword in headlines)
- scale: hero `h1` `clamp(2.75rem, 6.5vw, 4.75rem)` (~76px desktop) in Inter with one keyword in `Instrument Serif` italic
- icons: Google Material Symbols (Outlined or Rounded, `<span class="material-symbols-rounded">`); `command` (white rounded square logo with black glyph), `menu`, `close`, `check`, `expand_more`, `mail`, `public`, `code`, `rss_feed`; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `font-family: var(--font-button)`; `.btn--primary` (`--primary`, hover `--primary-hover`); `.btn--secondary` (`--secondary`, hover `--secondary-hover`, `1px solid var(--glass-border)`); `.btn--ghost`; `.btn--danger` (error-toned, defined in CSS); `.btn--loading` CSS spinner
- card: `.card`, `.card--glass` (`--glass-bg` or `--bg-secondary`, `1px solid var(--glass-border)`, `--radius-lg`, `backdrop-filter: blur(12px)`, `--shadow-sm`); `.card--featured`; hover `translateY(-2px)` + shadow shift
- other: Tailwind CSS or `@layer`/`@apply` mapped to tokens (raw hex like `bg-[#7b39fc]` in HTML forbidden); BEM naming; mobile full-screen `#000` overlay drawer (`--z-drawer`, focus trap, `Esc` close, body scroll lock)

## SECTIONS
- header: sticky (`--z-navbar`); left white rounded square + black `command` icon + "Datacore" wordmark; links (Features, How It Works, Pricing, FAQ), `.btn--primary` "Start for free", mobile `menu` hamburger -> full-screen `#000` drawer with large stacked links, CTA, `close` icon
- hero: layered bottom-to-top: `.hero__video` (Cloudflare Stream HLS `<video muted autoplay loop playsinline aria-hidden="true">`, `hls.js` CDN + Safari native fallback, single `TODO` placeholder `.m3u8` constant, abstract dark data lines/particles, `--z-video: 0`) -> `.hero__overlay` (`rgba(0,0,0,0.6)`, `--z-overlay: 1`) -> `.hero__poster` (JPG `<img>` `alt=""`, `TODO` placeholder, opaque by default, transitions `opacity: 0` on `playing` then hidden on `transitionend`; stays static on error or reduced motion) -> content (`--z-content: 2`); glassmorphism pill badge (`--glass-bg`, `--glass-border`, `backdrop-filter: blur(12px)`) with orange (`--accent`) "New" tag (dark text) + announcement; `h1` with 1 `Instrument Serif` italic word; Manrope subheadline; `.btn--primary` ("Start for free") + `.btn--secondary` ("Book a demo"); optional subtle CSS-only purple radial glow
- features: 3 equal `.card--glass` items; Material icon in glass tile, Inter heading, Manrope copy (real-time data pipelines, global edge sync, built-in observability)
- how_it_works: 3 steps; numbered circles `01`/`02`/`03`, Material icons, titles, copy; desktop connecting line -> mobile stack
- testimonials: 3 `.card`s; quote, CSS purple-gradient initials avatar circle (no external images), name, role/company
- pricing: Starter, Growth, Scale; middle `.card--featured` (purple border, "Most popular" pill, slight desktop elevation, `.btn--primary`; others `.btn--secondary`); price + `check` feature list
- faq: 4-6 items; `<button aria-expanded>` accordion, `expand_more` rotating 180deg, CSS `grid-template-rows` or `max-height` transition
- cta: large glass panel, headline with one `Instrument Serif` italic word, supporting copy, email form (`.btn--loading` -> success via `aria-live`, invalid error border + message)
- footer: dark footer; logo block + tagline, link columns (Product, Company, Resources), Material-icon social/contact links (`mail`, `public`, `code`, `rss_feed`), copyright

## DO / DONT
- do: keep JPG poster opaque over video until `playing` event to prevent black flash; use dark text on `#f87b52` "New" tag; mark only HLS URL and poster path with `TODO`
- dont: put raw hex colors or Tailwind arbitrary hex utilities in HTML; autoplay video under `prefers-reduced-motion`; use external images for testimonial avatars
