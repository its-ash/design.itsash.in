# THEME: Sentry Purple Debugger
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Dark Tech & Cyber; 2024-2026 developer error monitoring; Dark Purple IDE aesthetic, Lime-Green high-visibility accent, inset tactile button shadows, frosted glass surfaces, dual display fonts, uppercase label system, ambient purple glow
- brand: "Traceback", a fictional Sentry-style developer error-monitoring and debugging SaaS; realistic English developer copy with concrete metrics; no lorem ipsum

## TOKENS
- dark: `:root` default & canonical (`localStorage` key `traceback-theme`, fallback `prefers-color-scheme`, default dark); `--primary: #6a5fc1` (Sentry Purple); `--secondary: #79628c` (Muted Purple button fill, pairs `#ffffff`); `--accent: #c2ef4e` (Lime Green scarce accent); `--accent-ink: #1f1633` (text on lime fills); `--bg-primary: #150f23`; `--bg-secondary: #1f1633`; `--bg-tertiary: #2a1e47`; `--text-primary: #ffffff`; `--text-secondary: #b3a5cc`; `--text-success: #c2ef4e`; `--text-error: #fa7faa` (Pink); `--text-warning: #ffb287` (Coral); `--border-default: rgba(122, 98, 140, 0.35)`; `--border-error: rgba(250, 127, 170, 0.60)`; `--border-success: rgba(194, 239, 78, 0.60)`; `::selection` lime bg + `--accent-ink`; ambient radial glows `rgba(106, 95, 193, 0.18)`; optional faint CSS dot/grid texture <=4% opacity
- light: `[data-theme="light"]` accessible secondary variant; `--bg-primary: #f4f1fa` (never `#ffffff`); `--bg-secondary: #fefefe`; `--bg-tertiary: #ece6f6`; `--text-primary: #1f1633`; `--text-secondary: #5b4b73`; `--text-success: #5f7a1a` (darkened lime); `--text-error: #d94f7e`; `--border-default: rgba(31, 22, 51, 0.15)`; `--shadow-sm: 0 2px 8px rgba(31, 22, 51, 0.08)`; `--shadow-md: 0 8px 24px rgba(31, 22, 51, 0.12)`
- shape: `--radius-sm: 8px` (inputs/chips/badges), `--radius-md: 12px` (cards), `--radius-lg: 13px` (buttons/hero/CTA panels); `--shadow-sm: 0 2px 8px rgba(0, 0, 0, 0.25)`, `--shadow-md: 0 8px 24px rgba(0, 0, 0, 0.35)`; `--shadow-inset: rgba(0, 0, 0, 0.1) 0px 1px 3px 0px inset` (mandatory on all buttons); `--glow-ambient: rgba(22, 15, 36, 0.9) 0px 4px 4px 9px`; `--glow-accent: 0 0 24px rgba(194, 239, 78, 0.30)`; `--spacing-gap: 1.5rem`; `--z-header: 100`, `--z-dropdown: 200`, `--z-modal: 300`, `--z-toast: 400`; `.container` max-width 1200px, padding-inline 1.5rem
- motion: `--transition-fast: 150ms`, `--transition-normal: 300ms`, `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `scroll-padding-top: 88px`; `.reveal-init` JS-gated scroll reveal; reduced-motion collapses transitions/animations

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Rubik', system-ui, sans-serif` (400/500/600/700); `--font-display: 'Space Grotesk', 'Rubik', sans-serif` (500/700); `--font-mono: 'JetBrains Mono', ui-monospace, monospace` (400/500/700)
- scale: body 16px, line-height 1.6; Hero H1 Space Grotesk 700 `clamp(2.75rem, 6.5vw, 5.5rem)` (88px max), line-height 1.05, letter-spacing -0.02em; uppercase label system (`text-transform: uppercase`, `letter-spacing: 0.2px`, Rubik 600 or JetBrains Mono 500) on eyebrows, buttons, nav links, badges, card tags, tier names, footer headings
- icons: Google Material Symbols (Outlined); signatures: `bug_report`, `terminal`, `notifications_active`, `content_copy`, `check`, `format_quote`, `star`, `check_circle`, `remove`, `expand_more`, `dark_mode`/`light_mode`, `menu`, `mail`, `rss_feed`, `public`, `forum`

