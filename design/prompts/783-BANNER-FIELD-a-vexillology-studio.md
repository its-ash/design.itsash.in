# THEME: BANNER & FIELD
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s digital Neumorphism; calm, tactile, precise, quietly animated boutique flag-maker's workshop on warm bone canvas with heraldic gold ceremony accents.
- brand: BANNER & FIELD ("Banner & Field", "Vexillology Studio", "Every flag earns its fabric."); confident, craft-proud, lightly wry English copy; pure CSS flags (no raster images, no external image requests, no inline SVG).

## TOKENS
- light: `--bg-primary: #e8e2d4` (warm bone canvas); `--bg-secondary: #efe9db` (CTA panel, footer band); `--primary: #2a2620` (deep ink); `--secondary: #8a8274` (stone, decorative fills/borders & display text >= 24px ONLY); `--text-primary: #2a2620`; `--text-secondary: #6b6355` (AA darkened stone); `--accent-gold: #a8862e`; `--accent-gold-soft: #e8dca0`; `--taupe: #b8b0a0`; `--gradient-accent: linear-gradient(135deg, #e8dca0 0%, #a8862e 100%)`; `--text-success: #3d6b47`; `--text-error: #a83a2e`; `--border-default: #d6cfbd`; `--border-success` / `--border-error` derived; `--neu-light: rgba(255,255,255,0.85)`; `--neu-dark: rgba(163,155,134,0.5)`; `--shadow-neu-raised: 8px 8px 16px var(--neu-dark), -8px -8px 16px var(--neu-light)`; `--shadow-neu-inset: inset 5px 5px 12px var(--neu-dark), inset -5px -5px 12px var(--neu-light)`; `--shadow-sm: 0 2px 6px rgba(42,38,32,0.08)`; `--shadow-md: 0 10px 28px rgba(42,38,32,0.14)`. Never `#ffffff` (`#fefefe` if near-white needed). Light is branded default; Dark mandatory.
- dark: `@media (prefers-color-scheme: dark)` + `.dark` on `<html>` (class wins) + `color-scheme`; `--bg-primary: #242019`; `--bg-secondary: #2d2820`; `--text-primary: #e8e2d4`; `--text-secondary: #b8b0a0`; `--border-default: #3b362c`; `--neu-light: rgba(255,255,255,0.07)`; `--neu-dark: rgba(0,0,0,0.5)`; gold text on dark `#e8dca0`; success/error brightened (`#8fc79b`, `#e08373`); recompute `--shadow-neu-*` (never invert). `localStorage` key: `bf-theme`.
- shape: `--radius-sm: 8px`; `--radius-md: 16px`; `--radius-lg: 24px`; `--spacing-gap: 1.5rem`; `--z-dropdown: 10`; `--z-modal: 100`; `--z-toast: 200`; container `max-width: 72rem`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`. Named keyframes: `float` (hero flags, staggered 0s/0.6s/1.2s), `wave` (subtle skew on flag surfaces), `spin` (loading icon), `shimmer` (skeleton), `fade-up` (scroll reveal gated behind `<html data-js>` and no reduced motion).

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`; `--font-display: 'Sora', sans-serif` (600/700/800); `--font-base: 'Inter', sans-serif` (400/500/600).
- scale: Fluid `clamp()`; Hero `h1` `clamp(2.5rem, 6vw, 4.5rem)`. Custom CSS `@layer` order: `tokens -> base -> layout -> components -> utilities` (Tailwind CDN allowed only for flex/spacing helpers; BEM only in markup).
- icons: Material Symbols Rounded: `flag`, `design_services`, `history_edu`, `verified`, `format_quote`, `check`, `expand_more`, `arrow_forward`, `light_mode`, `dark_mode`, `mail`, `error`, `check_circle`, `progress_activity`, `rss_feed`, `alternate_email`.

