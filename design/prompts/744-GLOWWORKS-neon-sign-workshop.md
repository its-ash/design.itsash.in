# THEME: GLOWWORKS - neon sign workshop
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Cyberpunk, 2020s Contemporary; glowing signage, translucent glass panels, blurred gradient light, precise industrial detail; feels like neon tubes bending in a dark workshop even in light mode; pure CSS visuals (zero raster/external images)
- brand: GLOWWORKS; custom neon sign workshop; English copy

## TOKENS
- light: default presentation; `--primary:#0a7fa8` (darkened cyan >=4.5:1); `--secondary:#5b46c9` (darkened violet >=4.5:1); `--bg-primary:#e8e8f0` (soft off-white); `--bg-secondary:#fefefe`; `--text-primary:#0c0c11`; `--text-secondary:#3a3a44`; `--border-default:#c9c9d6`; constant neon & canvas tokens across themes: `--neon-cyan:#22d9ff`, `--neon-magenta:#ff3df5`, `--neon-violet:#8f6bff`, `--glow-cyan`/`--glow-magenta`/`--glow-violet`, `--canvas-bg:#0c0c11`, `--canvas-bg-2:#16151c`, `--canvas-text:#e8e8f0`; per-theme `--text-success`, `--text-error`, `--border-success`, `--border-error` (>=4.5:1)
- dark: mandatory via `.dark` + `@media (prefers-color-scheme:dark)` scoped as `:root:not(.light):not(.dark)`, `localStorage("glowworks-theme")` (init at top of `script.js` + `<meta name="color-scheme" content="light dark">`); `--primary:#22d9ff`; `--secondary:#8f6bff`; `--bg-primary:#0c0c11`; `--bg-secondary:#16151c`; `--text-primary:#e8e8f0`; `--text-secondary:#b8b8c7`; `--border-default:#2a2a33` (strong `#3a3a44`)
- shape: `--radius-sm:8px`; `--radius-md:14px`; `--radius-lg:24px`; `--shadow-sm`/`--shadow-md` (per theme); `--spacing-gap:1.5rem`; `--z-header:900`; `--z-dropdown:1000`; `--z-modal:1100`; `--z-toast:1200`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.22,1,0.36,1)`; keyframes: `neon-flicker`, `drift`, `glow-pulse`, `shimmer`, `spin`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` + `preconnect`: `Unbounded` (`--font-display`: logo, H1/H2, neon sign text), `Inter` (`--font-base`), `JetBrains Mono` (`--font-mono`: eyebrows, step numerals, prices, badges)
- scale: fluid `clamp()` type; section padding `clamp(4rem,8vw,7rem)`; max-width ~`72rem`; wrap-based breakpoint at `48em`, `320px-1440px`
- icons: Google Material Symbols Rounded (`font-variation-settings` base class); glyphs: `dark_mode`, `light_mode`, `progress`, `check_circle`, `expand_more`, `menu`, `bolt`, `design_services`, `handyman`, `format_quote`, `star` (`FILL` variation + `aria-label`), `mail`, `call`, `location_on`, `arrow_outward`

## COMPONENT OVERRIDES
- btn: `--radius-md`, `transition:var(--transition-fast)`; `.btn--primary` (dark canvas bg, neon border + glow), `.btn--ghost` (glass: translucent bg, 1px border, `backdrop-filter`), `.btn--icon` (44x44 square, `aria-label`); `.btn-danger` distinct in both themes if introduced; focus ring `outline` + offset `box-shadow` using `--neon-cyan`; `.is-loading` spinning `progress` icon with fixed `min-width`
- card: glass `.card`: `color-mix(in srgb,var(--bg-secondary) 78%,transparent)`, `backdrop-filter:blur(14px) saturate(140%)` (`@supports not` opaque fallback), `1px --border-default`, `--radius-lg`, `--shadow-sm`; focus-within shifts border to neon accent + glow; `.card--featured` gradient border (`padding-box`/`border-box` or pseudo), stronger ambient glow, mono `"Most Popular"` neon chip
- other: Tailwind allowed ONLY as build layer via `@layer`/`@apply` inside `style.css` (NO raw utility classes in HTML); strict BEM classes (`.is-loading`, `.is-open`, `.is-valid`, `.is-invalid`); Flexbox-only layout

## SECTIONS
- header: sticky glass bar; `Unbounded` `"GLOWWORKS"` wordmark with restrained neon glow; nav anchors (Features, How It Works, Testimonials, Pricing, FAQ) with hover glow-underline pseudo-element; theme toggle (`"Switch to dark theme"` / `"Switch to light theme"`); `"Get a Quote"` CTA -> Final CTA; <48em `.nav__toggle` reveals `--z-dropdown` glass dropdown panel
- hero: ~90svh centered flex column; mono eyebrow (e.g., `"CUSTOM NEON · BENT BY HAND"`); `Unbounded` H1 with ONE `background-clip:text` gradient keyword + subtle irregular `neon-flicker`; subcopy; `.btn--primary` `"Start Your Sign"` + `.btn--ghost` `"See How It Works"` (`#how-it-works`); pure-CSS neon sign visual: dark `--canvas-bg` panel (`--radius-lg`, `1px #2a2a33` border) with `"OPEN 24/7"` or wordmark in `Unbounded` + layered `text-shadow` glow, 1 flickering element, rounded neon tube border (`box-shadow` glow), gentle float; 2-3 `aria-hidden` blurred (`blur(90px)`) cyan/magenta/violet gradient orbs drifting behind (lower opacity in light mode)
- features: 3 glass cards (flex row -> col): design consultation, hand-bent glass tubes, durability & warranty; neon-ringed icon badges on dark `--canvas-bg` (`bolt`, `design_services`, `handyman`), H3, benefit copy, `"Learn more"` link (`:focus-within`)
- how_it_works: 3 steps: oversized mono `01 / 02 / 03`, Material icon, H3, copy (send idea -> bend & build -> install & glow), desktop gradient connector line, step badge hover glow
- testimonials: 3 glass cards: `format_quote`, 5 `star` icons (`FILL`, `aria-label="Rated 5 out of 5"`), quote, name + role (cocktail bar owner, cafe founder, recording studio manager)
- pricing: 3 tiers: `"Mini Neon - from $290"`, `"Signature Custom - from $890"` (`.card--featured` + `.btn--primary`), `"Facade & Commercial - custom quote"`; mono tier names, `check_circle` feature lists, `.btn--ghost` on non-featured
- faq: 4-6 Q&As (lead time, indoor/outdoor, energy use, repairs, shipping/install); `grid-template-rows:0fr->1fr`; `expand_more` rotates 180deg; first open by default; independent toggle
- cta: full-width glass panel over gradient-orb backdrop; H2 + short copy; email `.input-group` + `.btn--primary` submit (~1s `.is-loading` -> `.is-success` + `aria-live`)
- footer: brand (logo + 1-line tagline), 2-3 secondary link cols (Workshop / Support / Company), contact (`mail`/`call`/`location_on`), text social links with `arrow_outward`, copyright

## DO / DONT
- do: use dark canvas tokens (`--canvas-bg`, `--canvas-bg-2`, `--canvas-text`) for hero sign panel, icon badges, and featured pricing card in BOTH themes; degrade `prefers-reduced-motion:reduce` hovers to color/shadow-only
- dont: never use `#ffffff` or raw neon hues as text on light surfaces; never write raw Tailwind classes in HTML; never let glow drop text contrast below 4.5:1 (3:1 large display/borders)
