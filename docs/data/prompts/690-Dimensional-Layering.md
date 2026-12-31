# THEME: Dimensional Layering
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Modern spatial depth aesthetic; z-index stacking (4 content layers), overlapping cards, 4-level elevation shadow scale, floating elements, scroll parallax (`perspective` stage + rAF `translate3d`), backdrop blur with `@supports` opaque fallbacks, clear spatial hierarchy
- brand: 1 coherent fictional SaaS product (suggested: spatial presentation/storytelling platform); realistic English copy; pure hand-written CSS in `@layer reset, tokens, base, layout, components, utilities`; BEM naming only (`.card`, `.card--featured`, `.card__title`, `.hero__layer`, `.faq__trigger`, `.input-group__error`); `localStorage` key `"theme"`

## TOKENS
- light: `color-scheme:light`; `--bg-primary:#fefefe` (zero-pure-white implementation of `#FFFFFF`); `--bg-secondary:#F5F5F5`; `--bg-elevated:#fefefe`; `--text-primary:#14161F`; `--text-secondary:#555B6E`; `--text-success:#15803D`; `--text-error:#B3261E`; `--border-default:#E0E0E0`; `--border-success:#15803D`; `--border-error:#B3261E`; `--primary:#4F46E5`; `--primary-hover:#4338CA`; `--primary-contrast:#F7F7FF`; `--secondary:#7C3AED` (top-layer highlights/glows); `--shadow-sm:0 1px 2px rgba(20,22,31,.06), 0 1px 3px rgba(20,22,31,.08)`; `--shadow-md:0 2px 4px rgba(20,22,31,.06), 0 6px 12px rgba(20,22,31,.08)`; `--shadow-lg:0 6px 12px rgba(20,22,31,.07), 0 16px 32px rgba(20,22,31,.10)`; `--shadow-xl:0 12px 24px rgba(20,22,31,.10), 0 32px 64px rgba(20,22,31,.16)`; `--focus-ring:0 0 0 2px var(--bg-primary), 0 0 0 4px var(--primary)`
- dark: `@media (prefers-color-scheme: dark)` + `:root.dark` (`color-scheme:dark`): `--bg-primary:#0B0D13`; `--bg-secondary:#141826`; `--bg-elevated:#1A1F30` (elevated surfaces get lighter per level); `--text-primary:#F1F3F9`; `--text-secondary:#9AA1B5`; `--text-success:#4ADE80`; `--text-error:#F87171`; `--border-default:#262B3D`; `--primary:#9BA5FF` paired with `--primary-contrast:#0E1030` (dark text on light btn); `--secondary:#C4B5FD`; deeper black-based shadows + `inset 0 1px 0 rgba(255,255,255,.05)` top highlight for elevation legibility
- shape: `--radius-sm:8px`; `--radius-md:14px`; `--radius-lg:22px`; `--spacing-gap:clamp(1rem,3vw,1.5rem)`; `--section-padding:clamp(4rem,10vw,7rem)`; `--z-layer-1:1`; `--z-layer-2:2`; `--z-layer-3:3`; `--z-layer-4:4`; `--z-header:40`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`; mobile-first `min-width` breakpoints ~480/768/1024px
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.22,1,0.36,1)`; rAF scroll parallax (`translate3d` on `[data-parallax][data-speed]`) + `IntersectionObserver` `.is-visible` reveals; disabled under `prefers-reduced-motion` (including `translateZ` lifts, shimmer, smooth scroll)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` + `preconnect`: `Space Grotesk` -> `--font-display:'Space Grotesk', 'Inter', sans-serif`; `Inter` -> `--font-base:'Inter', system-ui, sans-serif`
- scale: fluid `clamp()` typography & spacing
- icons: Material Symbols Rounded; signature glyphs: `expand_more`, `check`, `close`

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--primary`/`--primary-contrast`), `.btn--outline`, `.btn--ghost`, plus design-system `.btn--danger` (distinct in both themes), `.btn--success`, `.btn--error`; `--radius-md`, `--font-base` 600, `:focus-visible` via `--focus-ring`, `.is-loading` (~800ms simulated submit)
- card: `.card` (elevated surface, `--border-default`, `--radius-lg`); `.elev-1`..`.elev-4` mapping shadow scale + `--z-layer-*`; hover `translateY(-2px)` + 1-level shadow bump; optional `translateZ()` lift inside `perspective` parents only; overlap via negative margins + z-index stagger (all offsets removed <768px); `.skeleton` shimmer keyframes; reusable empty-state class
- other: `.header--scrolled` (`--shadow-sm` on scroll), glass header (`backdrop-filter:blur()` + `@supports` solid fallback); `.input-group__error` (`aria-live="polite"`, `.is-valid`/`.is-invalid`); `.faq__trigger` inside `<h3>` (`grid-template-rows:0fr->1fr`, `expand_more` 180deg)

