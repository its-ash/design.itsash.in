# THEME: Circus / Carnival Poster
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Retro & Pop (1870s-1950s revival); bold red/gold/cream barber-pole stripes, gold starburst washes, tall condensed bill lettering, ornate double-line scrolled borders, layered poster shadows, blurred gold glows, high-energy showman urgency ("Step right up!", "One night only!")
- brand: one original fictional brand in English 1870s-1950s showman voice; no lorem ipsum; strictly forbid real trademarks (never use "Barnum & Bailey", "Ringling", or "The Greatest Show on Earth")

## TOKENS
- light: "Daybill" default; `--bg-primary:#f2e6c9` (cream); `--bg-secondary:#fdf8ec` (paper); `--bg-tertiary:#e8d6a8` (inset paper); `--text-primary:#241812`; `--text-secondary:#5c4429`; `--primary:#c81d25` (showman red, pairs with `--cream`); `--secondary:#1c2a52` (deep navy); `--accent:#d4a017` (gilded gold: fills/borders/icons only, never light-bg text); `--cream:#f2e6c9` (fixed light text on dark fills in both modes); `--text-success:#2e6b3e`; `--text-error:#9b1c1c`; `--border-default:#1c2a52`; `--border-success:#2e6b3e`; `--border-error:#9b1c1c`; `--starburst-gradient:radial-gradient(circle at 50% 0%,rgba(212,160,23,0.35),transparent 55%)`
- dark: "Midnight Midway" (`@media (prefers-color-scheme: dark)` guarded by `:root:not(.light)` + `.dark`); `--bg-primary:#131726`; `--bg-secondary:#1c2a52`; `--bg-tertiary:#27355f`; `--text-primary:#f2e6c9`; `--text-secondary:#cbb98e`; `--primary:#e0524d` (accents/icons/large display only); `--secondary:#8fa3d9`; `--accent:#e9c46a`; `--text-success:#57c97b`; `--text-error:#f28b82`; `--border-default:#d4a017`; `--border-success:#57c97b`; `--border-error:#f28b82`; `--starburst-gradient:radial-gradient(circle at 50% 0%,rgba(233,196,106,0.14),transparent 55%)`
- shape: `--radius-sm:2px`; `--radius-md:6px`; `--radius-lg:14px`; `--radius-pill:999px`; `--shadow-sm:0 3px 0 var(--secondary),0 4px 10px rgba(28,19,10,0.3)`; `--shadow-md:0 6px 0 var(--secondary),0 10px 18px rgba(28,19,10,0.35)` (aliases `--shadow-poster-sm`/`--shadow-poster`; dark mode uses `#0a0e1a` offset + deeper rgba); `--spacing-gap:16px` (`--space-1` to `--space-24`); `--stripe-pattern:repeating-linear-gradient(135deg,var(--primary) 0 22px,var(--cream) 22px 44px)`; `--scroll-border:3px double var(--border-default)`; `--z-dropdown:1000`; `--z-modal:1100`; `--z-toast:1200`
- motion: `--transition-fast:120ms`; `--transition-normal:240ms`; `--ease-standard:cubic-bezier(0.34,1.56,0.64,1)`; optional hero CSS marquee ticker paused under reduced motion

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Bebas Neue','Oswald','Arial Narrow',sans-serif`; `--font-base:'Josefin Sans','Oswald',system-ui,sans-serif` (`--font-sans` alias)
- scale: fluid `clamp()` up to `--text-5xl`; uppercase display `letter-spacing:0.03em` to `0.04em`, line-height 1 on buttons/badges
- icons: Google Material Symbols (Rounded); glyphs: `ticket`, `dark_mode`, `light_mode`, `star`, `check`, `mail`, `share`, `rss_feed`, `close`

## COMPONENT OVERRIDES
- btn: display font `700 var(--text-base)/1`, `--radius-sm`, 2px `--border-default`; `.btn--primary` (`--primary` fill, `--cream` text, `--shadow-md`, hover `0 8px 0 var(--secondary), 0 14px 22px rgba(28,19,10,0.4)`); hover `translateY(-2px) rotate(-0.5deg)`; dark mode `.btn--primary` becomes gilded ticket (`background:var(--accent); color:#1c2a52`) for >=4.5:1 contrast; define distinct `.btn--danger`
- card: `--bg-secondary` + `--starburst-gradient`, `--scroll-border`, `--radius-lg`, `--shadow-sm`, `padding:var(--space-6)`; flex-wrap grids (`flex:1 1 280px`)
- other: `.badge` uses 3px `--stripe-pattern` frame wrapping `.badge__label` solid chip (`--secondary` bg, `--cream` text); `.input` focus `box-shadow:0 0 0 3px rgba(200,29,37,0.25)`; `.modal` ("Full ticket details") backdrop `rgba(19,23,38,0.6)` + `backdrop-filter:blur(4px)`

## SECTIONS
- header: sticky paper surface, bottom `--scroll-border`, `--shadow-sm`, Bebas Neue wordmark, anchor links, theme toggle, compact `.btn--primary` CTA, mobile hamburger (`--z-dropdown`)
- hero: top ~14px `--stripe-pattern` awning bar; `.badge` kicker ("ONE NIGHT ONLY"); giant uppercase Bebas Neue H1 (`clamp()` to `--text-5xl`) over `--starburst-gradient` + pure-CSS blurred gold glow; showman subcopy; `.btn--primary` ("Step right up") + `.btn--ghost` -> Features; optional CSS marquee ticker ("★ NOW BOOKING ★ ...")
- features: 3 `.card`s in flex-wrap grid; Material Symbol inside starburst medallion (radial-gradient circle + `--scroll-border` ring), display title, copy
- how_it_works: 3 circus bill acts ("ACT I / ACT II / ACT III") numbered medallions (striped/starburst), dashed connector line on desktop (vertical on mobile)
- testimonials: "What the papers say" 3 press-clipping `.card`s; gold `star` icons (`aria-label`), Josefin Sans quote, reviewer + role, "verified" badge chip
- pricing: 3 ticket-stub cards: striped header band (solid chip label), Bebas Neue name & price, `check` list, `.btn`, perforated stub edge (dashed `border-top` or punched-circle radial gradients), "Cancel anytime" in `--text-secondary`; middle tier scaled + `--shadow-md` + starburst "MOST POPULAR" solid-chip ribbon; "Full ticket details" triggers `.modal`
- faq: 5-6 showman-tone Q&As in `.faq` accordion
- cta: full-bleed `--stripe-pattern` frame holding solid `--bg-secondary` panel, starburst wash, display H2, `.input-group` email capture, microcopy ("No spam, ballyhoo only")
- footer: navy panel (`#1c2a52` light / `#0d1322` dark), `--cream` text, `--scroll-border` top edge, 2-3 link columns, generic Material icon buttons (`mail`, `share`, `rss_feed`, no fake brand logos)

## DO / DONT
- do: author clean custom CSS (if Tailwind used, only via `@layer`/`@apply` inside BEM); place striped labels inside solid `.badge__label` chips
- dont: NEVER use real trademarks ("Barnum & Bailey", "Ringling", "The Greatest Show on Earth"); NEVER place text directly on `--stripe-pattern`; NEVER use `#ffffff` (lightest `#fdf8ec`, near-white `#fefefe`); NEVER use `--accent` gold as light-bg text
