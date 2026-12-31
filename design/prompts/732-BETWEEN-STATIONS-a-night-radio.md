# THEME: BETWEEN STATIONS - a night radio
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s contemporary audio/music; "warm paper lit by a radio dial" (light default) and "room after lights-out" (mandatory dark); candlelit cream, deep brown ink, amber tuner accent, full-page FM static film-grain overlay; keywords: noise, radio, tuner, audio, music, gradient, glow, neumorphism.
- brand: BETWEEN STATIONS, night-radio streaming service (hand-tuned music, warm static, low-voiced hosts for small-hours listeners); English copy only; `localStorage` key `bstations-theme`.

## TOKENS
- light: `--bg-primary: #f4ead9` (never `#ffffff`; `#fefefe` max); `--bg-secondary: #ece0c9`; `--primary: #5a3f26`; `--secondary: #4a3320`; `--accent-glow: #c9884a`; `--text-primary: #17120c`; `--text-secondary: #5a3f26`; `--text-on-primary: #f4ead9`; `--text-success: #2e6b4f`; `--text-error: #a63d2f`; `--border-default: rgba(90, 63, 38, 0.28)`; `--border-success: rgba(46, 107, 79, 0.55)`; `--border-error: rgba(166, 61, 47, 0.55)`; `--nm-out: 8px 8px 18px rgba(14,10,7,.18), -8px -8px 18px rgba(254,254,254,.85)`; `--nm-in: inset 6px 6px 12px rgba(14,10,7,.16), inset -6px -6px 12px rgba(254,254,254,.70)`; `--glow-sm: 0 0 12px rgba(201,136,74,.35)`; `--glow-md: 0 0 28px rgba(201,136,74,.50)`; `--gradient-warm: linear-gradient(135deg, #5a3f26, #2c1e10)`; `--gradient-glow: linear-gradient(135deg, #c9884a, #5a3f26)`; `--grain-opacity: 0.05`. Source palette family: `#17120c`, `#0e0a07`, `#5a3f26`, `#4a3320`, `#3a2917`, `#2c1e10`.
- dark: `.dark` + `@media (prefers-color-scheme: dark)` + `.light` override class; `--bg-primary: #0e0a07`; `--bg-secondary: #17120c`; `--primary: #c9884a`; `--secondary: #8a6a45`; `--text-primary: #f4ead9`; `--text-secondary: #b39872`; `--text-on-primary: #17120c`; `--text-success: #6fbf8f`; `--text-error: #e08a7a`; `--border-default: rgba(201,136,74,.28)`; `--nm-out: 8px 8px 18px rgba(0,0,0,.60), -8px -8px 18px rgba(90,63,38,.14)`; `--nm-in: inset 6px 6px 12px rgba(0,0,0,.65), inset -6px -6px 12px rgba(90,63,38,.12)`; `--gradient-warm: linear-gradient(135deg, #2c1e10, #17120c)`; `--grain-opacity: 0.08`; stronger glow.
- shape: `--radius-sm: 8px`; `--radius-md: 14px`; `--radius-lg: 24px`; `--shadow-sm: 0 1px 3px rgba(14,10,7,.14)`; `--shadow-md: 0 6px 18px rgba(14,10,7,.18)`; `--spacing-gap: clamp(1.25rem, 3vw, 2.5rem)`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `--z-grain: 60`; `--z-dropdown: 100`; `--z-modal: 1000`; `--z-toast: 1100`.

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Fraunces', serif` (500-700 + italic); `--font-base: 'Inter', sans-serif` (400-600); `--font-mono: 'Space Mono', monospace` (400/700, frequencies/timestamps/readouts).
- scale: fluid `clamp()` headings, section padding, and container widths.
- icons: Google Material Symbols Rounded with `font-variation-settings` (FILL/WGHT) (`graphic_eq`, `light_mode`/`dark_mode`, `play_arrow`, `tune`, `noise_aware`, `bedtime`, `star`, `check`, `close`, `progress_activity`, `sensor_busy`, `rss_feed`, `podcasts`, `mail`, `public`); SVG allowed ONLY as `feTurbulence` data-URI `background-image` in `style.css` for grain texture, never `<svg>` in HTML.

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--gradient-warm` / `--primary`, `--text-on-primary`), `.btn--ghost` (neumorphic raised + `--border-default`), `.btn--danger` (error-tinted surface/border in both themes); hover `--glow-sm`; focus `--accent-glow` ring; `.is-loading` swaps label for rotating `progress_activity` or CSS ring; `.btn--success`/`.btn--error`.
- card: `--bg-secondary` on `--bg-primary`, `--border-default`, `--radius-lg`, `--nm-out`; hover `translateY(-2px)` + glow/shadow shift; `.card--skeleton` shimmer; `.card--empty` (`sensor_busy` + guidance + action).
- other: hand-authored CSS organized in `@layer` (`tokens`, `base`, `components`, `utilities`) with BEM; global `body::after` fixed film-grain overlay (`pointer-events: none`, `--z-grain`, `--grain-opacity`); `~800ms` simulated async submit on CTA form; native `<details>`/`<summary>` FAQ accordions with rotating chevron; no modal requested (prohibit native `alert`/`confirm`/`prompt`).

## SECTIONS
- header: sticky `--bg-primary` + hairline `--border-default` bottom; Fraunces "BETWEEN STATIONS" + `graphic_eq` icon; anchors (Frequencies, How It Works, Pricing, FAQ); `light_mode`/`dark_mode` toggle; `.btn--primary` "Listen Now"; mobile `menu` button (`--z-dropdown`).
- hero: 2-col flex (copy left, tuner card right, stacked mobile) over soft radial `--gradient-glow` wash; Fraunces `h1` ("For the hours nobody claims."); `.btn--primary` "Tune in free" (`play_arrow`) + `.btn--ghost` "Browse frequencies"; Space Mono strip `87.7 NIGHT DRIVE · 91.3 STATIC GARDEN · 98.1 LAST CALL · 104.1 FIRST LIGHT`; pure-CSS neumorphic tuner card (`--nm-out`, `--radius-lg`) with inset dial well (`--nm-in`) + `repeating-linear-gradient` tick marks + mono MHz labels, glowing amber needle (`--glow-md`, slow idle-drift keyframe), 5-7 staggered `scaleY` waveform bars, ON AIR chip (pulsing dot + visible text + sr-only "Live now").
- features: 3 `.card`s in wrapping flex row (`<800px` stack): raised neumorphic icon chips (`tune`, `noise_aware`, `bedtime`), H3 + 1-2 sentences (hand-tuned hosts, warm static bed, drift-off sleep timer).
- how_it_works: 3-step horizontal stepper -> column on mobile; neumorphic circular dial markers with mono `01`/`02`/`03` connected by thin `--gradient-glow` signal line.
- testimonials: 3 quote cards (night-shift ER nurse, long-haul driver, dawn novelist): 5 Material `star` icons + sr-only rating, Fraunces italic quote, attribution.
- pricing: 3 tiers: Static (Free: 1 frequency, 30m timer), Signal ($6/mo, `.card--featured`: layered `background-clip` gradient border, `--glow-md` halo, "MOST TUNED-IN" badge, slight scale, `.btn--primary`), Shortwave ($60/yr: archive + lossless); Material `check` vs muted `close` icons.
- faq: 5 `<details>`/`<summary>` items (free tier, 3 AM programming, downloads, drift-off timer, supported devices).
- cta: full-width `--gradient-warm` + glow radial + grain overlay; Fraunces `h2` ("The night is long. Stay tuned."); `.input-group` email form -> loading -> "You're on the frequency" + `check` in `aria-live`.
- footer: wordmark + tagline; wrapping link groups (Frequencies/Schedule/Archive; About/Hosts/Careers/Press; Help/Privacy/Terms/Cookies); Material Symbol social row (`rss_feed`, `podcasts`, `mail`, `public`); dynamic JS copyright year.

## DO / DONT
- do: derive all non-status tints/glows/gradients from the warm brown/amber palette; animate only `transform` and `opacity`; disable needle drift, waveform bars, shimmer, and pulses under reduced motion.
- dont: introduce outside hues (except success/error), use `#ffffff`, put `<svg>` in HTML, or use `z-index` values outside `60 < 100 < 1000 < 1100`.