## SECTIONS
- header: sticky glass `<header>` + `<nav aria-label="Primary">`; Material icon + wordmark, links (`Features`, `How It Works`, `Pricing`, `FAQ`), 44x44 icon-only sun/moon theme toggle, CTA btn; mobile hamburger disclosure at `--z-dropdown` (focus returns to trigger on close)
- hero: `.hero__stage` (`perspective:1000px-1200px`, `position:relative`); 3+ decorative bg layers (gradient planes, floating orbs, subtle grid; `aria-hidden="true"`, `--z-layer-1/2`, `data-parallax` + `data-speed`); foreground card at `--z-layer-4` + `--shadow-xl` (`<h1>`, subcopy, `.btn--primary` -> Pricing + `.btn--outline` -> How It Works, trust microcopy); floating stat chips overlapping card edges lifting via `translateZ()` on hover
- features: 3 cards in staggered overlapping deck (vertical offsets + z-stagger, elevations `md`/`lg`/`xl`, collapses to clean column <768px); elevated Material icon chip, `<h3>`, copy, "Learn more" + arrow icon (`:focus-within` highlight)
- how_it_works: 3 step cards with progressive elevation (`sm -> md -> lg`); floating numbered badge chips overlapping top edge (higher z layer); optional `aria-hidden` depth connector (hidden mobile)
- testimonials: 3 cards with staggered vertical offsets; featured middle card uses glass style (translucent + `backdrop-filter:blur()` + `@supports` opaque fallback); CSS gradient monogram avatar chips overlapping top edge; decorative quote icon, name + role in `--text-secondary`
- pricing: 3 tiers; middle tier `--z-layer-3`, `--shadow-xl`, slight overlap/scale, floating "Most popular" badge overlapping border; `check` for included, `close` + muted text for excluded; `.btn--primary` on featured / `.btn--outline` on others (with `.is-loading` -> success on click)
- faq: accordion of `.card` items at `.elev-1`; `<h3>` > `.faq__trigger` + `.faq__panel`
- cta: full-width elevated glass panel (`--z-layer-3`, `--shadow-xl`, `backdrop-filter:blur()` + `@supports` fallback) slightly overlapping section boundaries (responsive-safe), decorative accent shape behind at `--z-layer-1`, `<h2>`, copy, email form, privacy microcopy
- footer: layered top edge sliding under previous section (z-index/margin overlap); brand blurb + 2-3 link groups (`Product`, `Company`, `Support`/`Legal`), Material social links with distinct `aria-label` + hover elevation, copyright bar

## DO / DONT
- do: source every `z-index` from `--z-*` variables; ensure elevated dark surfaces get lighter (`#0B0D13` -> `#141826` -> `#1A1F30`) + top `inset 0 1px 0 rgba(255,255,255,.05)`; collapse all negative-margin overlaps & parallax offsets <768px; define `.btn--danger` in both themes
- dont: never hardcode raw `z-index` in component rules; never add a pricing billing toggle; never pair light `--primary:#9BA5FF` with light text in dark mode; never animate layout properties in parallax (transform-only)
