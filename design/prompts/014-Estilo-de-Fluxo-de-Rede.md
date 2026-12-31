# THEME: Network Flow (Estilo de Fluxo de Rede)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Robust, connected, efficient; 2026+ Ubiquitous Connectivity corporate SaaS aesthetic; dark structural panels paired with crisp light content sections, connectivity blue, glowing cyan/green data packets
- brand: NexaFlow, fictional enterprise network-connectivity platform; translate all Portuguese source labels into polished Corporate SaaS English

## TOKENS
- light: `--primary: #005691` (Connectivity Blue); `--primary-bright: #6EB5E8` (blue accents/links on dark); `--secondary: #FFA500` (Orange: badges/highlights, decorative or dark-surface only); `--accent-cyan: #00FFFF`, `--accent-green: #00FF00` (decorative only: glows, animated packets); `--bg-primary: #FEFEFE` (never `#FFFFFF`); `--bg-secondary: #F4F5F7`; `--text-primary: #333333`; `--text-secondary: #595959`; `--text-success: #0E7A0E`, `--text-error: #C0392B`; `--border-default: #CCCCCC` (borders only, never text); `--border-success: #0E7A0E`; `--border-error: #C0392B`; `--hero-bg: #1E1E1E`, `--hero-text: #F2F2F2` (Hero/CTA/Footer remain dark panels in both modes)
- dark: `@media (prefers-color-scheme: dark)` + `.dark` override (`.light` forces light); `--bg-primary: #141414`; `--bg-secondary: #1F1F1F`; `--text-primary: #F2F2F2`; `--text-secondary: #B3B3B3`; `--border-default: #3A3A3A`; `--hero-bg: #141414`; `--text-success: #00C853`; `--text-error: #FF6B6B`; deeper shadows and prominent neon glows
- shape: `--radius-sm: 4px`; `--radius-md: 8px`; `--radius-lg: 16px`; `--shadow-sm: 0 2px 5px rgba(0,0,0,0.08)`; `--shadow-md: 0 10px 30px rgba(0,86,145,0.15)` (blue-tinted glow); `--spacing-gap: 1.5rem`; `--z-header: 50`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: ease-in-out` (transition specific properties, never `all`); `prefers-reduced-motion: reduce` disables packet travel, pulses, transforms, smooth scroll

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Open Sans', sans-serif` (weights 400, 600, 700, 800)
- scale: h1 `clamp(2rem, ..., 3.5rem)` weight 700-800, `letter-spacing: -0.02em`; body 400, `line-height: 1.6`
- icons: Google Material Symbols (Outlined); glyphs: `hub`, `router`, `dns`, `security`, `cloud_sync`, `monitoring`, `plug_connect`, `alt_route`, `trending_up`, `check_circle`, `verified_user`, `star`, `expand_more`, `menu`, `close`, `dark_mode`, `light_mode`, `mail`, `error`, `progress`, `rss_feed`, `public`

## COMPONENT OVERRIDES
- btn: `.btn--primary`, `.btn--ghost`, `.btn--danger`, `.is-loading`, `.is-disabled`, `.btn--success`, `.btn--error`; `--radius-md`; hover brightness + `--shadow-md` glow; focus-visible `outline: 2px solid var(--primary-bright); outline-offset: 2px`
- card: `.card`, `.card--interactive`, `.card--featured`, `.card--skeleton` (gradient sweep shimmer), `.card--empty`; flex column (`align-items: flex-start`); hover `translateY(-2px)` + cyan/blue icon tile glow; focus-within border `--primary`; flex-wrap grid `flex: 1 1 300px`
- other: verbatim signature classes `.network-diagram-animation` and `.data-flow-effect`; Hero demo modal ("Watch the Network in Action" with enlarged diagram, `rgba(0,0,0,0.6)` blur backdrop); Pricing segmented Monthly/Yearly toggle (`--primary` active, "Save 20%" badge, cross-fade + `aria-live`); hand-authored vanilla CSS + strict BEM

