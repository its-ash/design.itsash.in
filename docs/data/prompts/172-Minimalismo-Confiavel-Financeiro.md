# THEME: Trustworthy Financial Minimalism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Swiss / International Typographic Minimalism, 2026+ Smart Finance; structured grid alignment, generous negative space, hairline 1px rules, restrained color, data-driven credibility and security
- brand: Fictional English financial consulting firm (e.g., Meridian Capital Advisory); Tailwind CSS Play CDN for layout utilities only (flex, gap, padding, responsive prefixes; never color utilities); fixed kebab-case classes only (`.nav-professional`, `.data-chart-minimal`, `.service-card-clean`, `.btn`, `.btn-primary`, `.btn-secondary`, `.btn-danger`, `.card`, `.pricing-tier`, `.testimonial-card`, `.faq-item`, `.input-group`, `.modal`, `.modal-overlay`, `.toast`, `.theme-toggle`, `.footer-links`); max-width ~72rem container

## TOKENS
- light: default (`:root`); `--bg-primary: #fefefe` (`#ffffff` forbidden); `--bg-secondary: #F0F2F5`; `--bg-inverse: #001F3F`; `--primary: #001F3F` (Azul Marinho navy); `--primary-contrast: #fefefe`; `--secondary: #C0C0C0` (Prata silver); `--accent-gold: #FFD700` (Dourado accent only); `--accent-gold-contrast: #001F3F`; `--text-primary: #001F3F`; `--text-secondary: #56657A`; `--text-inverse: #fefefe`; `--text-success: #15803D` (AA on light; reserve `#2ECC40` for dark/chart fills); `--text-error: #800020` (Borgonha burgundy); `--border-default: #C0C0C0`; `--border-subtle: #E3E6EA`; `--border-success: #15803D`; `--border-error: #800020`; `--shadow-sm: 0 2px 5px rgba(0, 0, 0, 0.05)`; `--shadow-md: 0 8px 24px rgba(0, 31, 63, 0.10)`
- dark: mandatory (`html.dark` + `@media (prefers-color-scheme: dark)` on `html:not(.light)`, overriding light-only source); `--bg-primary: #00101F`; `--bg-secondary: #001F3F`; `--bg-inverse: #F0F2F5`; `--primary: #fefefe`; `--primary-contrast: #001F3F`; `--secondary: #8A97A8`; `--accent-gold: #FFD700`; `--accent-gold-contrast: #00101F`; `--text-primary: #F0F2F5`; `--text-secondary: #A8B4C2`; `--text-inverse: #001F3F`; `--text-success: #2ECC40`; `--text-error: #FF8FA3`; `--border-default: #2E3D4F`; `--border-subtle: #1B2A3A`; `--border-success: #2ECC40`; `--border-error: #FF8FA3`; `--shadow-sm: 0 2px 5px rgba(0, 0, 0, 0.45)`; `--shadow-md: 0 8px 24px rgba(0, 0, 0, 0.55)`
- shape: `--radius-sm: 4px`; `--radius-md: 8px`; `--radius-lg: 16px`; `--spacing-gap: 1.5rem`; `--spacing-section: clamp(4rem, 8vw, 6rem)`; `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`
- motion: `--transition-fast: 150ms ease-in-out`; `--transition-normal: 300ms ease-in-out`; `--ease-standard: ease-in-out`; list explicit transitioned properties (never `transition: all`); data-focus micro-interactions: chart bars grow from 0 height via IntersectionObserver, hero stats count up on view, chart bars show CSS-only data-attribute value chips on hover

## TYPOGRAPHY & ICONS
- fonts: Google Fonts via `<link>` (preconnect): `--font-heading: "Gelasio", Georgia, serif` (metric-compatible replacement for Georgia); `--font-base: "Inter", "Helvetica Neue", Arial, sans-serif`; `--font-mono: "Roboto Mono", "Courier New", monospace`
- scale: `clamp()` fluid type; `--font-heading` for headings and prices; `--font-base` for body (`line-height: 1.6`); `--font-mono` for stats, chart labels, and step numerals
- icons: Google Material Symbols Outlined via `<link>`; glyphs: `account_balance`, `light_mode`, `dark_mode`, `menu`, `close`, `check_circle`, `error`, `star`, `expand_more`, `mail`, `phone`; zero inline SVGs, local files, emoji icons, raster images, or chart libraries

