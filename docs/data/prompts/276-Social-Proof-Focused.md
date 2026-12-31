# THEME: Social Proof-Focused
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s modern Corporate & SaaS; clean, generous whitespace, soft elevation, rounded geometry, credibility-first; persuasion anchored in testimonials, client logos, ratings, metrics, case studies, trust badges
- brand: one plausible invented B2B SaaS analytics/operations platform; realistic specific English SaaS copy (names, roles, companies, numbers); no external photos (styled text wordmark logos, CSS initial avatars)

## TOKENS
- light: `--primary: #2563eb` (trust blue); `--secondary` (badge/achievement accent); `--bg-primary: #f6f8fb` (never `#ffffff`); `--bg-secondary: #fefefe`; `--bg-muted` (light grey strip behind logo grid); `--text-primary`, `--text-secondary`, `--text-success: #15803d` (metrics, checkmarks, "after" states), `--text-error`, `--border-default`, `--border-error`, `--border-success`, `--focus-ring`, `--star-color` (legible amber)
- dark: `--primary: #60a5fa`, `--text-success: #4ade80`, `--bg-primary: #0b1220`, `--bg-secondary: #131c2e`, plus matching dark `--bg-muted`, text, border, `--star-color`, `--focus-ring` (>=4.5:1 text contrast); `localStorage` key `"theme"`
- shape: `--radius-sm`, `--radius-md`, `--radius-lg` (rounded card geometry), `--shadow-sm`, `--shadow-md`, `--spacing-gap`, `--z-header`, `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; carousel `translateX` (`--transition-normal`), staggered logo grid fade-in (IntersectionObserver + CSS transition delays), count-up (~1.5-2s ease-out), section scroll-reveal; reduced motion disables autoplay, count-ups (instant final values), transforms, reveals

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Inter', sans-serif`; `--font-heading: 'Plus Jakarta Sans', sans-serif` (or similar display font)
- scale: fluid type and spacing across 320px-1920px
- icons: Google Material Symbols (Outlined); `light_mode`, `dark_mode`, `progress`, `check`, `star`, `star_half`, `star_outline` (explicitly required instead of star SVGs), `chevron_left`, `chevron_right`, `expand_more`, `menu`

## COMPONENT OVERRIDES
- btn: `.btn--primary`, `.btn--secondary` (outline), `.btn--ghost`, `.btn--danger` (distinct in both themes); `--focus-ring` focus outline
- card: `--bg-secondary`, `--border-default`, `--radius-lg`, `--shadow-sm`; variants: `.card--feature` (icon badge, title, copy), `.card--step` (numbered badge), `.card--pricing` (badge, price, `check` list, CTA), `.card--testimonial` (avatar, stars, `blockquote`/`cite`, name/role), `.card--case-study` (before/after metrics), `.card--metric` (count-up stat); hover `translateY(-2px)` + `--shadow-md` on interactive cards (`pricing`, `case-study`); `.skeleton` shimmer & empty state defined
- other: Tailwind CSS (CDN acceptable) or custom CSS (`@layer`/`@apply`), single consistent approach; CSS circle avatars (~48px) w/ initials on solid/gradient backgrounds; star rating container `aria-label` w/ `aria-hidden` Material star glyphs; `style.css` sections: Tokens, Base/Reset, Layout, Components, Sections, Utilities, Reduced Motion

## SECTIONS
- header: sticky (`--z-header`), wordmark + Material Symbol logo, anchors (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, "Get Started" CTA, mobile `menu` disclosure
- hero: headline, subheadline, primary + secondary CTA, overlapping CSS avatar stack (negative margins + "+12k" chip) w/ aggregate rating ("4.9/5 from 2,300+ reviews"), trust bar containing client logo grid (6-8 fictional styled-text wordmarks w/ varied `--font-heading` weights/tracking on `--bg-muted` strip, `grayscale(1)` + reduced opacity default -> color on hover/focus, staggered scroll fade-in) + 4 count-up stat counters (HTML holds final formatted value; animates 0 to target once on view w/ commas & `+`/`%`/`/5` suffixes; `aria-hidden="true"` animated span + `sr-only` final value)
- features: 3 `.card--feature` cards (icon badge, title, copy)
- how_it_works: 3 numbered `.card--step` steps
- testimonials: carousel of `.card--testimonial` slides (`role="region"`, `aria-roledescription="carousel"`, slides-per-view 1 at <768px / 2 at 768-1023px / 3 at >=1024px, `chevron_left`/`chevron_right` 44px controls, `aria-current` dots, ~6s autoplay paused on hover/focus/`visibilitychange` + visible pause/play button for WCAG 2.2.2, `aria-live="off"` while autoplaying, optional pointer swipe) + 1 featured `.card--case-study` w/ before/after metric comparison (growth green for "after")
- pricing: 3 `.card--pricing` tiers, middle tier highlighted w/ "Most Popular" badge
- faq: 5-6 item accordion (multiple panels open allowed, `expand_more` 180deg rotation, `grid-template-rows: 0fr` to `1fr`)
- cta: headline + email `.input-group` -> loading -> success state + confirmation message
- footer: 4 secondary columns (Product, Company, Resources, Legal), Material/text contact links (no brand SVGs), dynamic JS copyright year

## DO / DONT
- do: maintain progressive enhancement (JS off shows final counters, stacked slides, readable FAQ)
- dont: never use external images, brand SVGs, or star SVGs (use Material Symbols for stars and CSS text/circles for logos/avatars); never add a modal unless explicitly required
