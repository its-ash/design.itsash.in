# THEME: MONOLITH - System Status
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: calm, precise, 2020s-contemporary data-visualization & uptime observability aesthetic; monolithic translucent glass slabs (`backdrop-filter`) over soft neumorphic gray canvas, blurred gradient orbs, fine 48px grid pattern, 3D hero tilt, scroll parallax; "operational green" reserved strictly for status semantics
- brand: "MONOLITH", fictional system status / uptime observability platform; realistic metrics (e.g. 99.98% uptime, 40+ regions, `<50ms` check interval), English/ASCII only, zero image assets (CSS-only data viz)

## TOKENS
- light: default presentation; `--primary:#1c1e24` (monolith ink); `--secondary:#2e7d32` (operational green, accents/focus rings); `--bg-primary:#e9eaec` (canvas, never `#ffffff`); `--bg-secondary:#fefefe` (elevated surface, never `#ffffff`); `--bg-glass:rgba(254, 254, 254, 0.55)`; `--text-primary:#1c1e24`; `--text-secondary:#4a4f5a` (derived dark slate; raw `#8a8f9a` FAILS AA as text, borders/grid lines/ornaments only); `--text-success:#256b2a` (AA-safe darkened green); `--text-error:#b3261e` (harmonized derived error); `--border-default:rgba(138, 143, 154, 0.35)`; `--border-success:#2e7d32`; `--border-error:#b3261e`; mint tints `#e4f0e4` / `#bcd9bc`
- dark: mandatory under `.dark` & `@media (prefers-color-scheme: dark)` (`localStorage` key `monolith-theme`); `--primary:#e9eaec`; `--secondary:#66bb6a`; `--bg-primary:#1c1e24`; `--bg-secondary:#23262e`; `--bg-glass:rgba(35,38,46,0.55)`; `--text-primary:#e9eaec`; `--text-secondary:#a9aeb8`; `--text-success:#8fd696`; `--text-error:#f2b8b5`; `--border-default:rgba(233,234,236,0.14)`; `--border-success:#7fd486`; `--border-error:#f2b8b5`; mint tints shift to `rgba(102,187,106,0.12)`; softened neumorphic shadows (`rgba(0,0,0,0.45)` / `rgba(255,255,255,0.04)`)
- shape: `--radius-sm:8px`; `--radius-md:14px`; `--radius-lg:24px`; `--shadow-sm:5px 5px 12px rgba(28,30,36,0.10), -5px -5px 12px rgba(255,255,255,0.85)`; `--shadow-md:10px 10px 24px rgba(28,30,36,0.14), -10px -10px 24px rgba(255,255,255,0.80)`; `--blur-glass:16px`; `--spacing-gap:1.5rem`; `--z-dropdown:1000`; `--z-modal:2000`; `--z-toast:3000`; container `~1200px`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; `requestAnimationFrame` scroll parallax + `perspective(1200px) rotateX(8deg) rotateY(-6deg)` tilt flattening on hover; pulsing status ripple, draw-in sparklines, count-up numerals, `16px` `translateY` `.is-visible` reveals; disabled/minimized under `@media (prefers-reduced-motion: reduce)`

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Space Grotesk', sans-serif` (headings, numerals); `--font-base:'Inter', sans-serif` (body)
- scale: fluid `clamp()` sizing; breakpoints 768px & 480px; slate letter-spaced eyebrow on section heads
- icons: Google Material Symbols Outlined (`font-variation-settings` for weight/fill); sun/moon toggle, `format_quote`, check, chevron, `close`

