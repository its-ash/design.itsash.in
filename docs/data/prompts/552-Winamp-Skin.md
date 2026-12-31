# THEME: Winamp Skin
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Late-1990s/early-2000s 2.x-era skinnable desktop media player hardware-panel homage; brushed metal & chrome bevel gradients, pixel-precise micro-controls, neon-green LED meters & constant dark LCD readouts, "more-controls-than-space" skeuomorphic density
- brand: original fictional late-90s free desktop media player (e.g., "AMP-99" or "SKINBOX") with era-flavored English copy (ripping CDs, 128 kbps, skins, playlists, spectrum analyzers, "no spyware" humor); **FORBIDDEN**: Winamp branding, logos, or trademarked slogans; pure custom CSS (no Tailwind) + BEM; `localStorage` key `theme`

## TOKENS
- light: "Silver Edition" overrides under `:root[data-theme="light"]` and `@media (prefers-color-scheme: light)` (`:root:not([data-theme="dark"])`): `--color-bg: #c9ced6`; `--color-surface: #dfe3e9`; `--color-surface-2: #eef1f4`; `--color-text: #14161a`; `--color-text-muted: #4a5058`; `--color-primary: #1c8f3b`; `--color-primary-dim: #166b2d`; `--color-accent: #b96f14`; `--text-success: #166b2d`; `--border-success: #1c8f3b`; `--focus-ring: #14161a`; `--brushed-metal: repeating-linear-gradient(180deg, #e9ecf0 0 1px, #d3d8de 1px 2px)`; `--shadow-led: 0 0 6px rgba(28,143,59,.45)`; softened `--shadow-md`/`--shadow-inset`; LCDs keep fixed dark `--lcd-*` tokens; never `#ffffff` (`#fefefe` max if needed)
- dark: canonical default (`:root`): fixed hardware tokens `--led-green: #39ff6a`, `--led-green-dim: #1c8f3b`, `--led-amber: #ffb347`, `--led-red: #ff4d4d`, `--lcd-bg: #05130a`, `--lcd-text: var(--led-green)`, `--lcd-text-dim: var(--led-green-dim)`, `--chrome-hi: #eef1f4`, `--chrome-lo: #14161a`, `--led-meter: linear-gradient(90deg, #1c8f3b 0%, #39ff6a 70%, #ffb347 88%, #ff4d4d 100%)`, `--chrome-gradient: linear-gradient(180deg, var(--chrome-hi) 0%, #9aa1ab 45%, var(--chrome-lo) 51%, #3a3e46 100%)`; theme tokens `--color-bg: #0c0d10`, `--color-surface: #26292e`, `--color-surface-2: #34383f`, `--color-text: #d8dde3`, `--color-text-muted: #8b929c`, `--color-primary: var(--led-green)`, `--color-primary-dim: var(--led-green-dim)`, `--color-accent: var(--led-amber)`, `--brushed-metal: repeating-linear-gradient(180deg, #2d3037 0 1px, #24272c 1px 2px)`, `--border-default: var(--chrome-lo)`, `--focus-ring: var(--led-green)`
- shape: `--radius-sm: 2px`; `--radius-md: 3px`; `--radius-lg: 6px`; `--radius-pill: 999px`; `--shadow-sm: 0 1px 2px rgba(0,0,0,.45)`; `--shadow-md` / `--shadow-panel: inset 0 1px 0 rgba(255,255,255,.15), inset 0 -1px 0 rgba(0,0,0,.6), 0 2px 4px rgba(0,0,0,.5)`; `--shadow-inset: inset 0 2px 3px rgba(0,0,0,.7), inset 0 -1px 0 rgba(255,255,255,.06)`; `--shadow-led: 0 0 6px rgba(57,255,106,.8)`; `--spacing-gap: 10px`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`
- motion: `--transition-fast: 120ms`; `--transition-normal: 240ms`; `--ease-standard: cubic-bezier(0.4,0,0.2,1)`; `prefers-reduced-motion` disables visualizer, marquee (static text fallback), card lifts, spinners

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-base: 'Roboto', sans-serif` (400, 500, 700); `--font-display: 'Silkscreen', monospace` (400, 700) for logo, labels, badges, headings up to `--text-3xl` max (never long copy); `--font-mono: 'Share Tech Mono', monospace` for LCD readouts, timecodes, prices, inputs (replaces source Arial/Tahoma/Fixedsys)
- scale: `--text-xs: .625rem`, `--text-sm: .6875rem`, `--text-base: .75rem`, `--text-lg: .875rem`, `--text-xl: 1rem`, `--text-2xl: 1.25rem`, `--text-3xl: 1.75rem`, `--text-4xl: 2.25rem`, `--text-5xl: 3rem`; paragraph floor `>= --text-lg` (0.875rem); H1 `clamp()`
- icons: Google Material Symbols Outlined (`dark_mode`, `light_mode`, `check`, `error`, `star`, `expand_more`, `play_arrow`, `pause`, etc.); decorative `aria-hidden="true"`, meaningful `role="img"` + `aria-label`

