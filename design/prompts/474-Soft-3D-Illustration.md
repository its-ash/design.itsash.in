# THEME: Soft 3D Illustration
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: `claude-artisan/morphism` (claymorphism, 2020-present); soft 3D render / Spline 3D / claymation UI; matte pastel materials, ambient occlusion, floating isometric-ish scenes paired with flat UI chrome; raised surfaces read as molded clay (matte pastel gradient + dual shadow: white highlight top-left, lavender shadow bottom-right); reference Spline showcase, Stripe/Vercel 3D scenes
- brand: Invent one coherent fictional product (e.g., collaborative 3D design/prototyping platform); English copy; no lorem ipsum

## TOKENS
- light: `--primary: #6d5ae6`; `--secondary: #ff9e7d`; `--accent: #ff9e7d`; `--mint: #7be0c4`; `--bg-primary: #eef1fb`; `--bg-secondary: #fefefe` (never `#ffffff`, including clay gradient top stop); `--surface-strong: #f6f4ff`; `--text-primary: #2d2a45`; `--text-secondary: #6b6690`; `--text-success: #0e7a5f` (darkened mint, AA on light); `--text-error: #e5484d`; `--border-default: #dcd9f2`; `--border-error: #e5484d`; `--border-success: #7be0c4`; `--clay-gradient: linear-gradient(160deg, #fefefe 0%, #f3f1ff 60%, #e9e5ff 100%)`; `--relief-highlight: rgba(255,255,255,.9)`; `--relief-shadow: rgba(151,143,199,.32)`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` on `html` (`.dark` wins); `--bg-primary: #211e33`; `--bg-secondary: #2b2847`; `--surface-strong: #322e52`; `--text-primary: #f1efff`; `--text-secondary: #a8a2cf`; `--primary: #9d8dff`; `--secondary`/`--accent`: `#ffb397`; `--mint: #8bead0`; `--text-success: #7be0c4`; `--text-error: #ff8a8f`; `--border-default: rgba(255,255,255,.12)`; `--clay-gradient: linear-gradient(160deg, #37335c 0%, #2c2949 60%, #25223d 100%)`; deepened dual shadows (bottom-right toward black, top-left faint rim `rgba(255,255,255,.07)`); verify AA contrast
- shape: `--radius-sm: 16px`; `--radius-md: 24px`; `--radius-lg: 32px`; `--radius-pill: 999px`; `--shadow-sm: 6px 6px 14px rgba(151,143,199,.28), -4px -4px 12px rgba(255,255,255,.85)`; `--shadow-md: 10px 10px 24px rgba(151,143,199,.32), -6px -6px 18px rgba(255,255,255,.9)`; `--shadow-lg: 16px 16px 40px rgba(151,143,199,.36), -10px -10px 26px rgba(255,255,255,.95)`; `--shadow-inset-hi: inset 2px 2px 4px rgba(255,255,255,.9), inset -2px -2px 6px rgba(151,143,199,.25)`; `--spacing-gap: 24px`; `--space-1: 4px` to `--space-24: 96px`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`
- motion: `--transition-fast: 150ms`; `--transition-normal: 250ms`; `--ease-standard: cubic-bezier(0.2,0,0,1)`; `--ease-entrance: cubic-bezier(0,0,0,1)`; `--ease-exit: cubic-bezier(0.3,0,1,1)`; hero clay float `translateY(+-8px)` 6-8s ease-in-out infinite with staggered delays; IntersectionObserver scroll reveals; disable floats/transforms/reveals under `prefers-reduced-motion: reduce`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts (`preconnect`) `Quicksand` (500-700) bound to `--font-display`, `Inter` (400-700) bound to `--font-sans`
- scale: `--text-xs: .75rem` through `--text-5xl: 4rem`; fluid `clamp()` scaling
- icons: Google Material Symbols Rounded variant exclusively (`menu`, `star`, `check_circle`, `expand_more`, sun/moon); no raw inline SVGs, local files, or emoji-as-icons

## COMPONENT OVERRIDES
- btn: `.btn` (`--radius-pill`, `--clay-gradient`, `--shadow-sm`, 600 weight, 44x44px min); `.btn--primary` (`linear-gradient(160deg, var(--primary) 0%, #5a46d1 100%)`, white text), `.btn--ghost` (transparent, primary text), `.btn--danger`; hover `translateY(-2px)` + `--shadow-md`; focus-visible `outline: 2px solid var(--primary); outline-offset: 3px`; active `scale(0.97)` + `--shadow-inset-hi` clay press
- card: `.card` (`--clay-gradient`, `--radius-lg`, `--shadow-lg`, `padding: var(--space-6)`); `.card--skeleton` shimmer; `.card--empty` with Material Symbol + guidance text
- other: `.input` (`--radius-md`, `--surface-strong`, `--shadow-inset-hi`, borderless; focus `0 0 0 3px color-mix(in srgb, var(--primary) 30%, transparent)`); `.badge` (inline-flex, `--text-xs`, `padding: .3em .9em`, `--radius-pill`, `--mint` bg, `#14332a` text, `--shadow-sm`); `.icon-tile` (`--radius-md`, `--clay-gradient`, `--shadow-sm`, `--primary` icon); framework-free custom CSS (no Tailwind, no build step); strict BEM everywhere (`.btn--primary`, `.card__title`, `.nav__link`, `.faq__item`, `.input-group`); no modal unless strictly necessary

## SECTIONS
- header: sticky floating `.nav` pill (`--clay-gradient`, `--shadow-md`, `gap: var(--space-4)`), wordmark + Material Symbol, smooth-scroll links (`scroll-margin-top`), sun/moon toggle, primary CTA; mobile `menu` -> `--z-dropdown` panel; sections use eyebrow badge + `h2` + lede (`--space-24` desktop / `--space-12` mobile padding)
- hero: 2-col flex (stacks on mobile); left: mint `.badge`, `h1` (`--font-display`, `--text-4xl`/`--text-5xl`), subheadline, `.btn--primary` + `.btn--ghost`; right: pure-CSS floating clay scene of 3-5 abstract objects (orbs, blobs, rounded tiles, miniature clay UI card) using `border-radius` + `--clay-gradient` + dual shadows + staggered float animations + soft radial glow (primary/accent low alpha); no external images
- features: 3 `.card`s in row (col on mobile); `.icon-tile` + distinct Material Symbol + `h3` + `--text-secondary` copy
- how_it_works: 3 steps with numbered clay circle/pill badge (`--clay-gradient`, bold number), `h3`, short copy; CSS dashed connector on desktop (hidden on mobile)
- testimonials: 3 `.card`s with quote, 5 `star` icons (`aria-hidden` + sr-only "Rated 5 out of 5"), pure-CSS clay-circle initials avatar (no photos), name + role
- pricing: 3 equal-height `.card` tiers (`align-items: stretch` justified in CSS comment); middle tier featured with stronger shadow/scale, "Most popular" `.badge`, `.btn--primary`; feature lists with mint `check_circle` icons
- faq: 4-6 accordions (`h3` > `button[aria-expanded][aria-controls]`, rotating `expand_more` chevron, CSS open/close transition)
- cta: full-width clay panel (`--radius-lg`, floating clay accents), centered col (`h2`, supporting line, `.input-group` email capture + `.btn--primary` submit with loading/mint-check success/error `aria-live` feedback)
- footer: multi-col flex; brand block (logo, one-liner, 44px Material Symbol social buttons), 3 link cols (Product, Company, Resources), bottom bar copyright + back-to-top link

## DO / DONT
- do: replace every `#ffffff` fill with `#fefefe` including clay gradient top stop; validate both light & dark AA contrast; use pure-CSS clay geometry & shadows
- dont: no Tailwind or build step; no modals; no pure `#ffffff`; no inline SVGs, local icons, emoji icons, or external hero/avatar images; no lorem ipsum
