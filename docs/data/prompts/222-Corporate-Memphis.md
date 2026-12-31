# THEME: Corporate Memphis (Art & Illustration)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Corporate Memphis / Alegria (2017-present); flat vector people (tiny heads, long bendy limbs, simple geometric bodies), bold flat colors, friendly/inclusive, warm playful-professional tone, soft rounded minimal-organic UI with subtle purple-tinted shadow and blur
- brand: fictional illustration studio (e.g. "Alegria Studio") creating custom Corporate Memphis artwork for tech companies and startups; English copy only

## TOKENS
- light: default; `--bg-primary:#fefefe` (`#ffffff` reserved only for elevated card surfaces); `--bg-secondary:#f7f5ff`; `--surface-2:#eef0ff`; `--text-primary:#1f2233`; `--text-secondary:#5b607a`; `--primary:#6c5ce7`; `--secondary:#00b894`; `--accent:#ff7a8a`; `--yellow:#ffd166`; `--text-success:#00b894`; `--text-error:#e5484d`; `--border-default:#e4e3f4`; `--border-error:#e5484d`; `--border-success:#00b894`; `--blob:radial-gradient(circle at 30% 30%, #ff7a8a, #6c5ce7)`
- dark: `.dark` + `@media (prefers-color-scheme: dark)` + `localStorage` (`theme`); single inline `<head>` bootstrap `<script>` allowed solely to apply `.dark` before first paint; `--bg-primary:#171a2b`; `--bg-secondary:#232741`; `--text-primary:#f7f5ff`; `--text-secondary:#b6bbd8`; `--primary:#a29bfe` (buttons filled with `--primary` switch to dark text `#1f2233`); `--secondary:#1fd9b4`; `--accent:#ff9aa7`; `--yellow:#ffd166`; `--border-default:#343a5c`; `--text-error:#ff8f9a`; `--border-error:#ff8f9a`; `--text-success:#1fd9b4`; `--border-success:#1fd9b4`
- shape: `--radius-sm:8px`; `--radius-md:16px`; `--radius-lg:24px`; `--radius-pill:999px`; `--shadow-sm:0 4px 12px rgba(108,92,231,0.10)`; `--shadow-md:0 10px 30px rgba(108,92,231,0.14)` (purple-tinted); `--space-1:4px`..`--space-24:96px` (4/8/12/16/24/32/48/64/96); `--spacing-gap:24px`; `--z-dropdown:1000`; `--z-modal:1100`; `--z-toast:1200`
- motion: `--transition-fast:120ms`; `--transition-normal:240ms`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; `translateY` float animation (6-8s loop) on hero decorations; disabled under `prefers-reduced-motion: reduce`

## TYPOGRAPHY & ICONS
- fonts: `--font-base` & `--font-display` bound to `Poppins` (Google Fonts weights 400/500/600/700/800)
- scale: fluid `clamp()` `--text-xs` (0.75rem) through `--text-5xl` (4rem)
- icons: Google Material Symbols (Rounded); `dark_mode`/`light_mode` toggle; `progress_activity` loading spinner; quote/check/close/social glyphs; emoji-as-icons forbidden

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--ghost`, `.btn--accent`, `.btn--danger`; bold Poppins, pill radius; dark mode `--primary` fill uses `#1f2233` text; `progress_activity` or CSS spinner on load
- card: `--bg-secondary` or `#ffffff` (dark equiv) elevated over page bg, `--radius-lg`, `1px` `--border-default`, `--shadow-sm`, hover `--shadow-md` + `translateY(-2px)`; `.card--skeleton` shimmer; `.card--empty` fallback
- other: `@layer` cascade (`tokens`, `base`, `layout`, `components`, `utilities`); `max-width:1200px` container; `backdrop-filter:blur()` on sticky header & slide-over mobile drawer (<768px)

## SECTIONS
- header: sticky (gains shadow/blur on scroll via JS class); wordmark + geometric logo mark, section links, `dark_mode`/`light_mode` toggle, primary CTA; hamburger + blurred slide-over drawer <768px
- hero: eyebrow badge, benefit-driven headline, subhead, dual CTAs (primary + ghost), CSS-only Corporate Memphis scene (`role="img"`, descriptive `aria-label`) layered over `--blob` shapes: 2-3 flat vector people (tiny circular heads, rounded-rect bodies, thin pill bendy limbs rotated via `transform`, flat solid colors only, zero gradients/shadows on figures), oversized flat props (giant pencil/brush/rocket/lightbulb via `border-radius`/`clip-path`), floating confetti (circles/rings/quarter-circles/zigzags) + `--blob` shapes w/ 6-8s `translateY` float (`aria-hidden="true"`, `pointer-events:none`)
- features: 3 `.card`s; Material Symbol inside colored geometric tile rotating across `--primary`/`--accent`/`--secondary`/`--yellow`; custom illustrations, brand-consistent style systems, fast delivery
- how_it_works: 3 steps; numbered geometric pill/circle badges connected by dashed line on desktop, stacked on mobile
- testimonials: 3 `.card`s; quote Material Symbol, quote text, CSS circular initials avatar, fictional name, role, company
- pricing: 3 tiers; check-icon feature lists, price + `"/mo"`, per-tier CTA; middle tier highlighted w/ `"Most popular"` badge, stronger elevation, `--primary` accents in both themes
- faq: 5-6 items; accordion w/ rotating chevron Material Symbol, multi-open allowed
- cta: full-width band w/ `--blob` gradient bg, optional echoed CSS figure, headline, email capture `.input-group`
- footer: brand blurb, 3-4 secondary link columns (Product, Company, Resources, Legal), circular social buttons (Material Symbols w/ `aria-label`), JS-injected current year copyright

## DO / DONT
- do: build all figures, props, and confetti in pure CSS; keep generous whitespace; use purple-tinted shadows and pill/rounded geometry; allow single inline `<head>` script solely for `localStorage` `.dark` theme bootstrap
- dont: put gradients or shadows on the flat CSS figures; use `#ffffff` for page bg; use inline SVGs, external images, photos, or emoji icons