## COMPONENT OVERRIDES
- btn: chrome bevel (`--border-default` + `--shadow-panel`), `--radius-sm` 2px, uppercase micro-type, active `--shadow-inset` + `scale(0.97)`; `.btn--primary` fixed `--led-green` bg + `#0a1c0e` text + `--shadow-led` in BOTH themes; `.btn--chrome` uses `--chrome-gradient` + dark text; `.btn--danger` uses `--led-red` + `#1a0505` text; focus ring 1px dotted `--focus-ring` offset 2px; min 44x44px hit area via padding even on visually compact chrome
- card: `--brushed-metal` over `--color-surface`, 1px `--border-default`, `--shadow-panel`, `--radius-md` 3px, corner "screw" dots via pseudo-elements; hover `translateY(-2px)` + LED border glow; focus-within `--color-primary`
- other: inputs styled as dark LCD readouts (`--lcd-bg`, `--lcd-text`, `--font-mono`, `--shadow-inset`) constant in both themes; `.toast` at `--z-toast` LED-styled (`aria-live`, auto-dismiss + close); omit modal unless needed

## SECTIONS
- header: sticky brushed-metal nav (`--z-dropdown`); chrome badge logo with pixel-font name + tiny LED dot; links (Features, How It Works, Testimonials, Pricing, FAQ); theme toggle; primary "Download" CTA; mobile collapse
- hero: 2-col flex -> col mobile; left: LED badge eyebrow ("NOW PLAYING: v2.0"-style), `--font-display` H1, subcopy, `.btn--primary` "Download Free" + `.btn--chrome` "Browse Skins", trust badges; right: decorative player panel (chrome bezel, LCD marquee scrolling track title, mono timecode, CSS-only LED visualizer bars with `--led-meter` & staggered `animation-delay`, functional play/pause transport toggling `.player--playing` animating meters + timecode with `aria-pressed`)
- features: 3 hardware-module `.card`s with Material icon in chrome square, pixel-font title, `--text-lg` body, LED status strip (pixel-perfect skinning, built-in spectrum analyzer, featherweight footprint)
- how_it_works: 3 steps connected by chrome rails (col mobile); LCD number readout `01` / `02` / `03` (`--font-mono` on `--lcd-bg`), title, copy (install -> drop in skin file -> press play)
- testimonials: 3 chrome-plate `.card`s with era-flavored quotes, 5 `star` icons (`aria-label` "Rated 5 out of 5"), name/handle, chrome initials circle
- pricing: 3 rack-unit `.card`s; middle featured (`--chrome-gradient` faceplate, neon glow border, "MOST POPULAR" LED badge); LCD price readout (`--font-mono` on `--lcd-bg`); `check` feature list; functional CTA simulating loading -> success + toast
- faq: 5-item accordion (`expand_more` 180deg rotation, smooth CSS height transition)
- cta: full-width chrome panel, headline, subcopy, newsletter `.input-group` (LCD email input + `.btn--primary` subscribe)
- footer: brushed-metal bar; 3-4 flex-wrapped link groups (Product, Support, Company, Legal); Material icon chrome social buttons; fictional copyright + year; optional decorative marquee (static under reduced motion); back-to-top button

## DO / DONT
- do: keep LCD readouts dark (`--lcd-bg`/`--lcd-text`) and `.btn--primary` fixed `--led-green` in both themes; express density via pseudo-element corner screws, bevels, tick marks, and LED strips while maintaining 44x44px touch targets and `>= 0.875rem` body text; validate both dark default and Silver Edition light theme
- dont: use any Winamp brand names, logos, or trademarked slogans; use Tailwind CSS, pure `#ffffff`, or inline SVGs
