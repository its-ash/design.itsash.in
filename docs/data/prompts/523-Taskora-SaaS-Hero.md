# THEME: Taskora SaaS Hero
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Dark, technological, sophisticated 2024-2026 product-led SaaS aesthetic; dark hero contrasted by fixed light-mode dashboard preview (`#F9F9FA`); dark-first default (`<html class="dark">`, `localStorage` key `taskora-theme`; `prefers-color-scheme` must not preempt first-visit dark default, full light theme ships for toggle)
- brand: **Taskora**, task and project-management SaaS; final English copy; `assets/hero-bg.mp4` is the only permitted placeholder

## TOKENS
- light: `--primary:#2563EB`; `--secondary:#1D4ED8`; `--bg-primary:#F9F9FA`; `--bg-secondary:#fefefe`; `--text-primary:#050505`; `--text-secondary:#4B5563`; `--text-success:#16A34A`; `--text-error:#DC2626`; `--border-default:rgba(5,5,5,0.10)`; `--border-error:#DC2626`; `--border-success:#16A34A`; `--glass-bg:rgba(255,255,255,0.65)`; `--glass-border` (never pure `#FFFFFF` page background)
- dark: (default `:root, .dark`) `--primary:#3B82F6`; `--secondary:#2563EB`; `--bg-primary:#050505`; `--bg-secondary:#0C0C0E`; `--text-primary:#FFFFFF`; `--text-secondary:#9CA3AF`; `--text-success:#22C55E`; `--text-error:#EF4444`; `--border-default:rgba(255,255,255,0.12)`; `--border-error:#EF4444`; `--border-success:#22C55E`; `--glass-bg:rgba(255,255,255,0.1)`; `--glass-border`; `--gradient-brand:linear-gradient(135deg,#3B82F6,#2563EB)`; showcase-locked (theme-independent): `--hero-bg:#050505`, `--hero-text:#FFFFFF`, `--dashboard-bg:#F9F9FA`, `--dashboard-text:#111827`
- shape: `--radius-sm:8px`; `--radius-md:12px`; `--radius-lg:20px`; `--radius-pill:999px`; `--shadow-sm`; `--shadow-md`; `--shadow-lg`; `--spacing-gap:1rem`; `--z-nav:900`; `--z-dropdown:1000`; `--z-modal:1100`; `--z-toast:1200`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; vanilla CSS + `IntersectionObserver` (no Framer Motion); `.reveal` (`opacity:0; transform:translateY(24px)`) to `.is-visible`; pure-CSS `nth-child` stagger delays (`0/80/160/240/320ms`); hero entrance: badge -> headline -> subheadline -> CTAs -> mockup; reduced-motion pauses/hides hero video

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` + `preconnect`; `--font-base`: Manrope (400-800) body; `--font-accent`: Instrument Serif (400 italic) single headline accent word; `--font-dashboard`: Inter (400-700) dashboard mockup only
- scale: Hero `<h1>` at `clamp(3rem,8vw,80px)` in Manrope with exactly one `.accent` word in Instrument Serif italic + blue gradient `background-clip:text` (light-enough stops for contrast)
- icons: Google Material Symbols (Rounded) stylesheet ligatures; glyphs: `dark_mode`/`light_mode`, star chip icon, `play_circle`, `trending_up`/`trending_down`, `check`, `menu`/`close`, `mail`, `public`, `rss_feed`, `progress_activity`; no inline SVGs, local icon files, or emoji-as-icons

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`var(--gradient-brand)`, white text >=4.5:1); `.btn--ghost` (`var(--glass-bg)` + border); `.btn--danger` (visually distinct red in both themes); `.btn--lg`; `.btn--icon`; loading shows rotating `progress_activity` without changing dimensions
- card: `.card` (`var(--bg-secondary)`, `var(--border-default)`, `var(--radius-lg)`, `var(--shadow-sm)`); hover `translateY(-2px)`; variants `.card--feature`, `.card--step`, `.card--testimonial`, `.card--pricing`, `.card--pricing--featured` (gradient border, "Most popular" pill, elevated shadow)
- other: Glass pill `.nav` (`var(--glass-bg)`, `backdrop-filter:blur(12px)`, `var(--glass-border)`, `var(--radius-pill)`); `.input-group` email capture with client-side validation + "You're on the list" check feedback; single-open FAQ accordion (`grid-template-rows:0fr->1fr` via `.is-open`, rotating chevron)

## SECTIONS
- header: Fixed centered glass pill navbar: "Taskora" wordmark, anchor links (Features, How it works, Pricing, FAQ), Material theme toggle (`dark_mode`/`light_mode`), primary CTA; mobile collapses to `menu`/`close` drawer at `--z-dropdown`
- hero: Theme-independent dark stage (`--hero-bg:#050505`, `--hero-text:#FFFFFF`): `<video autoplay muted loop playsinline aria-hidden="true" src="assets/hero-bg.mp4">` (`object-fit:cover; opacity:0.5; pointer-events:none`, abstract luminous blue-purple particles/shapes) beneath `linear-gradient(180deg,rgba(0,0,0,0.6),#050505)` with graceful no-video fallback; star-on-brand-gradient pill badge ("Loved by 10,000+ teams"); Manrope `<h1>` with 1 Instrument Serif italic gradient `.accent` word; subheadline + `.btn--primary` ("Start free") & `.btn--ghost` with `play_circle` ("Watch the demo"); below CTAs, pure HTML/CSS fixed light dashboard mockup (`--dashboard-bg:#F9F9FA`, Inter, `--dashboard-text:#111827`, border + `--shadow-lg` for light-mode contrast) featuring browser frame, sidebar (Material icons + labels, hidden on small screens), top bar, 3 KPI cards (`trending_up` green / `trending_down` red + text values), and CSS gradient-bar chart
- features: Exactly 3 `.card--feature` items (e.g., smart task orchestration, real-time collaboration, live insights & reports): Material icon in gradient-tinted chip, `<h3>`, 1-2 sentence copy
- how_it_works: Exactly 3 `.card--step` items with numbered badges (`01`-`03`), Material icons, titles, one-line copy; visually connected on desktop
- testimonials: 3 `.card--testimonial` items: quote, 5-star rating (Material star icons + `aria-label="Rated 5 out of 5"`), CSS gradient initials-avatar circle (no external images), name, role/company
- pricing: 3 `.card--pricing` tiers (Starter $0, Pro ~$12/user/mo, Enterprise custom); middle tier uses `.card--pricing--featured` (gradient border, "Most popular" pill, elevated shadow); name, price, CTA, `check`-icon checklist
- faq: 5 single-open accordion items: free trial, credit card requirement, integrations, security, canceling
- cta: Gradient-bordered panel: `<h2>`, supporting line, `.input-group` email capture, microcopy ("Free 14-day trial; No credit card required")
- footer: Brand block + tagline, 4 link columns (Product, Company, Resources, Legal), generic Material-icon links (`mail`, `public`, `rss_feed`), copyright bar

## DO / DONT
- do: Default first visit to dark mode (`<html class="dark">`) without `prefers-color-scheme` preemption; keep hero dark and dashboard mockup fixed light (`#F9F9FA`) across both themes; keep `.btn--danger` distinct in both themes; use vanilla CSS transitions + `IntersectionObserver` `nth-child` stagger
- dont: Never use pure `#FFFFFF` for light page backgrounds (`#F9F9FA`/`#fefefe` only); never load Tailwind CDN, Framer Motion, React, external images, inline SVGs, or emoji icons; never build modals; never emit lorem ipsum or inline `style`/`script`
