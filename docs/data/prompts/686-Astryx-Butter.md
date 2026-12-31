# THEME: Astryx Butter
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: warm golden, playful, premium "2026 Meta" aesthetic; blue-on-gold contrast; CSS-only atmosphere (soft warm radial glows, golden band surfaces, blue accent chips, subtle playful badge rotations, warm-tinted shadows); no external images
- brand: "Astryx Butter" (fictional golden butter / food-lifestyle brand); all copy in English; BEM naming only (`block__element--modifier`); optional Tailwind CDN or custom CSS (`@layer`/`@apply`) mapped 1:1 to tokens; `localStorage` key `astryx-theme`

## TOKENS
- light: `--primary:#E2A400` (gold); `--primary-bright:#FBCE03` (hero/CTA band surfaces); `--primary-dark:#D69804` (pressed/hover on gold); `--secondary:#0064E0` (blue accent, links/emphasis); `--secondary-light:#2694FE`; `--bg-primary:#FFF9EC` (warm butter-white page, never `#ffffff`); `--bg-secondary:#FFFDF2` (card surface); `--text-primary:#241A00` (deep warm brown, pairs with all light/gold surfaces); `--text-secondary:#6E5B1F`; `--text-on-primary:#241A00` (text on gold buttons/surfaces); `--text-on-secondary:#FFFFFF` (text on blue buttons); `--text-success:#1E7B34`; `--text-error:#B3261E`; `--border-default:#E9D8A6`; `--border-error:#B3261E`; `--border-success:#1E7B34`; native `accent-color:var(--secondary)`
- dark: `.dark` + `@media (prefers-color-scheme: dark)` overrides: `--bg-primary:#1A1408`; `--bg-secondary:#251D0D`; `--text-primary:#FFF6D6`; `--text-secondary:#D6C289`; `--secondary:#2694FE`; `--text-on-secondary:#071A33`; `--text-success:#7BD88F`; `--text-error:#FFB4A6`; `--border-default:#463817`; `--border-error:#FFB4A6`; `--border-success:#7BD88F`; gold tokens & `--text-on-primary:#241A00` unchanged (gold surfaces always keep dark text)
- shape: `--radius-sm:8px`; `--radius-md:12px`; `--radius-lg:24px`; `--shadow-sm:0 2px 8px rgba(43,31,0,0.08)`; `--shadow-md:0 10px 28px rgba(43,31,0,0.14)`; `--spacing-gap:1.5rem`; `--z-dropdown:1000`; `--z-modal:2000`; `--z-toast:3000`; container ~1152px; breakpoints ~640/768/1024px
- motion: `--ease-standard:cubic-bezier(0.24,1,0.4,1)`; `--transition-fast:175ms cubic-bezier(0.24,1,0.4,1)`; `--transition-normal:410ms cubic-bezier(0.24,1,0.4,1)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`: `Outfit` (400,500,600,700) -> `--font-base` (all body/UI); `Sarina` (400, cursive) -> `--font-display` (ONLY hero headline, section display accents, "Astryx" wordmark, "Most Popular" badge; never body/buttons/labels)
- scale: fluid `clamp()` typography; 1 `<h1>` (hero), logical `h2`/`h3` hierarchy
- icons: Material Symbols Rounded (`<span class="material-symbols-rounded" aria-hidden="true">`); signature glyphs: `bakery_dining`, `restaurant`, `bolt`, `star`, `check`

## COMPONENT OVERRIDES
- btn: `.btn` + `.btn--primary` (gold bg + `--text-on-primary`), `.btn--secondary` (blue bg + `--text-on-secondary`), `.btn--ghost` (transparent + 2px `--border-default`), `.btn--danger`, `.btn--loading` (CSS border spinner in `currentColor`, stable width), `.btn--success`/`.btn--error`; `--radius-sm`; hover `filter:brightness(1.06)` + `--shadow-sm`; focus `outline:2px solid var(--secondary); outline-offset:2px`
- card: `.card` + `.card--featured`, `.card--skeleton` (shimmer `@keyframes`); `--bg-secondary`, 1px `--border-default`, `--radius-md`, `--spacing-gap`; hover `translateY(-2px)` + `--shadow-md` + border shifts toward gold; focus-within border `--primary`
- other: `.theme-toggle` in header (sun/moon Google icon, `aria-pressed`, dynamic `aria-label`); `.input-group` (`.input--valid`/`.input--invalid` + `.input-group__error` `aria-live="polite"`); `.accordion__trigger` in `<h3>` (`grid-template-rows:0fr->1fr`, chevron rotates 180deg); avatar placeholders are CSS initial-letter circles (gold bg, `--text-on-primary`)

## SECTIONS
- header: sticky; warm translucent bg + `--border-default` bottom border; wordmark "Astryx Butter" (`Sarina` "Astryx", `Outfit` "Butter"), anchor nav (`Features`, `How It Works`, `Testimonials`, `Pricing`, `FAQ`), `.theme-toggle`, CTA btn; mobile keyboard-accessible (`aria-expanded` menu btn or column wrap)
- hero: full-bleed `--primary-bright` golden band with dark text; oversized playful decorative Material icons (`bakery_dining`, `restaurant`, `bolt`) as blue-accented chips or semi-transparent ornaments; `<h1>` in `--font-display` with one accent word in `--secondary`; Outfit subheadline; CTAs `.btn--secondary` (blue on gold) + `.btn--ghost` (dark border on gold); subtle reduced-motion-safe entrance
- features: 3 `.card`s in flex row (column on mobile); Material icon in golden circle, `<h3>` title, descriptive copy
- how_it_works: 3 numbered gold step markers (1,2,3) + Material icons, titles, copy; connected by CSS pseudo-element line (horizontal desktop, vertical/hidden mobile)
- testimonials: 3 `.card`s; 5 filled `star` icons each, quote, initial-letter gold avatar circle, name, role; optional subtle playful rotation (<=2deg, disabled under reduced motion)
- pricing: 3 `.card` tiers: name, large Outfit price, "per month" note, `check` feature list, CTA; middle `.card--featured` with blue `--secondary` border, slight elevation/scale, Sarina "Most Popular" badge, `.btn--secondary` CTA; side tiers use `.btn--primary`
- faq: accordion with 5-6 thematic Q&As
- cta: golden band mirroring hero; Sarina headline; email-capture `.input-group` + `.btn--primary`; submit validates -> `.input--invalid` + `aria-live` error, or `.btn--loading` (~1s) -> `.btn--success` + "You're on the list!" (`aria-live`)
- footer: deep warm surface (`#241A00`-family bg in light mode with inverted light text tokens); brand blurb, 3 link columns (`Product`, `Company`, `Support`), Material social icons, bottom bar (copyright + legal links), non-color hover/focus affordance (e.g. underline)

## DO / DONT
- do: restrict `Sarina` to hero headline, section display accents, "Astryx" wordmark, "Most Popular" badge; keep `--text-on-primary:#241A00` on gold surfaces in both modes; use `--secondary` for text links/emphasis on light/gold surfaces; persist theme in `astryx-theme`
- dont: never use `--primary` or `--primary-bright` as text on light backgrounds; never use `Sarina` on body, buttons, or labels; never use `#ffffff` page bg; never communicate state by color alone
