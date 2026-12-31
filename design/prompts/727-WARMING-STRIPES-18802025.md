# THEME: Warming Stripes - 1880->2025
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s-contemporary scientific & quietly urgent climate-data aesthetic; alive with gradients, hover effects, keyframes, transitions, transforms; signature 146 vertical color stripes (1 per year, 1880->2025) shifting cool blues to warm reds
- brand: "Warming Stripes", fictional climate-data product; footer attribution "© 2025 Warming Stripes - stripes concept inspired by Ed Hawkins (ShowYourStripes)"; English copy only, no raster images required

## TOKENS
- light: default presentation; `--primary:#0d1117`; `--secondary:#ff8a5c` (accent); `--text-on-secondary:#0d1117`; `--bg-primary:#f4f6fa` (cool off-white, never `#ffffff`; `#fefefe` only if near-white needed); `--bg-secondary:#e9eef5`; `--text-primary:#0d1117`; `--text-secondary:#5a6577`; `--text-muted:#7a8699`; `--text-success:#157f52`; `--text-error:#cf3b3b`; `--border-default:#d8dee9`; `--border-success:#157f52`; `--border-error:#cf3b3b`
- dark: mandatory under `.dark` & `@media (prefers-color-scheme: dark)` (`script.js` toggles `.dark`/`.light` only when stored `localStorage` differs from system preference); `--primary:#d8dee9`; `--secondary:#ff8a5c`; `--text-on-secondary:#0d1117`; `--bg-primary:#0d1117`; `--bg-secondary:#161d28`; `--text-primary:#d8dee9`; `--text-secondary:#9aa7bb`; `--text-muted:#6b7890`; `--text-success:#57c58f`; `--text-error:#ff9090`; `--border-default:#2c3646`; `--border-success:#57c58f`; `--border-error:#ff9090`
- data_palette (explicit exception strictly for stripe viz - hero band, section dividers, CTA backdrop; forbidden on UI chrome): 11 temperature bins `.stripe--t0`..`.stripe--t10`: `#08306b`, `#2166ac`, `#4393c3`, `#92c5de`, `#d1e5f0`, `#f7f7f7`, `#fddbc7`, `#f4a582`, `#d6604d`, `#b2182b`, `#67001f`
- shape: `--radius-sm:6px`; `--radius-md:12px`; `--radius-lg:20px`; `--shadow-sm`, `--shadow-md` (may deepen in dark mode); `--spacing-gap:1.5rem`; `--z-dropdown:1000`; `--z-modal:2000`; `--z-toast:3000`; 4-6px full-width stripe-gradient divider between every page section
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; stripe hover `scaleY(1.12)`, 2025 stripe subtle pulse keyframe, hero count-up stats, staggered `.is-visible` scroll reveals; disabled/reduced under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-heading:'Space Grotesk'` (headings); `--font-base:'Inter'` (body)
- scale: fluid type/spacing; breakpoints 640/768/1024px
- icons: Google Material Symbols Rounded only; key glyphs: `menu`, `database`, `touch_app`, `ios_share`, `tune`, `bar_chart`, `format_quote`, `check`, `expand_more`, `arrow_outward`, `close`, sun/moon toggle

## COMPONENT OVERRIDES
- btn: `.btn` (`--radius-md`, min 44x44px, active `scale(0.97)`); `.btn--primary`; `.btn--accent` (`--secondary` bg, `--text-on-secondary` text); `.btn--ghost`; `.btn--danger` (distinct in both themes); `.is-loading` (`aria-busy="true"`, fixed-size CSS spinner)
- card: `.card` (`--bg-secondary`, 1px `--border-default`, `--radius-lg`, `--shadow-sm`, interior `align-items:stretch` exception); hover `translateY(-2px)` + `--shadow-md`; `:focus-within` border shifts to `--secondary` + ring; `.skeleton` shimmer; `.card--empty`
- other: Tailwind CSS CDN permitted ONLY for layout/spacing/sizing utilities (all color utilities must reference `var(--...)`; forbid Tailwind `dark:` variant); strict BEM (`.block__element--modifier`) for all custom classes; "Data sources" modal (`rgba(13,17,23,0.55)` backdrop, `--bg-secondary` panel, `--z-modal`, fade + `scale(0.96)` open, wait for closing animation before hide, "Copy citation" loading -> success with `aria-live`)

## SECTIONS
- header: sticky; `.header--scrolled` class on scroll; "Warming Stripes" wordmark + small decorative CSS-gradient stripe logo (`aria-hidden`); links (Features, How It Works, Pricing, FAQ); sun/moon toggle; accent CTA "Get started" -> `#pricing`; mobile `menu` flex-column panel
- hero: headline (e.g. "145 years of climate change, in a single glance"), lead, 2 CTAs (accent "Explore the stripes", ghost "How it works"), 3 count-up stat chips ("1880 -> 2025", "+1.3 °C trend", "3 trusted datasets"); below copy: fixed-height interactive stripe band built by `script.js` with 146 flex-sized `.stripe` children (`≈ -0.2 °C` in 1880s rising to `≈ +1.3 °C` by 2025, assigned `.stripe--t0`..`.stripe--t10`); focusable `role="group"` (`tabindex="0"`), hover `scaleY(1.12)`, `<-`/`->` keyboard nav, shared `aria-live="polite"` `.stripe-readout` ("1880 · -0.28 °C"), pulsing 2025 stripe
- features: 3 cards with gradient icon chip, title, 2-line copy, "Learn more" link: "Scientifically sourced data" (`database`), "Interactive by design" (`touch_app`), "Built to be shared" (`ios_share`)
- how_it_works: 3 staggered steps with cool-to-warm gradient numbered badges + connecting gradient line: "Choose your dataset & region" (`tune`), "Generate your stripes" (`bar_chart`), "Share or embed anywhere" (`ios_share`)
- testimonials: 3 quote cards with `format_quote` accent icon, CSS initials avatars (no raster images), fictional climate scientist, data journalist, educator roles
- pricing: Monthly / Annual (-17%) segmented toggle (`aria-pressed`, `data-monthly`/`data-annual`, `aria-live` announcement); 3 tiers: Explorer (Free), Analyst (featured, "Most popular" badge, distinct in both themes), Institution; `check` icon feature lists; varied CTA variants
- faq: 5 native `<details>/<summary>` items (data sources, stripes vs line charts, 1951-1980 baseline methodology, CC BY 4.0 usage with credit, export formats) with rotating `expand_more`
- cta: soft stripe-gradient backdrop (~12% opacity stripe colors); headline, email `.input-group` (~900ms loading -> success + `aria-live="polite"`), privacy microcopy
- footer: brand column + text social links with `arrow_outward`; Product / Resources / Company columns; "Data sources" opens citation modal; bottom row copyright + Ed Hawkins attribution

## DO / DONT
- do: restrict 11-bin stripe palette strictly to stripe visualization, dividers, and CTA backdrop; use `var(--...)` in Tailwind utilities; mirror dark tokens in `.dark` and `@media (prefers-color-scheme: dark)`
- dont: use Tailwind `dark:` variant, raw hex outside `:root`/theme/stripe-bin classes, `#ffffff`, `el.style.<prop>`, inline SVGs, emoji icons, or raster images