## COMPONENT OVERRIDES
- btn: `--radius-sm`, `--transition-normal`; `.btn-primary` (`--primary` bg, `--primary-contrast` text); `.btn-secondary` (transparent, 1px `--border-default`, `--text-primary`); `.btn-danger` (burgundy-based); spinner or rotating Material Symbol on `.is-loading`; `.is-success`/`.is-error` use `check_circle`/`error`
- card: `.card` on `--bg-primary`, 1px `--border-default`, `--radius-sm`, `--shadow-sm`; hover `--shadow-md` + `translateY(-2px)`; focus-within shifts border to `--primary`
- other: `.modal` (`rgba(0,31,63,0.55)` backdrop, `--z-modal`) hosts consultation booking form (name, email, optional message) with loading -> `check_circle` `--text-success` & error fallback; `.toast` fixed bottom-right (bottom-center mobile, `--z-toast`) for newsletter & modal success; native `<details>`/`<summary>` FAQ

## SECTIONS
- header: `.nav-professional` sticky top bar on `--bg-primary` with hairline bottom border (adds `--shadow-sm` on scroll); serif wordmark + `account_balance`, smooth-scroll anchor links, `.theme-toggle`, primary CTA opening consultation modal; mobile `menu` dropdown at `--z-dropdown`
- hero: 2-col flex -> col; left: eyebrow, serif `h1`, sans subcopy, dual CTAs (primary -> modal, secondary -> Features), 3 `--font-mono` trust stats (e.g., "$2.4B advised", "25 years", "98% retention") with count-up on view; right: `.data-chart-minimal` pure-CSS flex bar chart (% heights, navy bars + 1 gold highlight bar, hairline axis & grid lines, mono labels, CSS hover value chips)
- features: `--bg-secondary` band; 3 `.service-card-clean` cards (e.g., Investment Strategy, Retirement & Wealth Planning, Risk & Tax Optimization) with Material Symbol in bordered tile, serif `h3`, copy, "Learn more" link
- how_it_works: 3 steps (`01`/`02`/`03` in `--font-mono`) linked by hairline rule (horizontal desktop, vertical mobile); Material Symbol, serif title, copy (Discovery -> Strategy Design -> Ongoing Stewardship)
- testimonials: `--bg-secondary` band; 3 `.testimonial-card` with serif quote, gold `star` row (+ accessible rating text), CSS monogram circle (initials, `--primary` bg, `--primary-contrast` text; no photos), name + role
- pricing: 3 `.pricing-tier` cards; middle tier featured with `--accent-gold` "Most Recommended" badge (`--accent-gold-contrast` text), `--shadow-md`, subtle lift/hover; tier name, large serif/mono price, `check_circle` list, CTA opening modal (primary on featured, secondary others)
- faq: `--bg-secondary` band; 5-6 native `<details>`/`<summary>` `.faq-item` (fees, fiduciary standard, minimums, data security, process, cancellation); serif question + rotating 180deg `expand_more` icon, hairline dividers, smooth open transition
- cta: full-bleed `--bg-inverse` band + `--text-inverse`; serif headline, 1 supporting line, single `.btn` (`--primary`/`--primary-contrast` auto-inverts per theme), small print ("No obligation · Confidential")
- footer: `--bg-inverse` band; flex-wrap columns: brand (wordmark, tagline, `mail`/`phone` contact), 3 `.footer-links` groups (Company: About, Team, Careers; Services: anchors; Legal: Privacy, Terms, Disclosures), newsletter `.input-group` (triggers toast); bottom bar: copyright, legal links, Material Symbol social links

## DO / DONT
- do: keep Swiss flush-left alignment, hairline 1px rules, and navy + neutral dominance; use `#FFD700` only on badges with `--accent-gold-contrast`, accent underlines, and featured pricing tier; pair `#15803D` on light and `#2ECC40` on dark/charts
- dont: `#ffffff` anywhere (`#fefefe` only); `#FFD700` or `#2ECC40` as text on light backgrounds; decorative gradients, raster images, SVGs, chart libraries, or mixing BEM with kebab-case classes
