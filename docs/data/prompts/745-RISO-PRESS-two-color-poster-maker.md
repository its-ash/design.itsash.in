# THEME: RISO PRESS - two-color poster maker
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s digital risograph studio + Glassmorphism; warm paper, ink blacks, two loud signature inks (Fluorescent Pink x Riso Blue), overprint blend modes, paper grain, misregistration shadows
- brand: RISO PRESS; two-color poster maker; English copy; pure CSS poster compositions (no external/hotlinked images)

## TOKENS
- light: default; `--primary:#26241f`; `--primary-contrast:#f5f2e9`; `--secondary:#e8e4d8`; `--bg-primary:#e8e4d8` (warm paper); `--bg-secondary:#f5f2e9` (`#fefefe` for poster paper inside frames); `--text-primary:#26241f`; `--text-secondary:#524c3f`; `--text-success:#176b40`; `--text-error:#b3261e`; `--border-default:rgba(38,36,31,0.16)`; `--border-success:#176b40`; `--border-error:#b3261e`; `--riso-ink-1:#ff48b0` (Fluorescent Pink); `--riso-ink-2:#0078bf` (Riso Blue); `--gradient-riso:linear-gradient(135deg,var(--riso-ink-1),var(--riso-ink-2))`; `--glass-bg:rgba(245,242,233,0.55)`; `--glass-bg-strong:rgba(245,242,233,0.78)`; `--glass-border:rgba(255,255,255,0.45)`; `--glass-highlight:rgba(255,255,255,0.65)`; `--focus-ring:0 0 0 3px rgba(0,120,191,0.45)`
- dark: `.dark` + `@media (prefers-color-scheme:dark)` + `.light` override class, `localStorage("riso-theme")`; `--primary:#e8e4d8`; `--primary-contrast:#26241f`; `--secondary:#26241f`; `--bg-primary:#1d1b17`; `--bg-secondary:#26241f`; `--text-primary:#e8e4d8`; `--text-secondary:#b3ab99`; `--text-success:#7fd6a4`; `--text-error:#ff9a8a`; `--border-default:rgba(232,228,216,0.16)`; `--border-success:#7fd6a4`; `--border-error:#ff9a8a`; `--glass-bg:rgba(38,36,31,0.55)`; `--glass-bg-strong:rgba(38,36,31,0.80)`; `--glass-border:rgba(232,228,216,0.14)`; `--glass-highlight:rgba(232,228,216,0.08)`; `--riso-ink-2:#3fa9f5`; `--shadow-sm:0 1px 2px rgba(0,0,0,0.40)`; `--shadow-md:0 10px 30px rgba(0,0,0,0.50)`; `--focus-ring:0 0 0 3px rgba(255,72,176,0.50)`
- shape: `--radius-sm:8px`; `--radius-md:14px`; `--radius-lg:24px`; `--shadow-sm:0 1px 2px rgba(38,36,31,0.10)`; `--shadow-md:0 10px 30px rgba(38,36,31,0.14)`; `--spacing-gap:1.5rem`; `--container-max:72rem`; `--z-grain:90`; `--z-dropdown:100`; `--z-modal:1000`; `--z-toast:1100`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; `IntersectionObserver` scroll reveals gated under `html.js` so content stays visible without JS

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`: `Syne` (700, 800, `--font-display`, misregistration `text-shadow` e.g. `3px 3px 0 rgba(255,72,176,0.6)`), `Inter` (400, 500, 600, `--font-base`), `Space Mono` (400, 700, `--font-mono`, eyebrows/labels only)
- scale: fluid `clamp()` sizing; poster previews use ISO `aspect-ratio:1 / 1.414`
- icons: Google Material Symbols Rounded (`print`, `dark_mode`, `light_mode`, `menu`, `close`, `palette`, `grain`, `download`, `star`, `check`, `check_circle`, `error`, `expand_more`, `print_disabled`, `mail`, `public`)

## COMPONENT OVERRIDES
- btn: `.btn--primary`, `.btn--glass`, `.btn--ghost`, `.btn--danger` (error border + error text); guard hover styles with `@media (hover:hover)`; `.is-loading` uses CSS `::after` border spinner in `currentColor`
- card: `.card--glass` (`background:var(--glass-bg); border:1px solid var(--glass-border); backdrop-filter:blur(16px) saturate(140%)`, `-webkit-backdrop-filter`, `@supports not` `var(--glass-bg-strong)` fallback), `.card--featured`, `.skeleton` shimmer, `.empty-state` (`print_disabled` + guidance)
- other: hand-written custom CSS (NO Tailwind/CDN CSS); BEM only; global `body::after` grain overlay (`inset:0; pointer-events:none; z-index:var(--z-grain); opacity:0.06` light / `0.08` dark) using SVG `feTurbulence` data-URI inside `style.css` ONLY; `.poster` (`#fefefe` paper, `1 / 1.414`, `--radius-sm`, 2-3 CSS circles/arcs/halftone radial-gradient shapes in pink/blue with `mix-blend-mode:multiply` light / `screen` dark + `Syne` wordmark, slight tilt that straightens on hover); `.lightbox` modal (triggered by hero poster `<button>`s, `hidden` on close) includes `"Shuffle inks"` button showing `.skeleton` poster before random two-ink composition + `--z-toast` notification

