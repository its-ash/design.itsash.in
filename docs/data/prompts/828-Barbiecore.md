# THEME: Barbiecore
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Saturated hot/bubblegum pink everywhere, glossy plastic, glam, playful, bold sans display type, fun, femme, unapologetic (2022-present, 2023 *Barbie* film marketing); signature diagonal glossy shine (`--gloss-shine`) on every raised plastic surface + full pill radii
- brand: Invent one playful, on-brand fictional SaaS product/brand name (e.g., bold creator website-builder) used consistently; glam English copy; no lorem ipsum

## TOKENS
- light: `--color-bg` (`--bg-primary`): `#ff2e93`; `--color-surface`: `#fefefe` (exception over `#ffffff`); `--color-surface-strong` (`--bg-secondary`): `#ffd6ec`; `--color-border` (`--border-default`): `#fefefe`; `--color-text` (`--text-primary`): `#3a0021`; `--color-text-muted` (`--text-secondary`): `#7a0a45`; `--color-primary` (`--primary`): `#ff0080`; `--color-accent` (`--secondary`): `#ffe600`; `--text-success`/`--border-success`: `#0a5c2e`; `--text-error`/`--border-error`: `#b3001b`; `--gloss-shine: linear-gradient(115deg, rgba(255,255,255,0.55) 0%, rgba(255,255,255,0) 35%)`; `#ffffff` labels ONLY at display sizes (>=24px regular / >=18.66px bold) on pink fills or dark plum; `--text-secondary` only on light surfaces or large text on `--bg-primary`
- dark: Deep plum + hot pink (`.dark` & `@media (prefers-color-scheme: dark) { :root:not(.light) }`): `--color-bg`: `#2b0018`; `--color-surface`: `#42062a`; `--color-surface-strong`: `#ff2e93`; `--color-border` (`--border-default`): `#ff8ac2`; `--color-text` (`--text-primary`): `#ffd6ec`; `--color-text-muted` (`--text-secondary`): `#ff8ac2`; `--text-success`/`--border-success`: `#7ee7a8`; `--text-error`/`--border-error`: `#ff7a8f`; `--shadow-sm: 0 4px 10px rgba(0,0,0,0.45)`, `--shadow-md: 0 10px 26px rgba(0,0,0,0.50)`, `--shadow-lg: 0 20px 46px rgba(0,0,0,0.55)`; `--gloss-shine: linear-gradient(115deg, rgba(255,255,255,0.30) 0%, rgba(255,255,255,0) 35%)`; `color-scheme: dark`; `localStorage` key `barbiecore-theme`
- shape: `--radius-sm: 12px`, `--radius-md: 20px`, `--radius-lg: 32px`, `--radius-pill: 999px`; light shadows `--shadow-sm: 0 4px 10px rgba(122,10,69,0.25)`, `--shadow-md: 0 10px 26px rgba(122,10,69,0.30)`, `--shadow-lg: 0 20px 46px rgba(122,10,69,0.34)`; `--space-1`..`--space-24` (4/8/12/16/24/32/48/64/96), `--spacing-gap: var(--space-6)`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`; `.container` `width: min(100% - 2 * var(--space-6), 1200px)`
- motion: `--transition-fast: 0.15s`; `--transition-normal: 0.3s`; `--ease-standard: cubic-bezier(0.34, 1.56, 0.64, 1)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Baloo 2` (600/700/800, `--font-display`: `'Baloo 2', 'Poppins', system-ui, sans-serif`) + `Poppins` (400/500/600/700, `--font-base`/`--font-sans`: `'Poppins', system-ui, sans-serif`); `--font-mono: ui-monospace, monospace`
- scale: `--text-xs: 0.75rem`, `--text-sm: 0.875rem`, `--text-base: 1rem`, `--text-lg: 1.125rem`, `--text-xl: 1.375rem`, `--text-2xl: 1.75rem`, `--text-3xl: 2.25rem`, `--text-4xl: 3rem`, `--text-5xl: 4rem`; Hero H1 `clamp(var(--text-3xl), 6vw, var(--text-5xl))`
- icons: Google Material Symbols Rounded (`font-variation-settings: 'FILL' 1` on `.material-symbols-rounded`): `dark_mode`, `light_mode`, `menu`, `auto_awesome`, `palette`, `rocket_launch`, `format_quote`, `star`, `check_circle`, `error`, `expand_more`, `sentiment_satisfied`

## COMPONENT OVERRIDES
- btn: Glossy pink fill (`--gloss-shine`), pill radius, `2px` white border, label `--text-primary` (`#3a0021`, AA override over source `#ffffff`); hover `translateY(-2px) scale(1.03)` + `--shadow-md`; focus `3px solid var(--color-accent)` `outline-offset: 2px`; active `scale(0.97)` (replaces `scale(1)`); `.btn--primary` (glossy pink), `.btn--secondary` (glossy `--color-surface` + plum label), `.btn--accent` (`--color-accent` yellow + plum label), `.btn--danger` (plum/deep-red + light text in light; light red + plum text in dark); `.is-loading` centered pink/white spinner; `.is-success`/`.is-error` auto-revert ~2s
- card: Glossy `--bg-secondary`, `--radius-lg`, `3px` border, `--shadow-lg`, `--gloss-shine`; hover `translateY(-2px)`; focus-within `--color-primary` border; `.card--skeleton` pink-tinted gradient shimmer; `.card--empty` (`sentiment_satisfied`)
- other: Clean custom CSS (no framework/build step); input focus yellow ring `0 0 0 3px rgba(255,230,0,0.4)`; `.toast` fixed bottom-center at `--z-toast`, auto-dismiss 4s

