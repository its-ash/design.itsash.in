# THEME: Afrofuturism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Black futurist design (1950s-present), Sun Ra cosmic language & Wakanda world-building; celestial black grounds carrying sun-gold and electric teal/violet; radial glows, constellation starfields, orbit lines; elevated, warm, mythic plain-spoken English copy referencing stars, lineage, craft, orbit, transmission
- brand: **Sankofa** (heritage-forward studio platform); Features: "Ancestral Archive", "Orbital Sync", "Golden Loom"; Steps: "Chart your constellation" -> "Weave the thread" -> "Transmit to the future"; Tiers: "Dawn" (free), "Orbit" (featured, $24/mo), "Constellation" (custom); Diaspora personas (e.g., Amara Osei, Jamil Carter, Zola Mokoena)

## TOKENS
- light: `:root` sun-washed celestial ivory; `--bg-primary: #f7edda`; `--bg-secondary: #fefefe` (never `#ffffff`); `--bg-raised: #fbf3e0`; `--text-primary: #1c1330`; `--text-secondary: #6b5b49`; `--primary: #f4b942` (fills/borders/glows); `--primary-ink: #100c1b`; `--primary-strong: #7a4a00` (gold-as-text AA on cream); `--secondary: #0f766e`; `--violet: #6b46c1`; `--text-success: #0f766e`; `--text-error: #b3261e`; `--border-default: rgba(28,19,48,.18)`; `--border-success: rgba(15,118,110,.55)`; `--border-error: rgba(179,38,30,.55)`; `--constellation-opacity: .35`; `--shadow-glow: 0 0 0 1px rgba(122,74,0,.32), 0 18px 45px rgba(28,19,48,.12)`; `--shadow-orbit: 0 0 28px rgba(15,118,110,.16)`
- dark: `:root.dark` + `@media (prefers-color-scheme: dark) { :root:not(.light) }` (OS no-preference defaults to **dark**); `--bg-primary: #100c1b`; `--bg-secondary: #1d1630`; `--bg-raised: #2c2145`; `--text-primary: #fff8df`; `--text-secondary: #d3c6b2`; `--primary: #f4b942`; `--primary-ink: #100c1b`; `--primary-strong: #f4b942`; `--secondary: #2dd4bf`; `--violet: #a78bfa`; `--text-success: #2dd4bf`; `--text-error: #ff8a7a`; `--border-default: rgba(244,185,66,.45)`; `--border-success: rgba(45,212,191,.55)`; `--border-error: rgba(255,138,122,.55)`; `--constellation-opacity: .75`; `--shadow-glow: 0 0 0 1px rgba(244,185,66,.45), 0 18px 45px rgba(0,0,0,.35)`; `--shadow-orbit: 0 0 28px rgba(45,212,191,.22)`; `--constellation: radial-gradient(circle at 20% 15%, #f4b942 0 1px, transparent 2px), radial-gradient(circle at 78% 34%, #2dd4bf 0 1px, transparent 2px)`
- shape: `--radius-sm: 4px`; `--radius-md: 12px`; `--radius-lg: 24px`; `--radius-pill: 999px`; `--shadow-sm: 0 2px 8px rgba(16,12,27,.10)`; `--shadow-md: 0 10px 30px rgba(16,12,27,.16)`; `--spacing-gap: 24px`; `--space-1..--space-24`; `--z-nav: 40`; `--z-dropdown: 50`; `--z-modal: 100`; `--z-toast: 200`; `.wrap` 880px, `.wrap--wide` 1120px
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(.22,.61,.36,1)`; orbit rotation >=40s infinite; reduced-motion sets all animation/transition durations to `.01ms`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` (400/500/700) `--font-base`, `Fraunces` (400/700) `--font-display` (Georgia fallback only), `Space Mono` (400/700) `--font-mono` (eyebrows, stats, prices)
- scale: `--text-xs: .75rem`..`--text-5xl: 4rem` fluid `clamp()`
- icons: Google Material Symbols Outlined; `auto_awesome`, `orbit`, `hub`, `rocket_launch`, `celebration`, `workspace_premium`, `insights`, `star` (`FILL` 1), `check_circle`, `error`, `check`, `expand_more`, `close`, `progress`, `dark_mode`, `light_mode`, `mail`, `arrow_outward`; no brand glyphs (social links = text + `arrow_outward`)

