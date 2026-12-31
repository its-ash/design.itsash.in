# THEME: WARMING STRIPES - 1880->2025
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s contemporary, interactive/animated, numbers-forward Data & Engineering aesthetic built around 1880 to 2025 global warming stripes
- brand: "StripeSignal" climate-data platform (developer API, anomaly alerting, embeddable visualizations); polished engineering-credible English copy; zero raster images (CSS gradients, Material Symbols, initial-letter avatars only)

## TOKENS
- light: default `:root` palette; `--primary:#0d1117`; `--on-primary:#fefefe`; `--secondary:#ff8a5c`; `--on-secondary:#0d1117`; `--bg-primary:#f4f6fa`; `--bg-secondary:#fefefe` (never `#ffffff`); `--text-primary:#0d1117`; `--text-secondary:#5a6577`; `--text-muted:#7a8699`; `--text-success:#1a7f37`; `--text-error:#c62828`; `--border-default:#d8dee9`; `--border-error:#c62828`; `--border-success:#1a7f37`; `--accent-hot:#b2182b`; viz-only stripes tokens: `--stripe-cold:#08306b`, `--stripe-blue:#2166ac`, `--stripe-cool:#4393c3`, `--stripe-pale:#92c5de`, `--stripe-ice:#d1e5f0`, `--stripe-neutral:#f7f7f7`, `--stripe-sand:#fddbc7`, `--stripe-warm:#ff8a5c`, `--stripe-ember:#d6604d`, `--stripe-hot:#b2182b`, `--stripe-deep:#67000d`
- dark: single `html.dark` class override (no duplicate `@media` token blocks; applied via deferred `script.js`, no inline boot script); `--primary:#d8dee9`; `--on-primary:#0d1117`; `--bg-primary:#0d1117`; `--bg-secondary:#161b24`; `--text-primary:#d8dee9`; `--text-secondary:#9aa7bb`; `--text-muted:#7a8699`; `--text-success:#57ab5a`; `--text-error:#f85149`; `--border-default:#2a3240`; `--border-error:#f85149`; `--border-success:#57ab5a`; deeper shadows
- shape: `--radius-sm:8px`; `--radius-md:12px`; `--radius-lg:20px`; `--shadow-sm:0 1px 2px rgba(13,17,23,.06)`; `--shadow-md:0 8px 24px rgba(13,17,23,.10)`; `--spacing-gap:1.5rem`; `--z-header:40`; `--z-dropdown:60`; `--z-modal:80`; `--z-toast:100`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(.4,0,.2,1)`; staggered hero fade-up, stripes `scaleX` reveal (`transform-origin:left`), ~7s hot-end heat pulse, IntersectionObserver `[data-reveal]` -> `.is-visible`, stat count-ups, step connector `scaleX`; disabled under `prefers-reduced-motion` (count-ups render final values immediately; `scroll-behavior` reverts to `auto`)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Space Grotesk` (`--font-display`, headlines), `Inter` (`--font-base`, body), `JetBrains Mono` (`--font-mono`, years, prices, stats, data readouts)
- scale: fluid `clamp()` typography; hero H1 `clamp(2.5rem, 6vw, 4.5rem)`; breakpoints 640px, 768px, 1024px; `min-width:0` on flex children (no overflow >=320px)
- icons: Google Material Symbols (Rounded) ligature font only (`device_thermostat`, `light_mode`, `dark_mode`, `menu`, `progress_activity`, `check`, `format_quote`, `mail`, `rss_feed`, `code`, `public`)

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--secondary` bg, `--on-secondary` text), `.btn--ghost` (transparent, `--border-default`, `--text-primary`), `.btn--ink` (`--primary` bg, `--on-primary` text); `.is-loading` uses `progress_activity` or CSS spinner; `.is-success`/`.is-error` pair icon + text
- card: 1px `--border-default`, `--radius-md`, `--shadow-sm` -> `--shadow-md` on hover; `.card--skeleton` CSS shimmer utility defined (not rendered on first paint; omit empty-state pattern)
- other: vanilla CSS (no Tailwind/frameworks), BEM + `.is-*` state classes; recurring 3px `aria-hidden` stripes-gradient divider under each section heading; `scroll-margin-top` for sticky header; JS may set `el.style.setProperty('--scrub-x', ...)` at runtime for scrubber positioning

## SECTIONS
- header: `device_thermostat` in accent rounded tile + "StripeSignal" wordmark, nav links (Features, How it works, Testimonials, Pricing, FAQ), `light_mode`/`dark_mode` theme toggle (`aria-pressed`, `aria-label` "Switch to dark theme"/"Switch to light theme"), "Get started" `.btn--primary`; `.is-scrolled` adds border + shadow; mobile `menu` button (`aria-expanded`, `aria-controls`) opens flex-column drawer closing on Esc and link click
- hero: mono eyebrow "CLIMATE DATA PLATFORM"; H1 "145 years of warming, engineered into your stack."; subhead; CTAs "Start free, no card required" (`.btn--primary`) + "Read the docs" (`.btn--ghost`); 3 mono stat chips with count-up ("+1.29 C 2024 anomaly vs 1951-80", "146 yrs continuous record", "99.99% API uptime"); staggered fade-up; full-width Warming-Stripes Scrubber below copy
- extra: Warming-Stripes Scrubber (`clamp(120px, 22vh, 200px)` tall): `linear-gradient(90deg, ...)` from `--stripe-*` with >=25 stops (0-30% blues, 45-60% neutral plateau, 60-100% warming with hottest in final 15%); `role="slider"`, `tabindex="0"`, `aria-label="Scrub the global temperature record, 1880 to 2025"`, `aria-valuemin="1880"`, `aria-valuemax="2025"`, dynamic `aria-valuenow`/`aria-valuetext` (e.g., "1998 anomaly +0.61 C"); pointer move/drag + `ArrowLeft/Right` (+/-1 yr), `PageUp/PageDown` (+/-10 yr), `Home/End`; 2px marker + `aria-hidden` mono readout positioned via `--scrub-x` on hover/focus (`cursor:ew-resize`) backed by annual anomaly array (1880-2025) in `script.js`
- features: 1->3 col grid; Material icon in accent-tinted tile, title, copy, "Learn more ->" link (`:focus-within` highlight); topics: (1) "One API for 146 years of data" (HadCRUT5/ERA5/NOAA, REST + streaming), (2) "Anomaly alerts before the headlines" (ML baselines, webhooks/Slack), (3) "Embeddable stripes & charts"
- how_it_works: 3 steps (flex row->col); mono numerals 01/02/03, icon, title, copy: Connect (API key + SDKs) -> Model (queries + anomaly baselines) -> Ship (embeds, webhooks, exports); pseudo-element connector line animates `scaleX` on viewport entry
- testimonials: 3 cards with `format_quote` icon, quote, initial-letter avatar circle on stripes-scale gradient, plausible data/climate engineering name + role
- pricing: Monthly / Annual (-20%) toggle button (`aria-pressed`), `aria-live="polite"` price fade; Researcher $0 (`Start free` ghost), Team $49/mo ($39/mo annual, "Most popular" accent badge, accent border, `--shadow-md`, `Start 14-day trial` primary), Enterprise "Custom" (`Contact sales` ghost); Material `check` lists
- faq: 6 items (sources & baselines, update cadence, rate limits, commercial viz licensing, exports/on-prem, cancellation); `<button aria-expanded aria-controls>` + `role="region"` panel animated via `grid-template-rows:0fr -> 1fr`, 180deg chevron rotation, item 1 open by default; collapsed panels hidden only under `html.js` so content stays readable without JS
- cta: full-width `linear-gradient(120deg, #ff8a5c, #b2182b)` band framing a dark `--radius-lg` `#0d1117` panel with light text; H2 "Put the planet's timeline in your product."; `.input-group` email capture (validate blur/submit, `.is-loading` ~1.2s -> `.is-success` replaces form with icon + text confirmation)
- footer: dark surface (`#0d1117` in light mode, raised dark surface in dark mode) with light text; brand blurb, 3 link columns (Product, Resources, Company), legal row (© 2025 StripeSignal, Privacy, Terms, Status), Material icons (`mail`, `rss_feed`, `code`, `public`), decorative `aria-hidden` mini-stripes bar

## DO / DONT
- do: keep page fully readable and navigable with JavaScript disabled; enforce >=4.5:1 contrast in both themes
- dont: use `#ff8a5c` (`--secondary`) for small text on light backgrounds; add modals, popups, cookie banners, raster images, inline SVGs, emoji-as-icons, or inline boot `<script>` tags
