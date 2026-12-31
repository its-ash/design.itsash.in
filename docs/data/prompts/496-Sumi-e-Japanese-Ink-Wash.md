# THEME: Sumi-e (Japanese Ink Wash)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 14th century-present Sumi-e ink wash (Sesshu Toyo landscape scrolls, Hasegawa Tohaku "Pine Trees"); monochrome *bokashi* ink gradients on cream rice paper, brush-stroke texture, ink-bleed edges, deliberate *ma* (negative space), asymmetric organic layouts, single red *hanko* seal accent; restrained meditative motion
- brand: fictional mindful ink-journaling studio or digital sumi-e painting atelier; calm, spare, considered English copy

## TOKENS
- light: `:root` rice-paper ground; `--primary:#232323` (sumi ink black); `--secondary:#3d3a33` (`--ink-wash`); `--bg-primary:#f4efe4` (rice paper, never `#ffffff`, `#fefefe` max); `--bg-secondary:#faf6ec`; `--bg-tertiary:#ede5d3`; `--text-primary:#1c1c1c`; `--text-secondary:#5a564c`; `--text-success:#4f6045`; `--text-error:#b13d2c`; `--border-default:#8c8676` (`--ink-grey`); `--border-error:#b13d2c`; `--border-success:#4f6045`; `--accent:#b13d2c` (hanko red, ONLY accent); `--text-on-primary:#faf6ec`; `--text-on-accent:#faf6ec`; `--ink-gradient:linear-gradient(160deg, #232323 0%, #5a564c 55%, transparent 100%)`; `--seal-stamp:0 0 0 2px #b13d2c`; `--shadow-sm:0 2px 8px rgba(28,28,28,0.10)`; `--shadow-md:0 6px 18px rgba(28,28,28,0.14)`
- dark: `.dark` + `@media (prefers-color-scheme:dark)` (`<meta name="color-scheme" content="light dark">`); `--bg-primary:#191817`; `--bg-secondary:#232220`; `--bg-tertiary:#2b2925`; `--text-primary:#f4efe4`; `--text-secondary:#a89f8b`; `--primary:#f4efe4` (primary button inverts to cream ink); `--secondary:#cfc6b0`; `--accent:#e06a52` (brightened hanko red); `--text-on-primary:#1c1c1c`; `--text-on-accent:#1c1c1c`; `--text-error:#e06a52`; `--border-error:#e06a52`; `--text-success:#9db08c`; `--border-success:#9db08c`; `--border-default:#75705f`; `--ink-grey:#75705f`; `--ink-wash:#a89f8b`; `--ink-gradient:linear-gradient(160deg, #f4efe4 0%, #a89f8b 55%, transparent 100%)`; `--shadow-sm:0 2px 8px rgba(0,0,0,0.45)`; `--shadow-md:0 6px 18px rgba(0,0,0,0.55)` (redefine `--seal-stamp` for dark contrast)
- shape: `--radius-sm:2px`; `--radius-md:6px`; `--radius-lg:14px`; `--radius-pill:999px`; `--spacing-gap:24px`; `--space-1:4px`, `--space-2:8px`, `--space-3:12px`, `--space-4:16px`, `--space-6:24px`, `--space-8:32px`, `--space-12:48px`, `--space-16:64px`, `--space-24:96px`; `--z-dropdown:1000`; `--z-modal:1100`; `--z-toast:1200`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4,0.0,0.2,1)`; slow fades & gentle lifts, never bouncy

## TYPOGRAPHY & ICONS
- fonts: clean custom CSS (`@layer tokens, base, layout, components, utilities;`, no framework); Google Fonts `--font-base:'Shippori Mincho', 'Noto Serif JP', serif` (400/500/600/700); `--font-display:'Zen Old Mincho', 'Shippori Mincho', serif` (400/700/900)
- scale: fluid `clamp()`, hero display `--text-5xl`; section padding `>= var(--space-24)` for *ma*
- icons: Google Material Symbols (Rounded recommended) ligatures (`dark_mode`, `light_mode`, `format_quote`, `check`, `check_circle`, `error`, `expand_more`, `close`); CSS-only *hanko* seal (small red square filled `--accent` or outlined `--seal-stamp` with `--text-on-accent` kanji e.g. `印` or Material Symbol)

## COMPONENT OVERRIDES
- btn: serif `--font-base`, transition `box-shadow, border-color, transform` at `var(--transition-normal) var(--ease-standard)`; hover ink-bleed `--shadow-sm` -> `--shadow-md` + border darkens toward `--primary`; focus-visible `2px solid var(--accent)` offset 3px; active `scale(0.97)`; `.btn--primary` blends `--ink-gradient` over `--primary` + `--text-on-primary` (inverts in dark); `.btn--danger` uses `--text-error`/`--border-error`; `.is-loading` CSS border-ring spinner in `--text-on-primary`
- card: `--bg-secondary`, `--radius-lg`, ink-bleed `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md`; `.card--skeleton` shimmer; `.card--empty`
- other: `.input` underline aesthetic (transparent bg, `border-radius:0`, 1px `--border-default` bottom border; focus 2px bottom `--primary`; valid `--border-success` + `check`; invalid `--border-error` + `--text-error` + `error` icon); FAQ `<details>`/`<summary>` preferred with underline hover + rotating `expand_more`; bokashi gradients + blurred ink-bleed pseudo-elements + irregular organic decorative radii; `localStorage` key `sumi-e-theme`

## SECTIONS
- header: slim sticky `.nav` with `--font-display` wordmark, anchor links, theme toggle, `.btn--primary` CTA; mobile wrap/column collapse
- hero: asymmetric ~60/40 split; `--font-display` `--text-5xl` headline, `--text-secondary` subhead, primary + secondary CTAs, `.badge`, bokashi ink-wash backdrop (CSS gradients + blurred bleed pseudo-elements), 1 asymmetric *hanko* seal in negative space; ~30% empty *ma* ground
- features: 3 `.card`s staggered/asymmetric on desktop (stacked mobile); Material Symbol, title, 2-line copy
- how_it_works: 3 steps numbered `01 / 02 / 03` in `--font-display`, connected by dashed CSS ink line, Material Symbol + short copy, asymmetric vertical offsets on desktop
- testimonials: 3 quote `.card`s with `format_quote`/quote glyph, quote, name, role, CSS ink-wash initials circle avatar (`--font-display` on `--bg-tertiary`, no images)
- pricing: 3 tiers; `.pricing__card--featured` uses heavier ink border or bokashi panel, `.badge` ("Most chosen") + text label + hanko seal marker + `.btn--primary`; others use `.btn`; `check` icon feature lists
- faq: 4-6 items with underline summaries matching `.input` aesthetic
- cta: calm centered bokashi panel (sanctioned symmetric moment), display headline, 1-line copy, email `.input-group` + `.btn--primary` submit (loading -> `check_circle` success / error)
- footer: secondary link groups (Product, Company, Resources) in `--text-secondary`, small hanko seal, copyright

## DO / DONT
- do: preserve ~30% empty *ma* hero ground and `>= var(--space-24)` section padding; use `@layer tokens, base, layout, components, utilities;`; restrict `--accent` hanko red to seal, `.badge`, focus rings, error states, featured pricing marker
- dont: never introduce a second accent hue; never use `#ffffff` (`#fefefe` max); no external images, base64 assets, inline SVGs, or bouncy easing
