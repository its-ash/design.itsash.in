# THEME: Stonepunk
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Prehistoric punk (2000s-present); stone, bone, and wood "tech", cave-painting motifs, retrofuturist humor (The Flintstones, The Croods); primary surfaces read as hewn rock via `--shadow-carve` + `--daub-texture` + chipped radii + 2px borders.
- brand: Coherent invented Stonepunk toolkit/logistics/workflow product in English with anachronistic-tech humor; zero lorem ipsum.

## TOKENS
- light: `--bg-primary:#d8c9a8` (parchment sand); `--bg-secondary:#cabb96` (hewn surface); `--bg-strong:#b8a67d`; `--text-primary:#2c2013` (char ink); `--text-secondary:#52422b` (muted umber); `--text-on-primary:#f4e9cf`; `--primary:#8a3b1f` (kiln rust); `--secondary:#4a6b4a` (moss); `--ochre:#b5772b`; `--char:#2c2013`; `--border-default:#7a6242`; `--border-success:#4a6b4a`; `--border-error:#9a2b16`; `--text-success:#3d5a3d`; `--text-error:#9a2b16`; `--daub-texture:repeating-linear-gradient(115deg,rgba(44,32,19,0.06) 0 2px,transparent 2px 6px)`; `--char-mark:linear-gradient(180deg,rgba(44,32,19,0.08),transparent 60%)`
- dark: `@media (prefers-color-scheme: dark)` + `html.dark` (class wins, key `stonepunk-theme`); `--bg-primary:#1f1710`; `--bg-secondary:#2c2013`; `--bg-strong:#3b2c1c`; `--text-primary:#f2e8d0`; `--text-secondary:#c7b58e`; `--primary:#d06a3a` (torch rust); `--text-on-primary:#241a10`; `--secondary:#8fb08c`; `--ochre:#d18f3e`; `--char:#f2e8d0` (bone chalk); `--border-default:#5a4a33`; `--border-success:#8fb08c`; `--border-error:#e58a74`; `--text-success:#9ccf9c`; `--text-error:#e58a74`; `--shadow-carve:inset 0 2px 3px rgba(0,0,0,0.6),inset 0 -1px 0 rgba(244,233,207,0.12)`; `--daub-texture:repeating-linear-gradient(115deg,rgba(244,233,207,0.05) 0 2px,transparent 2px 6px)`
- shape: `--radius-sm:2px`; `--radius-md:5px`; `--radius-lg:9px` (optional asymmetric `9px 7px 10px 6px`); `--radius-pill:999px`; `--shadow-sm:0 2px 3px rgba(44,32,19,0.35)`; `--shadow-md:0 5px 10px rgba(44,32,19,0.4)`; `--shadow-lg:0 12px 22px rgba(44,32,19,0.45)`; `--shadow-carve:inset 0 2px 3px rgba(44,32,19,0.4),inset 0 -1px 0 rgba(255,247,224,0.15)`; `--spacing-gap:24px`; `--z-header:40`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`; breakpoints `480px`/`768px`/`1024px`
- motion: `--transition-fast:120ms`; `--transition-normal:240ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; cross-fade `background-color`/`color` on theme swap

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Roboto Slab` (400/700, `--font-base`, `Rockwell, Georgia, serif` fallback only); `Rock Salt` (400, `--font-display`, `Kalam` 400/700 fallback, cursive); `Courier Prime` (400/700, `--font-mono`, `ui-monospace, monospace`)
- scale: fluid `clamp()` on display sizes; `--font-display` bold on buttons and badges
- icons: Google Material Symbols (Rounded): `construction`, `handyman`, `hammer`, `fireplace`, `forest`, `terrain`, `cabin`, `camping`, `history_edu`, `rocket_launch`, `front_hand`, `check`, `close`, `expand_more`, `dark_mode`, `light_mode`, `mail`, `send`

## COMPONENT OVERRIDES
- btn: `--font-display` bold; `:focus-visible` `outline:3px solid var(--secondary); outline-offset:2px`; `:active` `scale(0.97)` (overrides ref `translateY(0)`); hover `translateY(-1px)`; `.btn--primary` (rust slab, `--text-on-primary`), `.btn--ghost`, `.btn--danger`, `.btn--lg`; `.is-loading`/`.is-disabled`/`.is-success`/`.is-error`
- card: `--bg-secondary` + `--daub-texture`, 2px `--border-default`, `--radius-lg`, `--shadow-md` + `--shadow-carve`, padding `--space-6`; `:focus-within` border `--ochre`; `.card--skeleton` shimmer; `.card--empty`
- other: `.input` carved inset + ochre focus ring via `color-mix`, `.form-group` + `.is-valid`/`.is-invalid` + `.form-group__error` (`aria-live="polite"`); ochre `.badge` in `--font-display`; `.nav` carved slab with ochre link underlines

## SECTIONS
- header: sticky carved `.nav`, `--font-display` wordmark + Material Symbol, links (Features, How It Works, Pricing, FAQ) wrapping on mobile (or accessible disclosure), icon-only `light_mode`/`dark_mode` toggle
- hero: flex row (copy + CSS-only cave-painting panel `aria-hidden="true"` `pointer-events:none` with ochre daub band, `front_hand` glyphs, pseudo-element motifs, carved frame) -> column on mobile; `.badge` ("Now with 100% more wheel"), `--font-display` `<h1>`, `--text-secondary` subhead, `.btn--primary.btn--lg` + `.btn--ghost` smooth-scroll CTAs, `--font-mono` stats row
- features: 3 `.card` items, Material Symbol in carved stone chip, `<h3>`, copy, "Learn more" link (`:focus-within`)
- how_it_works: 3 steps in flex row connected by dashed "rope" CSS border/pseudo-element (vertical on mobile); `--font-mono` `01`/`02`/`03` in carved stone disc, Material Symbol, `<h3>`, copy
- testimonials: 3 quote cards; stone-disc `--font-display` initials avatars (zero images), quote, name + role, ochre quote glyph
- pricing: 3 `.card--pricing` tiers; middle elevated + ochre `.badge` ("Most Popular") + `.btn--primary` (outer `.btn`); `--font-mono` prices ("per moon"), `check` lists, "carved in stone" guarantee; CTAs demo full button states
- faq: 5-6 Q&As (`<button aria-expanded>` + region or styled `<details>/<summary>`), `grid-template-rows:0fr -> 1fr`, rotating `expand_more`
- cta: full-width inverted slab (light: `--char` bg + bone text; dark: `--bg-strong` + bone text); headline, subline, `.form-group` newsletter (`novalidate`, simulated loading -> `--text-success` swap)
- footer: `--bg-secondary` + `--daub-texture` + `--shadow-carve`; 2-3 columns (Product, The Tribe, Cave Legal), 44px Material Symbol social buttons, humorous copyright, repeated key nav links

## DO / DONT
- do: author clean framework-free BEM CSS; add `scroll-margin-top` on sections; build all cave motifs/textures with CSS gradients, pseudo-elements, and Material Symbols
- dont: use any external or raster images; use `#ffffff` pure white (`#fefefe` max if needed); use emoji-as-icons or inline SVGs; add unrequested modals, chat widgets, or cookie banners