## SECTIONS
- header: sticky glass bar (`--z-dropdown`); `print` icon + `"RISO PRESS"` (`Syne` 800); nav links (Features, How It Works, Testimonials, Pricing, FAQ); theme toggle; `.btn--primary` `"Start printing"`; mobile hamburger (`menu`/`close`) glass dropdown
- hero: `Space Mono` eyebrow `"TWO-COLOR POSTER MAKER"`; `Syne` 800 `h1` with misregistration `text-shadow`; subcopy; `.btn--primary` `"Start printing"` (lightbox) + `.btn--glass` `"See how it works"` (`#how-it-works`); cluster of 3 tilted CSS `.poster` `<button>` previews (open lightbox); 2 `aria-hidden` radial-gradient pink/blue drifting blobs (`blur(80px)`) behind hero; full-width marquee strip below hero (`"TWO INKS · OVERPRINT · GRAIN · PAPER TEXTURE ·"`, duplicated `aria-hidden` track, pauses on hover)
- features: 3 glass cards (`palette`, `grain`, `download`): `"True overprint engine"`, `"Grain & misregistration, built in"`, `"Print-ready exports"`
- how_it_works: 3-step Grid: oversized `01/02/03` numerals in riso inks + dashed connector line (`Pick your two inks -> Compose on the grid -> Export print-ready files`)
- testimonials: 3 cards (`blockquote`/`cite`), 5 `star` ratings with accessible text alt, initials avatar in riso-gradient circle
- pricing: 3-tier Grid: `"Sheet"` (free), `"Studio"` (featured: `padding-box` gradient border + `"MOST POPULAR"` badge + `.btn--primary`), `"Press"` (team); `check` feature lists; `.btn--glass` on non-featured
- faq: 5 accordion items (what risograph printing is, real printer needed, export formats, two-color limits, commercial use/refunds); `grid-template-rows:0fr->1fr`; `expand_more` 180deg rotation
- cta: large glass panel over riso-gradient blob; `"Ready to make some noise?"`; email `.input-group` (loading -> confirmation, `aria-live`)
- footer: brand blurb; cols (Product, Resources, Company); `mail`/`public` contact links (`aria-label`s); copyright; `"Back to top"` link

## DO / DONT
- do: switch overprint `mix-blend-mode` from `multiply` (light) to `screen` (dark); keep `feTurbulence` SVG strictly as CSS background data-URI in `style.css`; verify AA contrast if riso inks tint text
- dont: never use `#ffffff` for page bg (`#fefefe` poster paper only); never use `--gradient-riso` for body text; never use `alert()`, brand-logo SVGs, Tailwind, or external images
