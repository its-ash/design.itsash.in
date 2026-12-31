# THEME: Blackletter / Gothic Type
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: historical/artisan broadsheet & illuminated manuscript (era 1150-1500 revived); Fraktur, Old English, heavy condensed vertical strokes, newspaper mastheads, metal-band energy, solemn dramatic editorial register; pure typography + CSS ornaments (double rules, gradient rules, vellum texture, drop caps), no raster images
- brand: fictional hand-set letterpress & type foundry (e.g., "The Gilded Quill"); solemn historic English copy; no lorem ipsum

## TOKENS
- dark: default `:root` (`color-scheme: dark`); `--bg-primary:#14110d` (alias `--color-bg`); `--bg-secondary:#1e1a13` (`--color-surface`); `--bg-elevated:#29231a` (`--color-surface-strong`); `--text-primary:#ece4d0` (`--color-text`); `--text-secondary:#b9ac8a` (`--color-text-muted`); `--primary:#a8232f` (deep crimson, `--color-primary`); `--secondary:#c9a227` (illuminated gold, `--color-accent`); `--on-primary:#fbf3df`; `--border-default:#6b5b3a` (antique bronze, `--color-border`); `--text-success:#9cb56e`; `--text-error:#e4685f`; `--border-success:#9cb56e`; `--border-error:#e4685f`; `--shadow-sm:0 1px 0 rgba(0,0,0,.6)`; `--shadow-md:0 4px 12px rgba(0,0,0,.55)`; `--shadow-lg:0 10px 28px rgba(0,0,0,.6)`; `--rule-double:3px double var(--secondary)`; `--masthead-rule:linear-gradient(180deg, var(--secondary) 0%, var(--border-default) 100%)`; `--texture-vellum:radial-gradient(120% 90% at 50% -10%, rgba(201,162,39,.08), transparent 60%)`
- light: `[data-theme="light"]` + `@media (prefers-color-scheme: light) { :root:not([data-theme]) }` "aged vellum" (`color-scheme: light`); `--bg-primary:#f0e7d3`; `--bg-secondary:#e8dcc2`; `--bg-elevated:#e0d2b2`; `--text-primary:#2a2114`; `--text-secondary:#5f5238`; `--primary:#8e1d27`; `--secondary:#7a5f10`; `--on-primary:#fbf3df`; `--border-default:#6b5b3a`; `--text-success:#4f6b2a`; `--text-error:#b3261e`; `--border-success:#4f6b2a`; `--border-error:#b3261e`; `--shadow-sm:0 1px 0 rgba(42,33,20,.25)`; `--shadow-md:0 4px 12px rgba(42,33,20,.22)`; `--shadow-lg:0 10px 28px rgba(42,33,20,.28)`; `--texture-vellum:radial-gradient(120% 90% at 50% -10%, rgba(122,95,16,.10), transparent 60%)`
- shape: sharp condensed strokes `--radius-sm:0px; --radius-md:0px; --radius-lg:0px; --radius-pill:0px`; `--space-1:4px`; `--space-2:8px`; `--space-3:12px`; `--space-4:16px`; `--space-6:24px`; `--space-8:32px`; `--space-12:48px`; `--space-16:64px`; `--space-24:96px`; `--spacing-gap:var(--space-6)`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`; container ~1160px; section padding `--space-12` base -> `--space-24` >=768px
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.2, 0, 0, 1)`; optional subtle IntersectionObserver scroll-reveals (visible without JS, disabled in reduced motion)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-display:'UnifrakturMaguntia', 'Old English Text MT', 'Cloister Black', serif`; `--font-base:'EB Garamond', 'Century Old Style', Georgia, 'Iowan Old Style', serif` (400-700 + italics, line-height >=1.6; alias `--font-sans:var(--font-base)`); `--font-mono:'Courier Prime', ui-monospace, monospace`
- scale: `--text-xs:.75rem`; `--text-sm:.875rem`; `--text-base:1rem`; `--text-lg:1.125rem`; `--text-xl:1.375rem`; `--text-2xl:1.75rem`; `--text-3xl:2.25rem`; `--text-4xl:3rem`; `--text-5xl:4rem`; hero H1 `clamp(2.5rem, 6vw, 4.5rem)`
- icons: Google Material Symbols Outlined (ligatures only); glyphs: `history_edu`, `auto_stories`, `workspace_premium`, `draw`, `format_quote`, `check`, `add`, `close`, `menu`, `dark_mode`, `light_mode`, `send`, `error`, `check_circle`, `progress_activity`, `star`, `mail`, `rss_feed`, `language`, `arrow_forward`

## COMPONENT OVERRIDES
- btn: `.btn` uses `--radius-md` (0px), 600-weight base serif, `--bg-elevated`, 1px `--border-default`, `--shadow-sm`; `.btn--primary` uses `--primary` bg, `--on-primary` text, `--rule-double` border; `.btn--ghost` transparent bg, bronze border; `.btn--danger` transparent/surface bg, `--border-error`, `--text-error` (distinct from crimson `--primary` in both themes); hover `translateY(-1px)` + `--shadow-md`; focus-visible `outline:2px solid var(--secondary); outline-offset:2px`; active `scale(0.97)` (overrides `translateY(0)`); `.is-loading` animates `progress_activity`
- card: `.card` uses `--bg-secondary`, `--rule-double` border, `--shadow-md`, `--radius-lg` (0px); focus-within shifts border to `--secondary`; `.card--skeleton` uses gold-tinted shimmer
- other: clean vanilla CSS (no Tailwind), BEM; `--texture-vellum` on `body`; `<hr>` separators use `--masthead-rule`; consistent section header (small-caps letter-spaced muted kicker + `--font-display` H2 + `--masthead-rule`); `.input` focus uses 3px gold ring; `.toast` at bottom-right (bottom-center mobile), `--z-toast`, gold `check_circle` icon, `--rule-double` border, 4s auto-dismiss; conditional `<dialog>` if Terms modal added from footer

## SECTIONS
- header: sticky `.masthead` (`--bg-secondary`, bottom `--rule-double`); brand in `--font-display` (`--text-xl`); links (Features, How It Works, Pricing, FAQ), `#theme-toggle`, `.btn--primary`; mobile dropdown <768px at `--z-dropdown`
- hero: centered broadsheet composition; mono dateline flourish (e.g., "VOL. I - NO. 1 · ANNO MMXXV") in `--font-mono` uppercase letter-spaced muted; kicker `.badge`; `--font-display` `<h1>`; lead paragraph with floated `--secondary` `--font-display` `::first-letter` drop cap; `.btn--primary` + `.btn--ghost`
- features: 3 `.card--feature`s with gold icon (`history_edu`, `auto_stories`, `workspace_premium`), `--font-display` `<h3>`, copy, "Learn more" link
- how_it_works: `<ol>` 3 steps; Roman numerals (`I`, `II`, `III`) in `--font-display` inside square `--rule-double` plaque, `<h3>`, description, horizontal/vertical connector rules
- testimonials: 3 `.card--quote`s; large gold `format_quote`, italic serif `<blockquote>`, 5 gold `star`s (+ sr-only "Rated 5 out of 5"), patron name (`--font-display` >= `--text-lg`) + small-caps letter-spaced muted serif role
- pricing: 3 `.card--tier`s (folio names e.g., "Quarto", "Folio", "Grand Folio", "/month"); middle `.card--tier--featured` has thicker gold `--rule-double` border, `--shadow-lg`, slight elevation, `.badge` "Most Chosen", `.btn--primary`; side tiers use `.btn--ghost`; `<ul>` with gold `check` icons
- faq: 4-6 items; `<h3><button class="accordion__trigger">` + `add` icon rotating 45deg to "x" on open; `role="region"` panels; multiple open allowed
- cta: `.cta-panel` (`--rule-double`, `--texture-vellum`, `--bg-secondary`), `--font-display` `<h2>`, copy, email form (`send` icon) -> `.is-loading` -> inline `role="status"` in `--text-success` + `.toast`
- footer: `--bg-secondary`, `--rule-double` top border; brand + tagline; link columns (Foundry, Support, Legal); icon links (`mail`, `rss_feed`, `language`); Roman-numeral-flavored copyright

## DO / DONT
- do: reserve `--font-display` (`UnifrakturMaguntia`) for masthead brand, H1, H2s, card/step/tier titles, patron names >= `--text-lg`, and drop cap; keep 0px radius everywhere; use `clamp()` + breakpoints 480/768/1024px
- dont: never use `--font-display` for body copy, buttons, nav links, labels, or text < `--text-lg`; never use `#ffffff` in light mode (`#fefefe` max if unavoidable); no raster images; no Tailwind