## SECTIONS
- header: Sticky `.nav` pill with `--font-display` wordmark, links (Features, How It Works, Pricing, FAQ), "Get Started" `.btn`, theme toggle; hamburger `<768px` at `--z-dropdown`
- hero: Full-bleed `--bg-primary`; yellow `.badge` eyebrow (plum text), H1, subheadline, `.btn--primary` + `.btn--secondary`; CSS-only glossy stacked pill product mock (`--gloss-shine`), decorative glossy orbs via `::before/::after` (`pointer-events: none`)
- features: 3 `.card`s in `minmax(260px, 1fr)` grid; glossy pink circle icons (`auto_awesome`, `palette`, `rocket_launch`), `h3`, copy
- how_it_works: 3 numbered glossy accent pills (`01`/`02`/`03`), horizontal CSS connector line on desktop / vertical mobile
- testimonials: 3 quote `.card`s with `format_quote`, 5x `star` + `.visually-hidden` "Rated 5 out of 5", initials in glossy hot-pink circle, bold name, `--text-secondary` role
- pricing: 3 tiers; middle `.pricing-card--featured` with "Most Popular" `.badge`, accent border, elevated shadow/scale on desktop, `.btn--accent`; `check_circle` feature lists
- faq: 5-6 Q&As as `<details>`/`<summary>` pill rows with rotating `expand_more`
- cta: Full-bleed glossy panel (`--color-surface-strong`), `h2`, newsletter `.input-group` -> loading >=800ms -> success + `.toast`
- footer: Dark plum band (`#3a0021` light-mode footer-scoped bg, `--color-surface-strong` text); brand blurb, secondary columns (About, Careers, Privacy, Terms, Contact), pill text social links ("Instagram", "TikTok", "Pinterest") with `aria-label`, copyright

## DO / DONT
- do: Keep `--color-*` tokens alongside semantic aliases; apply `--gloss-shine` to all raised plastic surfaces
- dont: Brand icon glyphs, inline SVGs, emoji-as-icons, body-size `#ffffff` text on hot pink, `!important` outside `prefers-reduced-motion`
