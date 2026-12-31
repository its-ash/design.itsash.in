# THEME: Continuous Shopping Experience ("Continuum")
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Functional, Trustworthy, Scalable; 2026+ E-commerce Evolution; clean, product-focused, airy, conversion-oriented; premium through efficiency and trust, never ornamentation
- brand: fictional **Continuum** (premium e-commerce subscription: cloud-synced shopping, member pricing across vast catalog, autonomous drone/rover delivery with live route tracking); strictly English copy (zero Portuguese)

## TOKENS
- light: `--primary:#FF9900` (Retail Orange); `--secondary:#232F3E` (Dark Slate); `--bg-primary:#F7FAFA`; `--bg-secondary:#FEFEFE` (never `#FFFFFF`); `--text-primary:#000000`; `--text-secondary:#565959`; `--text-success:#008000`; `--text-error:#CC0000`; `--border-default:#DDDDDD`; `--border-success:#008000`; `--border-error:#CC0000`; `--accent-teal:#00A8E1` (icons, route lines, decorative only); `--accent-teal-text:#00708F` (AA teal text on light); `--accent-gold:#FFD700` (stars, "Most Popular" badge; pairs with `--secondary` text); `--on-primary:#000000` (orange surfaces ALWAYS pair with `#000000`, never white); `--gradient-page:linear-gradient(to bottom,#F7FAFA,#FEFEFE)`
- dark: mandatory override via `@media (prefers-color-scheme: dark)` + `.dark`; `--bg-primary:#131A22`; `--bg-secondary:#232F3E`; `--text-primary:#FEFEFE`; `--text-secondary:#DDDDDD`; `--text-success:#3FB950`; `--text-error:#FF8A8A`; `--border-default:#3B4655`; `--border-success:#3FB950`; `--border-error:#FF8A8A`; `--accent-teal:#33BBE7`; `--gradient-page:linear-gradient(to bottom,#0E141B,#131A22)`
- shape: `--radius-sm:3px`; `--radius-md:6px`; `--radius-lg:12px`; `--shadow-sm:0 1px 3px rgba(0,0,0,0.12)` (dark `0 1px 3px rgba(0,0,0,0.5)`); `--shadow-md:0 6px 16px rgba(0,0,0,0.16)` (dark `0 6px 16px rgba(0,0,0,0.6)`); `--spacing-gap:1.5rem`; `--z-dropdown:1000`; `--z-modal:1100`; `--z-toast:1200`
- motion: `--transition-fast:0.2s`; `--transition-normal:0.3s`; `--ease-standard:ease-in-out`; standard transitions `all var(--transition-fast) var(--ease-standard)`; `.delivery-animation` CSS-only traveling route marker + pulsing waypoints; `.reveal` IntersectionObserver animations; `prefers-reduced-motion` stops `.delivery-animation` and shows `.reveal` immediately

## TYPOGRAPHY & ICONS
- fonts: `--font-base:"Inter",Verdana,Arial,sans-serif`; Google Font **Inter** (400/500/600/700/800); Verdana/Arial retained strictly as fallbacks
- scale: Inter across UI, headings, pricing, trust indicators
- icons: Google Material Symbols Rounded (`'FILL' 1` for filled stars); brand `all_inclusive` or `bolt`; toggle `light_mode`/`dark_mode`; mobile `menu`; hero `star`, `local_shipping`; features `local_shipping`, `cloud_done`, `workspace_premium`; steps `bolt`, `devices`, `route`; testimonial `verified`; pricing `check_circle`; FAQ `expand_more`; CTA `check_circle`; modal `close`; no inline SVGs or emoji

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--primary` bg + `--on-primary` `#000000` text), `.btn--secondary`, `.btn--ghost`, `.btn--danger`; `--radius-sm`; `:focus-visible` ring via `box-shadow` using `--accent-teal`; `.btn--loading` (`aria-busy="true"`), `.btn--success`, `.btn--error`
- card: `.card` (`--bg-secondary`, `1px` `--border-default`, `--radius-sm`, `--shadow-sm`), variants `.card--feature`, `.card--pricing`, `.card--testimonial`, `.card--step`; `.product-card-hover` (`translateY(-2px)`, `--shadow-md`, border-color shift); `:focus-within` highlights `--primary`; `.card--skeleton`/`.skeleton` shimmer; `.card--empty`; `align-items:stretch` sanctioned for equal-height card rows (document in CSS comment)
- other: Tailwind CSS (CDN/build) via `@layer components` `@apply` mapped to tokens + fixed classes (`.btn`, `.card`, `.input-group`, `.badge`, `.accordion`, `.theme-toggle`, `.delivery-animation`, `.product-card-hover`, `.reveal`, `.container`), OR clean custom CSS strict BEM (pick one, never mix); dialog/modal (e.g. footer Terms link) at `--z-modal`