## COMPONENT OVERRIDES
- btn: 48px min-height preferred, `--radius-md`; `.btn--raised` (neumorphic raised), `.btn--ghost` (inset well), `.btn--accent` (gold gradient fill + `--primary` ink text), `.btn--danger` (distinct in both themes, defined even if unused); hover shadow bloom + brightness; `:focus-visible` gold ring in both themes; `.is-loading` uses `progress_activity` with `spin`.
- card: Canvas-tone surface, `--radius-lg`, `--shadow-neu-raised`, optional 1px `--border-default`; `.card--inset` (`--shadow-neu-inset` for quote panels, icon holders, chips); hover shadow bloom + `translateY(-2px)`; `:focus-within` gold border highlight; `.is-loading` `shimmer` with fixed min-heights; `.card--empty` defined in CSS.
- other: Flexbox for all layout (`align-items: center` default); `.input-group` wraps `<label>`, `.input__wrapper` (input + status icon span, min-height 48px, gold outline ring + deepened inset on focus), `.input__error`; FAQ `<h3><button class="faq__trigger" aria-expanded>` + `grid-template-rows: 0fr -> 1fr`, `expand_more` rotates 180deg, >= 44px tall; NO navbar, modal, dropdown, or carousel.

## SECTIONS
- header: No navigation bar; global chrome is ONLY the skip link + fixed top-right circular neumorphic theme toggle (>= 48px, `light_mode`/`dark_mode`, `var(--z-dropdown)`).
- hero: `#hero`, `min-height: 88vh`, flex column, centered. Inset chip eyebrow ("A vexillology studio"); Sora `h1` (flags that survive distance, wind, and bad photocopies); 2-sentence sub in `--text-secondary`; CTAs `.btn--accent` "Commission a Flag" (`#cta`) + `.btn--ghost` "See the Process" (`#how` + `arrow_forward`); gallery of 3 pure-CSS `.flag` specimens (`aspect-ratio: 3 / 2`, `--radius-md`, raised shadow, layered gradients + `clip-path`, e.g. bone/gold bands with ink canton disc, diagonal division with counterchanged charge) with `float` (0s/0.6s/1.2s) + `wave` skew + hover lift (max 2 flags `< 768px`).
- features: `#features`, kicker + `h2` + lede; 3 `.card`s with `.card__icon` inset circle: `design_services` (Custom Flag Design), `history_edu` (Vexillological Audit), `verified` (Symbol & Heritage Research).
- how_it_works: `#how`, 3 steps with desktop pseudo-element connecting hairline (hidden mobile); `.step__number` (gold gradient or inset circle "01 / 02 / 03"): Brief & Field Research -> Design Iterations -> Production-Ready Handover.
- testimonials: `#testimonials`, `aria-live="polite"` container + `.is-loading` shimmer styles; 3 `.card--inset` quotes with gold `format_quote`, concrete flag detail, `.avatar` (gradient circle + ink initials), name + role + org (municipal heritage office, yacht club, cultural festival).
- pricing: `#pricing`, 3 tiers: Ensign (~$1,900), Banner (featured: desktop `scale(1.03)`, gold gradient top edge, "Most Popular" gradient chip), Standard-Bearer (custom quote); 4-5 `check` lines; `.btn--accent` on featured / `.btn--raised` on others; click runs `.is-loading` (~1.2s) -> `.is-success` + `aria-live` -> reset (no nav).
- faq: `#faq`, 4-6 accordion items (timeline, deliverables, usage rights/licensing, proportions/standards, revisions, remote/international), 2-4 sentence answers.
- cta: `#cta`, large raised panel on `--bg-secondary` with faint gold radial-gradient glow; `h2` + supporting line; email form (label "Work email", `.btn--accent` "Request the Brief Packet", ~1.2s loading -> success + disabled input + "Your brief packet is on its way.").
- footer: Flex-wrap on `--bg-secondary`; brand wordmark "BANNER & FIELD" + blurb; Studio (`#how`, `#pricing`, `#faq`), Resources (Field Notes, Vexillology 101, Portfolio `#`), Legal (Privacy, Terms, Licensing `#`); icon row (`mail`, `alternate_email`, `rss_feed`); bottom bar "© 2025 Banner & Field" + "Every flag earns its fabric.".

## DO / DONT
- do: Keep surfaces at canvas tone so depth comes from dual neumorphic shadows; restrict `#8a8274` and `#a8862e` to decorative fills, borders, and display text >= 24px (use `#e8dca0` on dark); build flags with pure CSS `aspect-ratio: 3 / 2` gradients and `clip-path`.
- dont: Do not add a navigation bar, modal, dropdown, carousel, or chat widget; do not use `#8a8274`/`#a8862e` for body text, `#ffffff`, raster images, or inline SVGs.
