# THEME: Network Flow
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Corporate & SaaS network/infrastructure solutions; Robust, Connected, Efficient; Era 2026+ Ubiquitous Connectivity; connectivity-blue accents, dark-grey surfaces, CSS data-flow visualizations, interactive network diagrams, subtle connection glows, modular elements
- brand: network/infrastructure SaaS (uptime SLAs, latency, zero-trust security, edge connectivity, scalability); confident 2026 English copy (zero Portuguese/Spanish)

## TOKENS
- light: `:root` `--primary:#005691` (Connectivity Blue: filled buttons, borders, focus rings), `--primary-accent:#005691` (links/text accents), `--secondary:#FFA500` (Orange: badges/highlights, never small text on light bg), `--bg-primary:#FEFEFE` (never `#FFFFFF`), `--bg-secondary:#F8F8F8`, `--text-primary:#333333` (Dark Grey), `--text-secondary:#595959`, `--text-success:#0A7D0A` (accessible Electric Green for light text), `--text-error:#C62828`, `--border-default:#CCCCCC` (Light Grey), `--border-success:#0A7D0A`, `--border-error:#C62828`, `--accent-cyan:#00FFFF` (data-flow pulses/glows on dark surfaces & effects only), `--accent-green:#00FF00` (Electric Green: status glows, dark success text), `--surface-dark:#1A1A1A` (dark diagram panel in both themes); Hero light bg `linear-gradient(to bottom, #F8F8F8, #FEFEFE)`
- dark: `.dark` + `@media (prefers-color-scheme: dark)` `--primary-accent:#4DA3D9` (lightened Connectivity Blue for AA links), `--bg-primary:#141414`, `--bg-secondary:#212121` (black `#000000` family), `--text-primary:#FEFEFE`, `--text-secondary:#CCCCCC`, `--text-success:#00FF00`, `--text-error:#FF6B6B`, `--border-default:#333333`, `--border-success:#00FF00`, `--border-error:#FF6B6B`, `--shadow-sm:0 2px 5px rgba(0,0,0,0.4)`, `--shadow-md:0 10px 30px rgba(0,0,0,0.55)`; persistence key `networkflow-theme` (<=5-line `<head>` inline bootstrap snippet permitted to apply `.dark` before first paint)
- shape: `--radius-sm:4px`, `--radius-md:8px`, `--radius-lg:16px`; `--shadow-sm:0 2px 5px rgba(0,0,0,0.08)`, `--shadow-md:0 10px 30px rgba(0,0,0,0.14)`; `--spacing-gap:1.5rem`; `--z-dropdown:1000`, `--z-modal:2000`, `--z-toast:3000`
- motion: `--transition-fast:0.15s`, `--transition-normal:0.3s`, `--ease-standard:ease-in-out`; `prefers-reduced-motion: reduce` disables all network-traffic animations, pulses, and glows

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-base:"Open Sans", sans-serif` (weights 400, 600, 700, 800; use 700/800 for headings)
- scale: H1 in 800 weight; robust modular hierarchy
- icons: Google Material Symbols Outlined only (`dark_mode`, `light_mode`, `hub`, `menu`, `close`, `router`, `dns`, `cloud`, `storage`, `security`, `speed`, `cloud_sync`, `cable`, `tune`, `trending_up`, `person`, `star`, `check_circle`, `cancel`, `expand_more`, `progress_activity`, `error`, `mail`, `public`, `rss`); zero inline SVGs/emojis (network diagram built purely in CSS + Material Symbols)

## COMPONENT OVERRIDES
- btn: `.btn` + `.btn--primary` (`#005691` bg + white text in both themes, 7.6:1), `.btn--secondary`, `.btn--ghost`, `.btn--danger`; hover brightness/shadow shift (subtle glow in dark mode); focus ring via `--primary`
- card: `.card` `--bg-secondary`, `1px solid var(--border-default)`, `--radius-md`, `--shadow-sm`; hover `translateY(-2px)` + elevation + glow; `.skeleton` shimmer; `.card--empty`
- other: `.network-diagram-animation` (subtle glow) + `.data-flow-effect` (traveling cyan/green pulses along pseudo-element connector lines); pulsing Electric Green status dot; `.modal` ("Request a demo" dialog); `.toast` (`--z-toast`); `.input-group`; `.accordion`

## SECTIONS
- header: sticky (`border-bottom:1px solid var(--border-default)`, `box-shadow:var(--shadow-sm)`), `hub` logo + wordmark, anchor nav (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, primary CTA; mobile `menu`/`close` collapsible flex-column nav
- hero: light `linear-gradient(to bottom, #F8F8F8, #FEFEFE)`; status pill with pulsing green dot ("All systems operational"), 800-weight H1, subheadline, dual CTAs (`.btn--primary` "Start free trial", `.btn--secondary` "See how it works"), trust strip ("99.99% uptime", "<12 ms latency", "40+ edge locations"); beside copy: CSS-built interactive network diagram on `--surface-dark` panel (both themes) with keyboard-focusable Material Symbol nodes (`hub`, `router`, `dns`, `cloud`, `storage`, `security`), pseudo-element lines, traveling `.data-flow-effect` cyan/green pulses, and focus/hover status tooltip
- features: 3 `.card`s (`speed` Performance, `security` Zero-trust security, `cloud_sync` Cloud integration); hover lift + glow; 3-col -> 1-col mobile
- how_it_works: 3 modular steps: 01 Connect (`cable`), 02 Configure (`tune`), 03 Scale (`trending_up`) joined by connector line with animated flow dots (vertical stack mobile)
- testimonials: 3 cards with quote, `person` avatar in Connectivity-Blue circle, name, role/company, `star` rating
- pricing: 3 tiers (Starter / Growth / Enterprise); featured middle tier has `--secondary` orange "Most popular" badge (dark text on orange), `--primary` border, elevated shadow; `check_circle` / `cancel` (muted) icons; CTAs "Start free", "Get started", "Contact sales" (opens demo modal); `.is-loading` on click
- faq: 5-6 real Q&As (SLAs, data security, migration, contracts, support); `expand_more` chevron accordion
- cta: Connectivity-Blue background with subtle data-flow animation, headline, `.input-group` email capture (loading -> success), plus "or talk to an engineer" link opening demo modal
- footer: brand column (description + pulsing status line), 4 link groups (Product, Company, Resources, Legal), contact/social Material links (`mail`, `public`, `rss`), copyright

## DO / DONT
- do: use Tailwind for layout/spacing/responsive utilities only and map components in `@layer components`; keep filled `#005691` + white text buttons in both themes; allow only <=5-line `<head>` theme bootstrap script
- dont: never use `#FFFFFF` (use `#FEFEFE`), never place `#00FF00`/`#00FFFF`/`#FFA500` as small text on light surfaces; never use SVG for the network diagram; never include Portuguese/Spanish text or external raster images