## SECTIONS
- header: sticky (`--z-header`), `--bg-primary`, 1px `--border-default`, `box-shadow: 0 2px 5px rgba(0,0,0,0.08)`; `hub` + "NexaFlow" wordmark; anchor links with animated "data-flow" hover underline; theme toggle; `.btn--primary` "Get Started"; <768px `menu` dropdown (`--z-dropdown`); `scroll-margin-top` on sections
- hero: dark `--hero-bg` with CSS circuit-grid pattern; 2-col flex; left: eyebrow chip ("2026 · Ubiquitous Connectivity"), H1, subhead, pulsing status pill ("All systems operational"), `.btn--primary` "Start Free Trial" + `.btn--ghost` "Watch the Network in Action" (opens modal), 4-tile stat strip (`99.99% uptime SLA`, `~12 ms global latency`, `40+ edge regions`, `SOC 2 Type II`); right: CSS-only `.network-diagram-animation` (circular nodes `hub`/`router`/`dns`/`security`/`cloud_sync`, gradient edges, `.data-flow-effect` packets cycling `--accent-cyan`/`--accent-green`/`--primary-bright`, hover/focus node scale & edge highlight, `aria-hidden="true"`)
- features: light gradient `linear-gradient(to bottom, #F8F8F8, #FEFEFE)` (overridden in dark mode); 3 `.card--interactive` items with glowing icon tile + chip: 1. Global Mesh Connectivity (`hub`, "40+ regions"), 2. Zero-Trust Edge Security (`security`, "SOC 2"), 3. Real-Time Traffic Intelligence (`monitoring`, "~12 ms")
- how_it_works: 3 steps in flex row connected by animated dashed `.data-flow-effect` lines + traveling packet dot (vertical on mobile); glowing `--primary` circles `01`/`02`/`03`: Connect (`plug_connect`), Optimize (`alt_route`), Scale (`trending_up`)
- testimonials: 3 cards: 5 filled `star` icons (`role="img"`, `aria-label="Rated 5 out of 5 stars"`), quote, CSS circle initials avatar (`aria-hidden="true"`), name/role/company, `verified_user` "Verified customer" badge
- pricing: Monthly/Yearly toggle + 3 tiers + yearly footnote: Starter ($49/mo, $39/mo yearly, `.btn--ghost` "Start Free Trial"), Professional ($149/mo, $119/mo yearly, `.card--featured`, "Most Popular" orange chip on dark surface, `--primary` border + glow, `.btn--primary`), Enterprise (Custom, `.btn--ghost` "Contact Sales"); `check_circle` features
- faq: 6 items (security/compliance, deployment time, infra integration, SLA/uptime, migration, support tiers); rotating 180deg `expand_more`, `grid-template-rows: 0fr -> 1fr`, one-open-at-a-time via JS
- cta: dark panel with circuit-grid + blue glow; email `.form-group` + `.btn--primary` "Request Your Network Assessment", blur/submit validation, replaced by confirmation state on success
- footer: dark (`#141414`-family); logo + tagline + status pill; 4 columns (Product: Features, Pricing, Network Status, Changelog; Company: About, Careers, Contact; Resources: Documentation, API Reference, Community; Legal: Privacy, Terms, Security); social row (`mail`, `rss_feed`, `public`); "© 2026 NexaFlow, Inc."

## DO / DONT
- do: implement full dark mode despite source light-only flag; include `.network-diagram-animation` and `.data-flow-effect` verbatim; keep Hero/CTA/Footer dark in both themes; keep `#00FF00`, `#00FFFF`, `#FFA500` decorative or dark-surface only; transition specific properties
- dont: use `#00FF00`, `#00FFFF`, `#FFA500` as text on light backgrounds or `#CCCCCC` as text; use `#FFFFFF` (use `#FEFEFE`); use SVG, images, or emoji-icons; use `transition: all` or `!important`; output Portuguese copy
