# THEME: Angelcore
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2019-present, ethereal celestial Renaissance painting aesthetic (cherubs, clouds, soft gold light, halos, white/cream/pale-gold palette, divine, soft, romantic mood)
- brand: invent ONE coherent fictional serene journaling, mindfulness, or slow-living digital product in English; express cherub/cloud/Renaissance motifs purely in CSS (layered radial gradients `--bg-image`/`--halo-ring`, blurred pseudo-element "clouds", halo rings, italic serif flourishes, Material Symbols); no raster/vector images or inline SVGs

## TOKENS
- light: `--color-bg:#fdf9f0`; `--color-surface:#fefefe` (substituted for spec `#ffffff`); `--color-surface-strong:#fbf1dc`; `--color-border:#e8d5a8`; `--color-text:#4a3f2a`; `--color-text-muted:#7a6849`; `--color-primary:#c9a24b` (decorative only on light: borders/icons/gradients/halos, never text color on light as <3:1); `--color-accent:#f2c98a`; `--color-halo:#fff4d6`; `--color-success:#4a6b39` (deep olive); `--color-error:#a4453a` (deep terracotta); aliases `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-success`, `--border-error`; gold gradients/buttons pair with dark ink `~#3b2f16` (>=4.5:1 at both stops); `--bg-image:radial-gradient(60% 40% at 50% 0%,#fff4d6 0%,transparent 65%), var(--color-bg)`; `--halo-ring:radial-gradient(circle,rgba(242,201,138,.5) 0%,rgba(242,201,138,0) 70%)`
- dark: `.dark` on `<html>` (`localStorage` key `angelcore-theme`, `color-scheme` set per theme): deep espresso (`~#221a12` bg, `~#2b2216` surface, `~#352a1b` surface-strong), cream text (`~#f3ead6`), muted candlelight (`~#cdbd97`), `--color-primary` retained or brightened for dark, translucent dark halo token, softened top gold glow `--bg-image`
- shape: `--radius-sm:10px`, `--radius-md:18px`, `--radius-lg:28px`, `--radius-pill:999px`; shadows `--shadow-sm:0 2px 12px rgba(201,162,75,.15)`, `--shadow-md:0 10px 30px rgba(201,162,75,.2)`, `--shadow-lg:0 24px 60px rgba(201,162,75,.25)`, `--shadow-halo:0 0 0 8px rgba(242,201,138,.22), 0 0 40px rgba(242,201,138,.35)`; space `--space-1`..`--space-24`, `--spacing-gap:var(--space-6)`; `--z-dropdown:1000`, `--z-modal:1100`, `--z-toast:1200`
- motion: `--ease-standard:cubic-bezier(0.16,1,0.3,1)`, `--transition-fast:150ms`, `--transition-normal:300ms`; `prefers-reduced-motion` disables transforms, shimmer, and scroll animations

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Cormorant Garamond` (400/500/600 + italics) -> `--font-sans`/`--font-base` (body copy); Google Fonts `Playfair Display` -> `--font-display` (headings and pull-quotes)
- scale: `--text-xs`..`--text-5xl` (fluid `clamp()` where sensible)
- icons: Google Material Symbols Rounded via `<link>`; glyphs: `auto_awesome`, `cloud`, `flare`, `favorite`, `wb_sunny`, `check_circle`, `error`, `expand_more`, `menu`, `close`, `light_mode`, `dark_mode`, `arrow_forward`, `check`

## COMPONENT OVERRIDES
- btn: `.btn--primary` (gold gradient, dark ink `~#3b2f16`, `--shadow-halo` on hover), `.btn--ghost` (transparent, gold border), `.btn-danger` distinct in both themes; hover halo bloom + `translateY(-1px)`; focus-visible `outline:2px solid var(--color-primary); outline-offset:3px`; active retains `translateY(0)` reset + mandatory `scale(0.97)`; `.btn--is-loading` centered CSS `::after` border spinner
- card: `--radius-lg`, `--color-surface`, subtle border, `--shadow-md` + signature `--shadow-halo`; hover elevation + `translateY(-2px)`; focus-within gold border; `.card--skeleton` gradient-sweep shimmer; `.card--empty`
- other: `.nav` sticky pill with border + `--shadow-halo`; `.badge` italic halo pill; `.input` halo focus ring (`border-color` + `--shadow-halo`); custom CSS using native `@layer` cascade (`tokens -> base -> layout -> components -> utilities`, no CDN Tailwind inline config); no modal by default

## SECTIONS
- header: sticky pill `.nav` above Hero, wordmark, section anchors, small `.btn--primary`, theme toggle (`light_mode`/`dark_mode`); `<768px` collapses behind `menu`/`close` button (`aria-expanded`) opening `--z-dropdown` panel (closes on `Esc`)
- hero: italic `.badge` kicker, single `<h1>` in `--font-display` (dark ink, never gold) backed by `aria-hidden` `--halo-ring` glow, muted subcopy, `.btn--primary` + `.btn--ghost`, CSS cloud/halo gradient decoration
- features: 3 `.card`s with `.card__icon` (Material Symbol inside halo-ringed circle), `.card__title`, `.card__text`
- how_it_works: 3 `.step`s with halo-ringed numerals 1-3, title, description, soft gold connector line on desktop
- testimonials: 3 quote cards, italic Cormorant pull-quotes, halo-ringed initials avatars, authored names/roles
- pricing: 3 `.tier` cards; middle `.tier--featured` with `.badge` + `--shadow-halo` + `.btn--primary` (`.btn` on others); name, price + period, `check` feature list; CTAs smooth-scroll to `#cta` (reduced-motion aware)
- faq: 4-6 items via `<details>/<summary>` or `<button aria-expanded>` + `aria-controls` with rotating `expand_more` chevron
- cta: full-width band with intensified `--bg-image` halo glow, `<h2>`, `.input-group` email capture demonstrating loading -> success
- footer: `--color-surface-strong`, 3-4 secondary link groups (Product, Company, Support, Legal) with gold halo underline on hover/focus, small print and copyright

## DO / DONT
- do: repeat signature soft gold halo glow (`--shadow-halo` / `--halo-ring`) on `.nav`, every `.card`, `.btn--primary`, section ornaments, and Final CTA; verify `~#3b2f16` ink contrast at both stops of gold gradients; organize `style.css` via native `@layer`
- dont: use `--color-primary` (`#c9a24b`) as text color on light backgrounds; use `#ffffff` for surfaces (`#fefefe` only); load Tailwind CDN with inline config; add a modal by default; use inline SVGs or raster images