## SECTIONS
- header: sticky (`--shadow-sm` on scroll); "Continuum" wordmark + `all_inclusive`/`bolt` icon; nav (Features, How It Works, Pricing, FAQ); theme toggle (`light_mode`/`dark_mode`); `.btn--primary` "Get Started"; mobile `menu` dropdown at `--z-dropdown`
- hero: 2-col flex (stacks on mobile) over `--gradient-page`; left: eyebrow ("Now with autonomous delivery"), `h1` "Shopping that never stops.", subheadline (cloud cart sync, member pricing, 2-hour autonomous delivery), "Start Free Trial" (-> Pricing) + "See How It Works", trust row (5 gold `star` icons + "4.9/5 · 50,000+ verified member reviews" + "Secure checkout · Cancel anytime"); right: `.delivery-animation` CSS-only tracking card (dashed route line, orange marker circle + `local_shipping` traveling waypoints via `@keyframes`, pulsing waypoint dots, ETA chip "Arriving today · 2:38 PM", mock product card; zero SVG)
- features: eyebrow + `h2` + support line; wrapping flex row of 3 `.card--feature` with `.product-card-hover`: "Autonomous Delivery" (`local_shipping`, 2-hour drones/rovers + live route), "Cloud Cart Sync" (`cloud_done`, cross-device sync), "Vast Catalog, Member Pricing" (`workspace_premium`, millions of items + one-tap reorder)
- how_it_works: 3-step horizontal flex (vertical on mobile) with 01/02/03 markers + scroll-animated connecting line: 01 `bolt` "Join in 30 seconds", 02 `devices` "Shop seamlessly", 03 `route` "Track your delivery"
- testimonials: 3 `.card--testimonial` (`figure`/`blockquote`/`figcaption`); 5 gold `star` + sr-only "Rated 5 out of 5 stars", quote, name + role, CSS initial-circle avatar, `verified` "Verified member" badge
- pricing: Monthly/Annual ("save ~20%") segmented toggle (`aria-pressed` + `aria-live="polite"`); prices swap via `.skeleton` shimmer; 3 `.card--pricing` tiers: Essential $9/mo ($90/yr), Plus $19/mo ($190/yr, gold "Most Popular" badge, `--primary` border, `--shadow-md`, slight lift), Elite $39/mo ($390/yr); `check_circle` feature lists; CTA -> `.btn--loading` (~1s) -> `.btn--success` + live confirmation
- faq: 5-6 items (coverage, delivery speed, cloud-cart security, cancellation, post-trial, supported devices); `h3 > button[aria-expanded]` + `expand_more` rotation + `role="region"` CSS-animated panel; single-open
- cta: full-width band on `--secondary` (light) / elevated dark surface (dark) with light text + orange accents; `h2` "Ready to shop without friction?", support line, `.input-group` email capture + "Start Free Trial" (loading -> success `check_circle` + "You're on the list, check your inbox to activate your trial." via `aria-live`) + "View pricing" link
- footer: dark surface + light text; brand blurb + trust badges; "Company" (About, Careers, Press, Sustainability), "Support" (Help Center, Delivery Info, Contact, System Status), "Legal" (Privacy Policy, Terms of Service, Cookie Settings, Accessibility); Material social icons; "© 2026 Continuum. All rights reserved."

## DO / DONT
- do: enforce `--on-primary:#000000` on all `--primary:#FF9900` surfaces; use `--accent-teal-text:#00708F` for teal text on light; pair gold stars with numeric text (e.g. "4.9/5"); implement `.product-card-hover` and `.delivery-animation`
- dont: use `#FFFFFF` anywhere (`#FEFEFE` instead), orange-on-white text, inline SVGs, emoji icons, or non-English copy