## COMPONENT OVERRIDES
- btn: `.btn` (`--radius-sm`, weight 600, min 44x44px, active `scale(0.97)`); `.btn-primary` (`background:var(--primary); color:var(--bg-secondary)` auto-inverts cleanly); `.btn-success`; `.btn-ghost`; `.btn-danger` (distinct in both themes); `:focus-visible` `outline:2px solid var(--secondary); outline-offset:2px`; `.is-loading`, `.is-success`, `.is-error`
- card: `.card--glass` (`--bg-glass`, `backdrop-filter:blur(var(--blur-glass))` + `-webkit-`, `@supports` solid `--bg-secondary` fallback, `1px` `--border-default`, `--radius-lg`, `--shadow-sm`); hover `translateY(-2px)` + `--shadow-md`; `:focus-within` `--secondary` border; `.skeleton` shimmer resolving on load; `.card--empty` (neumorphic circle + Material icon + "No incidents in the last 90 days")
- other: CSS Grid macro layout (`repeat(auto-fit, minmax(...))`) + Flexbox component internals (`align-items:center` default, `stretch` justified); Tailwind `@layer`/`@apply` or custom CSS using variables only; consistent BEM; CSS-only data viz (`div`s, gradients, `clip-path`, `conic-gradient` mask, `box-shadow` - zero SVG/canvas/chart libs): `.status-pill` (pulsing green ripple + "All Systems Operational"), `.uptime-grid` (90 day bars with `title` + `aria-label` e.g. "Day 42: degraded - 99.2% uptime"), `.sparkline`/`.metric-tile`, `.gauge`; modal spec (backdrop `rgba(28,30,36,0.5)` + `blur(4px)`, `0.96` scale open, `--z-modal`) if used

## SECTIONS
- header: fixed `.nav` (`--bg-glass`, `backdrop-filter`, hairline bottom border, `--z-dropdown`); left "MONOLITH" Space Grotesk wordmark + mini status dot; center smooth-scroll anchor links (`scroll-margin-top`); right sun/moon toggle + compact primary CTA; mobile hamburger slide-down glass panel
- hero: 2-column grid (`~55/45` -> 1 col) over 48px radially masked `1px` `--border-default` grid + blurred mint/green orbs; left: eyebrow, Space Grotesk `h1`, subcopy, `.btn-primary` "Start monitoring" + `.btn-ghost` "View live demo", 3 count-up trust metrics; right: tilted 3D glass monolith dashboard (`perspective(1200px) rotateX(8deg) rotateY(-6deg)`) with `.status-pill`, uptime metric tile + sparkline, 90-bar `.uptime-grid`, region status dots, `.card--empty` row, caption; skeletons resolve on load
- features: section head (slate eyebrow, `h2`, subcopy) + 3 `.card--glass` items with Material icon + micro-viz: (1) Real-time monitoring (pulse dot + latency sparkline), (2) Incident timelines (CSS timeline viz), (3) SLA analytics (`.gauge` conic-gradient ring)
- how_it_works: 01/02/03 Space Grotesk numerals with gradient connector line (horizontal desktop, vertical mobile), Material icons (connect endpoints -> watch & alert -> review analytics)
- testimonials: 3 glass quote cards with `format_quote` (`aria-hidden`), neumorphic monogram initials circles, quote, name, role, company
- pricing: Monthly/Annual (`-20%` note) segmented toggle (`aria-pressed`, `aria-live="polite"`); 3 `.card--glass` tiers; middle elevated (green accent border, `--shadow-md`, desktop slight scale, "Most popular" pill, `.btn-primary` vs `.btn-ghost`); `check` icon feature lists
- faq: 5-6 `.faq-item` single-open accordion items (`grid-template-rows: 0fr -> 1fr`, 180deg chevron, `<noscript>`/default-readable fallback) on scope, alert channels, uptime calc, retention, self-hosting, SLA reporting
- cta: full-width glass slab over mint/green gradient; headline, subcopy, email `.input-group` + `.btn-primary`, privacy microcopy, small `.status-pill`
- footer: 4-col grid (brand + mini `.status-pill`, Product, Resources, Company); bottom bar (© year, Privacy/Terms/Status/Security, labeled Material social icons)

## DO / DONT
- do: preserve visible borders & labels on embossed neumorphic elements; include text+icon/`title`/`aria-label` on `.uptime-grid` bars; disable parallax & animations under reduced motion
- dont: use `#8a8f9a` for light-mode text, `#ffffff`, inline `<script>`/`<style>`, SVG/canvas/chart libraries, or color-only status indicators