## COMPONENT OVERRIDES
- btn: `border-radius: var(--radius-lg)`, uppercase Rubik 600 `0.2px` tracking, mandatory `box-shadow: var(--shadow-inset)`; `.btn--primary` (`--accent` fill, `--accent-ink` text, `--glow-accent` hover), `.btn--secondary` (`--secondary` fill, `#ffffff` text), `.btn--ghost` (transparent, 1px `--border-default`), `.btn--danger` (pink/coral); `:focus-visible` `2px solid var(--accent)`
- card: `--bg-secondary`, `1px solid var(--border-default)`, `--radius-md`; hover border brightens toward `--primary`; focus-within border shifts to `--accent`; `.card--glass` (`backdrop-filter: blur(18px) saturate(180%)` + translucent solid fallback)
- other: CSS `@layer` order `tokens, base, layout, components, utilities`; Flexbox only (`flex: 1 1 300px`, no CSS Grid); single-open `.faq__question` using `grid-template-rows: 0fr -> 1fr`; fixed bottom toast (`--z-toast`, 4s auto-dismiss); `.is-scrolled` sticky header class

## SECTIONS
- header: sticky frosted (`backdrop-filter: blur(18px) saturate(180%)`, translucent `--bg-primary`, `--z-header`); lime `bug_report` + Space Grotesk 700 "Traceback"; nav (Features, How It Works, Pricing, FAQ), theme toggle, compact `.btn--primary` "Get started"; mobile dropdown <768px
- hero: 2-col flex; JetBrains Mono uppercase eyebrow `// ERROR MONITORING FOR MODERN TEAMS` (lime slashes); H1 "Catch every crash before your users do." ("every crash" lime); `.btn--primary` "Start tracking free" + `.btn--ghost` "See how it works"; frosted terminal panel (`--bg-primary`, `--border-default`, `--radius-lg`, `--glow-ambient`) with JetBrains Mono stack trace (pink `TypeError`, muted line numbers, lime resolved frame, lime "RESOLVED" pill) + ambient purple glow; frosted mono trust chips ("99.99% uptime", "< 50 ms alert latency", "SOC 2 Type II", "50k+ developers")
- features: 3 `.card`s (`bug_report` Real-time error detection, `terminal` Readable stack traces, `notifications_active` Alerts that respect your sleep); lime icon in frosted chip, Space Grotesk title
- how_it_works: 3 steps with dashed connector line, mono lime `01 / 02 / 03`; 01 Install the SDK with frosted code block (`npm i @traceback/sdk`) + `.btn--ghost` copy button (`content_copy` -> `check` + "Copied" 2s + `aria-live`/toast); 02 Tag every release; 03 Fix before users notice
- testimonials: 3 `.card--glass` quotes; `format_quote`, 5 lime `star`s, quote, CSS gradient-circle initials avatar (purple->pink, purple->lime, coral->pink), name, role, fictional company
- pricing: 3 `.card`s; Developer $0 (`.btn--ghost` "Start free"); Team $29/seat/mo (lime "MOST POPULAR" badge, lime border, `--glow-accent`, slight scale/elevation, `.btn--primary` "Start 14-day trial"); Enterprise Custom (`.btn--secondary` "Contact sales"); `check_circle` included, muted `remove` excluded; "Prices in USD." footnote
- faq: 6 items (frameworks, self-hosting, quota overage, SOC 2/EU residency, migration from Sentry, OSS free tier); single-open accordion
- cta: `--bg-secondary` -> `--bg-primary` gradient, lime/purple ambient glows, `--radius-lg`, `--glow-ambient`; "Ship with confidence.", `.input-group` email + `.btn--primary` "Get started", "Free 14-day trial · No credit card required", ~1.2s loading + toast
- footer: brand + tagline + 4 social links (`mail`, `rss_feed`, `public`, `forum`); 4 columns (Product, Resources, Company, Legal); bottom bar "© 2026 Traceback, Inc." + lime-dot "All systems operational"

## DO / DONT
- do: keep dark mode default/canonical; pair `#c2ef4e` fills with `#1f1633` text and `#79628c` fills with `#ffffff` text; restrict `#c2ef4e` to primary CTA, highlighted keywords, success, check icons, "Most Popular" badge, and focus rings
- dont: use pure `#000000` backgrounds or `#ffffff` light page background; use raw `#c2ef4e` as text on light surfaces; use CSS Grid for layout or inline SVGs/brand-logo SVGs