## COMPONENT OVERRIDES
- btn: `.btn--primary` (gold `--primary`, `--primary-ink`, `--shadow-glow`), `.btn--ghost` (`--border-default` gold hairline), `.btn--danger` (coral error treatment); hover brightness + `translateY(-2px)` + glow; focus `3px solid var(--secondary)` offset 3px; active `scale(0.97)`; `.is-loading` (`progress`), `.is-success`/`.is-error`
- card: `--bg-secondary`, `1px solid var(--border-default)` gold hairline, `--shadow-glow`, `--radius-md`, `--space-6` padding, `z-index: 1`; hover `translateY(-2px)` + glow; focus-within solid `--primary` border + glow; `.skeleton` shimmer (used in dialog); `.empty-state` centered col + Material icon in gold ring
- other: pure-CSS decorative layers (`z-index: 0`, `pointer-events: none`, `overflow-x: clip` on `html`/`body`), fixed constellation `body::before` (`background-size: 260px 220px`); native `<dialog>` (`showModal()`) for pricing plan details (`::backdrop` `rgba(16,12,27,.55)` + `blur(6px)`, opening/open/loading-skeleton/success-error mini-form/closing `cancel`-event pattern, `--z-modal`); BEM-lite (`card`, `btn--primary`, `card--featured`, `card__title`); `<meta name="theme-color">` light & dark

## SECTIONS
- header: sticky frosted-glass `.nav` (translucent `--bg-secondary` + `blur(10px)` + solid fallback, `--z-nav`); mono wordmark "SANKOfA", anchors (Features, How it works, Pricing, FAQ), theme toggle, `.btn--primary` "Join the orbit" (opens dialog)
- hero: `.hero::before` radial sun-gold glow; two thin 1px circular/elliptical orbit rings (`aria-hidden`, slow >=40s rotation); mono gold `.badge` ("A future with lineage"); `--font-display` `h1` with gold-accented keyword; `--text-secondary` subcopy; `.btn--primary` "Begin the transmission" + `.btn--ghost` "See how it works" (`#how`); mono gold stats `.row` (builders, studios, cities)
- features: 3 `.card`s in `.grid`; Material icon inside gold ring, `--font-display` title ("Ancestral Archive", "Orbital Sync", "Golden Loom"), muted copy
- how_it_works: 3 desktop flex steps (col mobile) connected by desktop pseudo-element orbit line: circular mono gold badge, title ("Chart your constellation" -> "Weave the thread" -> "Transmit to the future"), copy
- testimonials: 3 quote `.card`s with `--violet` borders; monogram initials in gold/teal/violet gradient ring, 5 filled gold `star`s + sr-only rating, quote, name + role
- pricing: 3 `.card`s in `.grid` (Dawn free / Orbit `$24/mo` `.card--featured` raised bg, solid gold border, `--shadow-glow`, "Most chosen" `.badge`, desktop scale-up / Constellation custom); mono tier name, `--font-display` price, teal `check_circle` list, CTAs open `<dialog>`
- faq: 5 native `<details>`/`<summary>` items (`--font-display` question, `expand_more` rotates 180deg on `[open]`, hairline dividers)
- cta: full-width section with radial gold glow + subtle orbit accent; `--font-display` `h2`, email form (`<label>`, `.input`, `.btn--primary` -> `.is-loading` -> `.is-success` "Transmission received - welcome to the constellation" in `aria-live`)
- footer: `.wrap--wide` grid; brand wordmark + tagline, 3 link cols (Product, Company, Legal), social `.row` ("Instagram", "X", "YouTube" + `arrow_outward`), mono copyright bar

## DO / DONT
- do: switch gold text from `--primary` (`#f4b942`) in dark mode to `--primary-strong` (`#7a4a00`) in light mode for AA contrast; default OS-neutral first visits to dark mode
- dont: use raster images, SVG artwork, emoji-as-icons, or brand glyph icons; allow orbit rings to cause horizontal scroll
