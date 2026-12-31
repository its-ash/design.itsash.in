# THEME: Chromecore
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Retro & Pop (claude-artisan/retrofuturism, 2020s evoking Y2K); liquid/reflective chrome surfaces and type, silver/mercury/iridescent reflections, blobby metallic 3D forms, futuristic, sleek, cold; signature blobby border-radii + diagonal mercury-sheen overlay reading as poured metal across nav, buttons, badges, cards
- brand: one coherent fictional product (e.g., real-time 3D chrome-material design tool); original English copy; no lorem ipsum

## TOKENS
- light: `--color-bg:#e8eaf0` (`--bg-primary`); `--color-surface:#f4f5f9` (`--bg-secondary`); `--color-surface-strong:#fefefe` (overrides `#ffffff`); `--color-border:#c3c8d6` (`--border-default`); `--color-text:#1c1b2e` (`--text-primary`); `--color-text-muted:#4a4866` (`--text-secondary`); `--color-primary:#a78bfa` (`--primary`); `--color-accent:#f472b6` (`--secondary`); `--color-mint:#5eead4`; `--iridescent:linear-gradient(120deg,#a78bfa 0%,#f472b6 33%,#5eead4 66%,#a78bfa 100%)`; `--mercury-sheen:linear-gradient(160deg,rgba(255,255,255,0.9) 0%,rgba(255,255,255,0.2) 35%,rgba(255,255,255,0.7) 60%,rgba(255,255,255,0.1) 100%)`; add AA-passing `--text-success`/`--border-success` (mint-derived green) and `--text-error`/`--border-error` (red distinct from `--color-accent`)
- dark: `@media (prefers-color-scheme: dark)` + `.dark` (class wins); `--color-bg:#141321`; `--color-surface:#1c1b2e`; `--color-surface-strong:#26243f`; `--color-border:#3d3a5c`; `--color-text:#f4f5f9`; `--color-text-muted:#b8b6d4`; retain `#a78bfa`/`#f472b6`/`#5eead4` (lighten if AA requires); override `--mercury-sheen` with subtler cool-silver highlight gradient for dark liquid chrome
- shape: `--radius-sm:16px`; `--radius-md:28px`; `--radius-lg:44px`; `--radius-pill:999px`; `--shadow-sm:0 2px 8px rgba(28,27,46,0.1)`; `--shadow-md:0 10px 26px rgba(167,139,250,0.22)`; `--shadow-lg:0 20px 48px rgba(244,114,182,0.24)`; `--space-*` (4px to 96px, `--spacing-gap:var(--space-4)`); `--z-dropdown:1000`; `--z-modal:1100`; `--z-toast:1200`
- motion: `--ease-standard:cubic-bezier(0.34,1.56,0.64,1)` (liquid overshoot); `--transition-fast:150ms`; `--transition-normal:250ms`; blob-morph (animated border-radius), iridescent-shift, optional chrome sheen sweep, mercury-shimmer skeleton keyframes

## TYPOGRAPHY & ICONS
- fonts: `--font-display:"Space Grotesk",'Segoe UI','Helvetica Neue',system-ui,sans-serif`; `--font-base:"Inter",'Segoe UI','Helvetica Neue',system-ui,sans-serif`
- scale: `--text-*` scale (0.75rem to 4rem) mapped to fluid `clamp()`; Hero H1 (and optional pricing figures) rendered as liquid-chrome gradient text (`background-clip:text; color:transparent` in `@supports` with `var(--color-text)` fallback)
- icons: Google Material Symbols (Rounded); glyphs: `dark_mode`, `light_mode`, `format_quote`, `person`, `star`, `check`, `close`, `menu`

## COMPONENT OVERRIDES
- btn: `.btn` mercury-sheen surface, `--radius-pill`; `.btn--primary` uses `var(--iridescent)` + white text (AA verified); hover `translateY(-2px) scale(1.02)` + `--shadow-md`; active `scale(0.99)`; loading uses CSS-only iridescent conic-gradient spinner; define distinct `.btn-danger`
- card: `.card` surface + `--mercury-sheen`, `--radius-lg`, `--shadow-md`; hover `--shadow-lg` + `translateY(-2px)`; skeleton uses silver mercury-shimmer gradient
- other: Tailwind CSS (Play CDN permitted in `<head>`) with component classes in `@layer components` via `@apply` mapped to tokens; base classes `.nav`, `.btn`, `.btn--primary`, `.card`, `.input`, `.badge`, `.input-group`; decorative blobs/sheens `aria-hidden="true"`

## SECTIONS
- header: sticky translucent `.nav` pill (mercury sheen, `--radius-pill`), chrome-gradient wordmark, anchor links, theme toggle, `.btn--primary` CTA; mobile panel at `--z-dropdown`
- hero: `--space-24` rhythm; `.badge` tagline; liquid-chrome H1, subhead, primary + secondary CTAs; CSS-only blobby metallic 3D forms (morphing border-radius, `--iridescent` fill, blurred mercury highlights, `aria-hidden`)
- features: 3 `.card`s (1->3 cols); Material Symbol inside iridescent `.badge`, h3, description
- how_it_works: 3 steps with iridescent chrome pill number badges, h3, description; desktop connecting gradient line (hidden on mobile)
- testimonials: 3 quote `.card`s with `format_quote`, quote, chrome-circle `person` icon avatar (no external images), name, role, `star` rating (`aria-label`)
- pricing: 3 equal-height `.card`s (justified `align-items` exception); middle "Popular" tier has iridescent gradient-border + `.badge`, slightly elevated scale/shadow, `.btn--primary` (`.btn` on others); chrome-type price, `check` feature lists
- faq: 5-6 themed Q&As in accessible accordion
- cta: full-bleed `--iridescent` (or mercury surface + iridescent border) band, h2, supporting line, wrapping `.input` + `.btn--primary` email capture
- footer: 4 columns (Product, Company, Resources, Legal), Material Symbol social icons with `aria-label`, dynamic copyright year, AA-verified `--text-secondary`

## DO / DONT
- do: map Tailwind utilities inside `@layer components` via `@apply` to theme tokens; match BEM to `.btn--primary`
- dont: no `#ffffff` (use `#fefefe` for `--color-surface-strong`); no external avatar images (use Material `person` icon); no inline SVGs; no scattered utility classes in HTML
