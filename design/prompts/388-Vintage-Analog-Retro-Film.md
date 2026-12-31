# THEME: Vintage Analog / Retro Film
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: warm, nostalgic, slightly playful analog film aesthetic; Super 8, VHS, Polaroid, cassette-era camcorder
- brand: REWIND (photo & video app emulating vintage analog film stocks); English copy; photos via `https://picsum.photos/seed/<seed>/<w>/<h>` with descriptive `alt`

## TOKENS
- light: default; `--primary:#4A7B7C` (muted teal; darken toward `#3E6869` on cream button labels if needed for AA), `--secondary:#D4A574` (warm sepia), `--accent:#E8B4B8` (soft pink), `--bg-primary:#F5E6C8` (faded cream), `--bg-secondary:#FCF3DF` (vintage paper), `--text-primary:#2E241B`, `--text-secondary:#6B5B49`, `--text-success:#3E6B4F`, `--text-error:#A8442F`, `--border-default:rgba(46,36,27,.25)`, `--border-error`, `--border-success`, `--leak-orange:#E8875A`, `--leak-pink:#E8B4B8`, `--img-sepia:.3`, `--img-saturation:.8`; use `#fefefe` for polaroid frames only, never `#ffffff`
- dark: `@media (prefers-color-scheme: dark)` & `html.dark`; `--bg-primary:#171210`, `--bg-secondary:#231B15`, `--text-primary:#F5E6C8`, `--text-secondary:#C9B69C`, `--primary:#7FB0B1`, `--secondary:#E2BC8D`, `--accent:#EFC3C7`, `--text-success:#93C39E`, `--text-error:#E8917F`, `--border-default:rgba(245,230,200,.22)`; slightly higher grain opacity; retuned `--img-sepia` / `--img-saturation`
- shape: `--radius-sm:2px`, `--radius-md:4px`, `--radius-lg:8px`; `--shadow-sm`, `--shadow-md` (soft warm-tinted shadows from text color at low alpha); `--spacing-gap`; `--z-dropdown:100`, `--z-modal:1000`, `--z-toast:1100`, `--z-grain:2000` (`pointer-events:none` above all)
- motion: `--transition-fast:150ms`, `--transition-normal:300ms`, `--ease-standard:cubic-bezier(.4,0,.2,1)`; grain jitter via `steps()`, VHS tracking sweep ~7s, light-leak 10-14s loops, polaroid shake ~0.4s (`+-1.5deg`, ~2px translate -> `0deg`), `.reveal` -> `.is-visible` (`opacity:0->1`, `translateY(16px)->0`, `--reveal-delay` stagger); disable all under `@media (prefers-reduced-motion: reduce)`

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Bebas Neue'` (headlines), `--font-base:'Inter'` (body), `--font-mono:'Courier Prime'` (labels, timestamps, VHS overlay, step numbers), optional `'Caveat'` (handwritten polaroid captions)
- scale: fluid `clamp()` display & body sizing; `scroll-margin-top` on anchored sections
- icons: Google Material Symbols Rounded (`movie`, `photo_camera`, `videocam`, `tune`, `cassette`, `star`, `check`, `close`, `menu`, `expand_more`, `play_arrow`, `dark_mode`, `light_mode`, `check_circle`, `error`, `mail`); sole inline SVG allowed is 1 hidden `<svg>` with `feTurbulence` `id="grain-filter"`

## COMPONENT OVERRIDES
- btn: `.btn--primary` teal fill + cream label; `.btn--secondary` sepia outline; `.btn--ghost`; `.btn--danger` faded brick red (distinct in both themes); loading uses animated CSS border circle or rotating Material Symbol
- card: `.polaroid` uses `#fefefe` surface, thick bottom border (`padding-bottom` 3-4x sides), `--shadow-sm`, alternating `-2deg`/`2deg` rotations, `--font-mono` or Caveat caption; `:hover` triggers shake keyframe then straightens to `0deg` + optional idle float (reduced-motion falls back to shadow-only)
- other: hand-written custom CSS in `style.css` (`Tokens -> Base/Reset -> Layout -> Components -> Vintage Effects -> Utilities`); `.grain-overlay` fixed full-viewport (`z-index:var(--z-grain)`, opacity `0.05-0.12`, higher in dark); `.light-leak` blurred `--leak-orange`->`--leak-pink` gradients; image-only filter `sepia(var(--img-sepia,.3)) saturate(var(--img-saturation,.8)) contrast(1.05)`; optional "Watch the reel" modal (otherwise secondary hero CTA smooth-scrolls to How It Works); single-open FAQ accordion via `script.js`

## SECTIONS
- header: sticky; skip link, `"REWIND"` wordmark (Bebas Neue + `cassette` icon), nav (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, `"Get the app"` CTA, mobile hamburger (`menu`/`close`)
- hero: badge `"EST. 1978 - NOW IN 4K"`, `h1` with red/cyan `text-shadow` chromatic aberration, subcopy, `"Start your first roll"` primary CTA + secondary CTA, 2-3 rotated polaroids (picsum + handwritten captions), `.light-leak`, <=8% opacity `repeating-linear-gradient` scanlines, ~7s `skewX`/`translateX` VHS tracking band, blinking `"REC ●"` + Courier Prime timestamp, trust line `"Loved by 40,000 weekend photographers"`
- features: 3 cards (`"Super 8 Grain"`, `"VHS Tracking Mode"`, `"Polaroid Borders"`), Material Symbol, benefit copy, hover lift, `:focus-within` highlight
- how_it_works: 3 steps (`01`/`02`/`03` Courier Prime) with dashed connector on desktop (stacked mobile): `"Shoot or upload"` -> `"Pick your film stock"` -> `"Develop & share"`
- testimonials: 3 polaroid-framed quotes, alternating rotations, `star` icons, real names/roles, caption attributions
- pricing: 3 tiers (`"Single Roll"` Free, `"Double Feature"` `$9/mo` `"Most Popular"` badge & elevated desktop, `"Director's Cut"` `$19/mo`); `check` icon lists, tier CTAs, monthly/yearly `role="switch"` (`aria-checked`, brief fade price swap, `aria-live` announcement, yearly discount note), fine print
- faq: 5-6 items (film stocks, export quality, devices, refunds, privacy); single-open accordion with rotating `expand_more`
- cta: large display headline, `.light-leak` bg, `.input-group` email capture (Loading -> Success with `check_circle` + `aria-live`), privacy microcopy
- footer: columns (Product, Company, Support: About, Press Kit, Help Center, Privacy, Terms), Material Symbol social icons, JS-set copyright year, `"Made with analog love"`

## DO / DONT
- do: apply `localStorage` theme (`prefers-color-scheme` fallback) as first action in `script.js`; darken primary teal toward `#3E6869` if needed for AA button text; keep `.grain-overlay` `pointer-events:none` & AA-safe
- dont: use inline CSS, Tailwind/CDN utilities, or any inline SVG beyond `#grain-filter`; use `#ffffff`; apply sepia/desaturation filters to text containers
