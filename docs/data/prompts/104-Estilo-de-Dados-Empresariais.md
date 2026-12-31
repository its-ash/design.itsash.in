# THEME: Enterprise Data Style (Autonomous Database SaaS)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2026+ Data Intelligence corporate & SaaS; robust, secure, structured, autonomous cloud database aesthetic with pure-CSS data visualizations, cloud architecture node diagrams, subtle security glows, pulsing status dots, data-flow animations
- brand: fictional Autonomous Database SaaS (self-driving, self-securing, self-repairing cloud database with AI optimization); realistic English enterprise copy (no lorem ipsum)

## TOKENS
- light: `--primary:#F80000` (Corporate Red); `--primary-deep:#C40000` (small-size red text for WCAG AA); `--secondary:#000080` (Dark Blue); `--bg-primary:#fefefe` (pure `#ffffff` prohibited for backgrounds/surfaces); `--bg-secondary:#F8F8F8`; `--gradient-surface:linear-gradient(to bottom,#F8F8F8,#fefefe)`; `--text-primary:#000080`; `--text-secondary:#666666`; `--text-success:#008000`; `--text-error:#F80000`; `--border-default:#CCCCCC`; `--border-error:#F80000`; `--border-success:#008000`; `--accent-blue-light:#ADD8E6`; `--accent-orange:#FFA500`; `--accent-black:#000000`
- dark: `--bg-primary:#0A0A16`; `--bg-secondary:#12122A`; `--text-primary:#F2F2F7`; `--text-secondary:#A9B4C7`; `--primary:#FF3B3B` (brightened red); `--secondary:#ADD8E6` (light blue replaces `#000080`); `--text-success:#4CAF50`; `--text-error:#FF6B6B`; `--border-default:#2A2A45`; dark-mode equivalent for `--gradient-surface`; deepened shadows
- shape: `--radius-sm:4px`; `--radius-md:8px`; `--radius-lg:16px`; `--shadow-sm:0 2px 5px rgba(0,0,0,0.05)`; `--shadow-md:0 8px 24px rgba(0,0,0,0.12)`; `--spacing-gap:1.5rem`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms ease-in-out`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; `--z-dropdown:1000`; `--z-modal:2000`; `--z-toast:3000`; IntersectionObserver animated counters + scroll-reveal fade/slide-in; disable pulses, data-flow dashes, counters, and reveals under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter'` (400/500/600/700/800, Google Fonts substitute for Helvetica/Arial; no system font as primary); `--font-mono:'Roboto Mono'` or `'JetBrains Mono'` for metrics, status readouts, data labels
- scale: fluid `clamp()` headings/display; primary red button requires bold white text >=16px (WCAG AA large-text contrast)
- icons: Google Material Symbols (Outlined) exclusively (`database` logo, `progress_activity` spinner, star ratings, checks, shields, socials); pure-CSS data visuals only (flexbox node grids, `conic-gradient` gauges, animated bar charts, animated dashed connectors; no SVG, no chart libraries)

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`#F80000` light / `#FF3B3B` dark fill, bold white >=16px text); `.btn--outline`, `.btn--ghost`, `.btn--danger`; `.is-loading` renders `progress_activity` / CSS spinner
- card: `.card` on `--bg-secondary`, `1px solid var(--border-default)`, `--radius-md` (8px), `--shadow-sm`, hover `translateY(-2px)` + `--shadow-md`; `.skeleton` shimmer on hero metrics & testimonials on initial load
- other: `.status-dot` (pulsing green dot inside "All systems operational" pill); `.data-visualization-animation` (Hero pure-CSS growing bars / sweeping `conic-gradient` gauge); `.cloud-architecture` (pure-CSS modular node diagram with animated dashed connectors; `.data-visualization-animation` and `.cloud-architecture` are the only permitted non-BEM class names); subtle green/blue security glow `box-shadow` on security card, shield icons, and Final CTA panel (restrained in light, adapted in dark); Request-a-Demo modal triggered by Enterprise pricing CTA & Final CTA secondary action

## SECTIONS
- header: sticky; `border-bottom:1px solid var(--border-default)`, `box-shadow:var(--shadow-sm)`; Material Symbol `database` + wordmark, smooth-scroll anchor nav (Features, How It Works, Pricing, FAQ) with `scroll-margin-top`, theme toggle, red "Get Started" CTA, mobile hamburger
- hero: `--gradient-surface` bg; `.status-dot` "All systems operational" pill; H1 + autonomous data subheadline; red primary + outline secondary CTAs; IntersectionObserver metric counters (uptime, latency, queries/sec, initial `.skeleton`); `.data-visualization-animation` pure-CSS chart/gauge
- features: 3 cards: Autonomous Performance (AI tuning), Self-Securing (encryption + subtle green/blue security glow), Elastic Scale (replication); Material Symbol icons
- how_it_works: 3 steps (01 Connect -> 02 AI Optimizes -> 03 Monitor & Scale) linked by `.cloud-architecture` modular node diagram (Ingest -> AI Optimize -> Store -> Replicate) with animated dashed connectors (adapts vertically on mobile)
- testimonials: 3 cards with `.skeleton` initial state, quote, Material Symbol stars, initials circle avatar, name, role, company
- pricing: 3 tiers (Standard / Professional with "Most Popular" badge & elevated border/shadow / Enterprise opening Request-a-Demo modal) + monthly/annual toggle updating prices with `aria-live`
- faq: 5-6 items, accessible `<button aria-expanded>` + region + rotating chevron
- cta: `--secondary` panel (`#000080` light; elevated navy surface or differentiated border in dark) with subtle security glow, headline, email capture input group (loading -> check icon + "Subscribed"), secondary Request-a-Demo modal trigger
- footer: brand block, 4 link cols (Product, Company, Resources, Legal) with `#...` anchors, `.status-dot` operational pill, Material Symbol social icons, copyright

## DO / DONT
- do: use `#fefefe` instead of pure `#ffffff` everywhere; use `--primary-deep` (`#C40000`) for small red text in light mode and `#ADD8E6` (`--secondary`) on dark surfaces; build all charts/gauges/diagrams with pure CSS + Material Symbols; keep `.data-visualization-animation` & `.cloud-architecture` alongside BEM everywhere else; include `scroll-margin-top` and `aria-live` on pricing toggle & form validation
- dont: pure `#ffffff` backgrounds/surfaces; small red `#F80000` body text; `#000080` text on dark backgrounds; inline SVGs, local icon files, or chart libraries; non-BEM class names beyond the two permitted component classes
