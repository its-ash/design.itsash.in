# THEME: Fluent Design 2 (Fluent 2)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Glass & Soft UI; Microsoft Windows 11 design language; 5 fundamentals (light, depth, motion, material, scale); Solid, Mica (long-lived surfaces tinted with base color, subtle blur), Acrylic (transient surfaces, strong blur + translucency + hairline stroke), Smoke (scrims); signature pointer-tracking reveal highlight, layered soft shadows, flat clarity softened by glass translucency
- brand: coherent fictional product (e.g., modern team productivity platform); English copy; no lorem ipsum

## TOKENS
- light: `--color-bg:#f3f3f3` (never pure white; use `#fefefe` when near-white needed, never `#ffffff`); `--color-surface:rgba(255,255,255,0.70)`; `--color-mica:rgba(243,243,243,0.85)`; `--color-acrylic:rgba(252,252,252,0.60)`; `--color-text:#1b1b1b`; `--color-text-muted:#616161`; `--color-primary:#0f6cbd`; `--color-accent:#005fb8`; `--color-stroke:rgba(0,0,0,0.10)`; aliases `--bg-primary:var(--color-bg)`, `--bg-secondary:var(--color-surface)`, `--text-primary:var(--color-text)`, `--text-secondary:var(--color-text-muted)`, `--primary:var(--color-primary)`, `--secondary:var(--color-accent)`, `--border-default:var(--color-stroke)`; `--text-success:#0f7b0f`; `--text-error:#c43131`; `--border-success:#0f7b0f`; `--border-error:#c43131`; white text on `#0f6cbd` must pass AA
- dark: `@media (prefers-color-scheme: dark)` + `.dark`; `--color-bg:#1b1b1b`; `--color-surface:rgba(255,255,255,0.06)`; `--color-mica:rgba(32,32,32,0.85)`; `--color-acrylic:rgba(58,58,58,0.60)`; `--color-text:#ffffff`; `--color-text-muted:#c8c8c8`; `--color-primary:#479ef5`; `--color-accent:#60cdff`; `--color-stroke:rgba(255,255,255,0.10)`; deeper `--shadow-md:0 8px 16px rgba(0,0,0,0.36)`; softer reveal highlight `rgba(255,255,255,0.12)`; re-tuned `--text-success`/`--text-error` for AA; white text on `#479ef5` must pass AA (add dedicated passing fill token if needed)
- shape: `--radius-sm:4px`; `--radius-md:8px`; `--radius-lg:12px`; `--radius-pill:999px`; `--shadow-sm:0 2px 4px rgba(0,0,0,0.14)`; `--shadow-md:0 8px 16px rgba(0,0,0,0.14)`; `--shadow-lg:0 32px 64px rgba(0,0,0,0.19)`; `--shadow-card-stroke:inset 0 0 0 1px rgba(0,0,0,0.06), inset 0 -1px 0 rgba(0,0,0,0.10)`; `--blur-acrylic:30px`; `--blur-acrylic-thin:60px`; `--space-1:4px`, `--space-2:8px`, `--space-3:12px`, `--space-4:16px`, `--space-6:24px`, `--space-8:32px`, `--space-12:48px`, `--space-16:64px`, `--space-24:96px`, `--spacing-gap:var(--space-4)`; `--z-dropdown:1000`, `--z-modal:2000`, `--z-toast:3000`; `--reveal-highlight:radial-gradient(circle at var(--x, 50%) var(--y, 50%), rgba(255,255,255,0.35), transparent 60%)`; `--acrylic-noise:0.02`; smoke scrim `rgba(0,0,0,0.4)`
- motion: `--transition-fast:120ms`; `--transition-normal:240ms`; `--ease-standard:cubic-bezier(0.33, 0, 0.67, 1)`; `--ease-decel:cubic-bezier(0.1, 0.9, 0.2, 1)` (entrances); `--ease-accel:cubic-bezier(0.7, 0, 1, 0.5)` (exits); 150-300ms connected physical feel, no bounce, no parallax; modal open ~200ms fade+scale 0.96->1 `--ease-decel`, close ~150ms `--ease-accel`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Open Sans` (400/600/700) + `Roboto Mono` (if mono used); `--font-sans:'Segoe UI Variable', 'Segoe UI', 'Open Sans', system-ui, sans-serif`; `--font-display:'Segoe UI Variable Display', 'Segoe UI', 'Open Sans', sans-serif`; `--font-mono:'Cascadia Code', 'Roboto Mono', ui-monospace, monospace`
- scale: `--text-xs:0.75rem`, `--text-sm:0.875rem`, `--text-base:1rem`, `--text-lg:1.125rem`, `--text-xl:1.375rem`, `--text-2xl:1.75rem`, `--text-3xl:2.25rem`, `--text-4xl:3rem`, `--text-5xl:4rem`; fluid `clamp()` display sizes (`--text-3xl` mobile to `--text-5xl` desktop)
- icons: Google Material Symbols Rounded via `<link>`; `dark_mode`/`light_mode` toggle; 5-star icons (`aria-label="Rated 5 out of 5 stars"`); pricing checks; rotating FAQ chevron; zero inline SVGs, local files, or emoji icons

## COMPONENT OVERRIDES
- btn: `--radius-md` (`--radius-pill` hero CTAs), `--shadow-sm`, `--font-display` `--text-base` 600; `.btn--primary` (`--color-primary`, white text); `.btn--secondary` (Acrylic: translucent bg + `backdrop-filter:blur(var(--blur-acrylic))` + hairline `--color-stroke` inset); `.btn--danger`; `.btn--ghost` (transparent, subtle hover fill); hover `brightness(1.05)` + `--shadow-md` + reveal highlight; focus ring `2px solid var(--color-accent)` offset 2px; active `scale(0.97)`
- card: `--color-surface`, `--radius-lg`, `--shadow-card-stroke, var(--shadow-sm)`, `--space-6` padding; hover `translateY(-2px)` + `--shadow-md`/`--shadow-lg` + pointer-tracked reveal highlight (`--x`/`--y` via `pointermove`, CSS centered fallback); Mica (`--color-mica` + `blur() saturate(1.5)`) on nav/footer; Acrylic (`--color-acrylic` + `blur(var(--blur-acrylic)) saturate(1.5)` + hairline stroke + optional data-URI noise texture) on modals/flyouts/mobile menu
- other: custom token-driven CSS (if Tailwind, `@layer`/`@apply` mapped to tokens only); BEM throughout (`.card__title`, `.card--pricing`, `.faq__item`); `.input-group` focus `2px --color-primary` ring; modal uses Smoke scrim + Acrylic panel at `--z-modal`

## SECTIONS
- header: sticky Mica bar; logo, anchor links (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, primary CTA; mobile hamburger opens Acrylic flyout (`--z-dropdown`)
- hero: Mica-tinted backdrop + soft accent gradient; fluid `clamp()` headline (`--text-3xl` to `--text-5xl`, `--font-display`); subhead `--text-secondary` `--text-lg`; `.btn--primary` filled + `.btn--secondary` acrylic; CSS-built hero visual (layered translucent glass cards, gradients, Material Symbols, zero binary images); staggered fade-up (`--ease-decel`)
- features: 3 cards (1->3 col >=768px); Material Symbol in tinted `--radius-md` square, title, description; reveal highlight + hover lift
- how_it_works: 3 steps (01/02/03) with CSS connecting line on desktop, vertical stack on mobile; Material Symbol, title, short text
- testimonials: 3 quote cards in static grid (no carousel); CSS tinted rounded initials avatar, quote, name, role, 5 Material Symbol stars (`aria-label="Rated 5 out of 5 stars"`)
- pricing: 3 tiers; middle tier highlighted (`.badge` "Most popular", accent border, `--shadow-lg`, slight elevation, `.btn--primary`; others `.btn--secondary`); check icons; optional monthly/annual `role="switch"` toggle updating prices
- faq: accessible accordion (`<details>`/`<summary>` or button+region), rotating chevron, CSS grid-rows/max-height `--ease-decel` expansion, independent toggles
- cta: Acrylic panel over subtle accent gradient; headline, supporting line, email capture form with loading->success button & `aria-live` status
- footer: Mica/solid band; brand + tagline, link groups (Product, Company, Resources, Legal), Material Symbol social links, copyright, "Back to top" link

## DO / DONT
- do: enforce AA contrast in both modes (dedicated passing fill token if white on `#0f6cbd` or `#479ef5` fails); disable transforms, reveal highlight, shimmer, and smooth scroll under `prefers-reduced-motion`; verify 320px/768px/1024px/1440px
- dont: use `#ffffff` in light mode; use bounce or gratuitous parallax; use inline SVGs, local icon files, emoji icons, or binary hero images
