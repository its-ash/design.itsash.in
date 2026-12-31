# THEME: Apple Premium Cinematic
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 Apple Premium minimalism; cinematic binary light/dark section rhythm (`#000000` vs `#f5f5f7`), product-as-hero on solid fields, translucent dark-glass navbar, pill CTAs, extreme whitespace, billboard headlines
- brand: Invent a fictional premium product; confident, concise English copy in Apple brand voice; zero lorem ipsum

## TOKENS
- light: `--primary: #0071e3` (Apple Blue, CTAs only); `--secondary: #0066cc` (Link Blue on light fields); `--bg-primary: #f5f5f7`; `--bg-secondary: #fefefe` (never `#ffffff`); `--bg-dark-field: #000000` (constant in both modes); `--bg-elevated-dark: #1d1d1f`; `--bg-footer: #1d1d1f`; `--text-primary: #1d1d1f`; `--text-secondary: #6e6e73`; `--text-on-dark: #f5f5f7`; `--text-on-dark-muted: #86868b`; `--link-on-dark: #2997ff`; `--text-success: #248a3d`; `--text-error: #d70015`; `--border-default: rgba(0,0,0,0.12)`; `--border-success: #248a3d`; `--border-error: #d70015`; `--nav-bg: rgba(0,0,0,0.8)`
- dark: `.dark` on `<html>`, `localStorage('theme')` + `matchMedia('(prefers-color-scheme: dark)')`, `<meta name="color-scheme" content="light dark">`; `--bg-primary: #1d1d1f` (light fields flip to near-black, keeping `#000000` vs `#1d1d1f` rhythm); `--bg-secondary: #2d2d2f`; `--bg-footer: #161617`; `--text-primary: #f5f5f7`; `--text-secondary: #86868b`; `--secondary: #2997ff`; `--border-default: rgba(255,255,255,0.16)`; `--text-success: #30d158`; `--text-error: #ff453a`; `--border-success: #30d158`; `--border-error: #ff453a`; `--shadow-sm: 0 2px 8px rgba(0,0,0,0.4)`; `--shadow-md: 0 12px 32px rgba(0,0,0,0.5)`
- shape: `--radius-sm: 8px` (standard buttons); `--radius-md: 18px` (inputs); `--radius-lg: 28px` (cards, device silhouette); `--radius-pill: 980px` (pill CTAs); `--shadow-sm: 0 2px 8px rgba(0,0,0,0.06)`; `--shadow-md: 0 12px 32px rgba(0,0,0,0.12)`; `--spacing-gap: 1.5rem`; `--space-section: clamp(4.5rem, 10vw, 9rem)` (extreme whitespace); `--container-max: 1200px`; `--z-nav: 900`; `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.25, 0.1, 0.25, 1)`; `prefers-reduced-motion` disables transforms, shimmer, parallax, smooth scrolling

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'SF Pro Display', 'SF Pro Text', 'Inter', 'Helvetica Neue', Arial, sans-serif`; load **Inter** (400/500/600/700) via Google Fonts (`SF Pro` kept first for native Apple rendering, Inter fallback elsewhere)
- scale: Display H1/Final CTA `clamp(2.5rem, 5vw + 1rem, 3.5rem)` (56px top), weight 600, `line-height: 1.07`, `letter-spacing: -0.28px`; H2 `clamp(2rem, 3.5vw + 0.5rem, 3rem)`, weight 600, `line-height: 1.07`, `letter-spacing: -0.28px`; subheads `1.25-1.375rem` muted; body `17px`, `line-height: 1.47`; footer/small `0.8125-0.875rem`
- icons: Google Material Symbols (Outlined); glyphs: `light_mode`, `dark_mode`, `chevron_right`, `menu`, `format_quote`, `check`, `expand_more`

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--primary`, white text, pill `padding: 0.75rem 1.5rem`, `--radius-pill`); `.btn--outline` (transparent pill, 1px `var(--text-on-dark)` border, hover `rgba(255,255,255,0.1)`); `.link-cta` (inline-flex + `chevron_right` nudging on hover, `--link-on-dark` on dark / `--secondary` on light); `.btn-danger` distinct in both modes
- card: `--bg-secondary`, 1px `--border-default`, `--radius-lg`, generous padding; `.pricing-card` on dark uses `--bg-elevated-dark`, 1px `rgba(255,255,255,0.12)` border, `--radius-lg`
- other: `.section--light` (`--bg-primary`, `--text-primary`) and `.section--dark` (`--bg-dark-field`, `--text-on-dark`) with `padding-block: var(--space-section)`; Tailwind CDN or `@layer`/`@apply` custom CSS; BEM only (`nav__link`, `card__title`, `btn--primary`, `pricing-card--featured`, `faq__item`); no modal required

## SECTIONS
- header: fixed 48px `.nav`, `background: var(--nav-bg)`, `backdrop-filter: saturate(180%) blur(20px)` (+ `-webkit-`, solid rgba fallback), `--z-nav`; weight-600 wordmark, centered anchors (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, small pill "Buy" CTA (`--text-on-dark`, hover dim); <768px collapses to `menu` toggle + glass dropdown (`--z-dropdown`, `Esc`/outside-click close, focus management)
- hero: `.section--dark` (`#000000`); centered column; billboard H1 (`--text-on-dark`), muted subhead (`--text-on-dark-muted`, max-width ~46rem), `.btn--primary` pill + `.link-cta` "Learn more"; CSS-composed device silhouette (rounded rect, subtle gradient screen, `--radius-lg`, soft shadow, optional faint radial glow)
- features: `.section--light`; centered H2 + subhead, 3 `.card`s in flex row (`gap: var(--spacing-gap)`), large Material Symbol in `var(--text-primary)`, H3, body, optional "Learn more" link
- how_it_works: `.section--dark`; H2 + 3 steps: oversized `01`/`02`/`03` in `var(--text-on-dark-muted)`, Material Symbol, H3 (`--text-on-dark`), muted copy, optional thin connector (`rgba(255,255,255,0.15)`)
- testimonials: `.section--light`; 3 quote `.card`s: `format_quote`, 1.125-1.25rem blockquote, 2.5rem CSS initials circle (`--bg-dark-field` + light initials), weight-600 name, `--text-secondary` role
- pricing: `.section--dark`; H2 + subhead, 3 `.pricing-card`s with tier name, large price + period, `check` list (`--link-on-dark`), pill CTA; middle `.pricing-card--featured` has small pill "Most Popular" badge (`--primary` bg), elevated border/scale, `.btn--primary` (others `.btn--outline`)
- faq: `.section--light`; centered H2, 5-6 items inside max-width ~46rem using `<details>`/`<summary>` (or ARIA button) + rotating `expand_more` + `grid-template-rows: 0fr -> 1fr`
- cta: `.section--dark`; billboard H2, short subhead, `.btn--primary` pill + `.link-cta`, extreme whitespace
- footer: `--bg-footer`, top border `rgba(255,255,255,0.1)`; newsletter `.input-group` (min-height 44px, `--radius-md`, empty/invalid/success + `aria-live="polite"`); 4 columns (Product, Company, Support, Legal) in `var(--text-on-dark-muted)` hovering to `var(--text-on-dark)`; copyright + legal links

## DO / DONT
- do: reserve `#0071e3` (`--primary`) strictly for CTAs; keep `--bg-dark-field` `#000000` in both modes
- dont: use `#ffffff` bg (use `#fefefe`); use raw inline SVGs, local icon files, or external images; use blue accent on non-CTA feature icons
