# THEME: Regencycore
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Bridgerton-inspired Regency romance revival (2020-present); pastel florals, empire silhouettes, pearls, ornate script, double gilt frames; aristocratic, dreamy, floral, lightly playful
- brand: fictional modern-season members' social club (e.g., "The Gilded Season"); English Regency copy ("Request an Invitation", "The Season Awaits", "Most Sought After"); consistent terminology; no lorem ipsum

## TOKENS
- light: `--color-bg:#fbeef0` (never `#ffffff`; near-white max `#fefefe`); `--color-surface:#fffaf6`; `--color-surface-strong:#f6e0e4`; `--color-border:#e3b8c2`; `--color-text:#4a2c3a`; `--color-text-muted:#8a6274`; `--color-primary:#c1436a`; `--color-accent:#c9a35c`; `--color-sage:#8fa583`; `--text-success:#4e6a45`; `--text-error:#a12633`; `--border-success:#8fa583`; `--border-error:#a12633`; `--shadow-sm:0 2px 6px rgba(193,67,106,0.10)`; `--shadow-md:0 8px 20px rgba(193,67,106,0.14)`; `--shadow-lg:0 18px 36px rgba(193,67,106,0.16)`; `--floral-wash:radial-gradient(120% 100% at 100% 0%, rgba(201,163,92,0.14), transparent 55%)`; aliases `--primary:var(--color-primary);--secondary:var(--color-accent);--bg-primary:var(--color-bg);--bg-secondary:var(--color-surface);--text-primary:var(--color-text);--text-secondary:var(--color-text-muted);--border-default:var(--color-border);--font-base:var(--font-sans)`
- dark: "Midnight Salon" candlelit plum palette; `--color-bg:#241a21`; `--color-surface:#2e222b`; `--color-surface-strong:#3b2b35`; `--color-border:#6b4a58`; `--color-text:#f6e8ed`; `--color-text-muted:#cfa9b8`; `--color-primary:#e093ab`; `--color-accent:#d9b878`; `--color-sage:#a9c0a0`; `--text-success:#a9c39d`; `--text-error:#f0929f`; `--border-success:#a9c0a0`; `--border-error:#f0929f`; `--shadow-sm/md/lg` deeper rose-black (`rgba(20,10,14,0.4)+`); `--floral-wash:radial-gradient(120% 100% at 100% 0%, rgba(217,184,120,0.10), transparent 55%)`; filled primary btn text flips to `#2b1c23` on `#e093ab`; storage key `regencycore-theme`
- shape: `--radius-sm:8px`; `--radius-md:16px`; `--radius-lg:28px`; `--radius-pill:999px`; `--space-1:4px`; `--space-2:8px`; `--space-3:12px`; `--space-4:16px`; `--space-6:24px`; `--space-8:32px`; `--space-12:48px`; `--space-16:64px`; `--space-24:96px`; `--spacing-gap:var(--space-6)`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`; signature ornament `--gilt-frame:1px solid var(--color-accent)` + `--gilt-outer:2px solid var(--color-border)` (double gilt frame via `border` + negative `outline-offset` `outline`)
- motion: `--ease-standard:cubic-bezier(0.25,0.1,0.25,1)`; `--transition-fast:150ms`; `--transition-normal:280ms`

## TYPOGRAPHY & ICONS
- fonts: `--font-sans:'Cormorant Garamond',Georgia,serif`; `--font-display:'Great Vibes','Snell Roundhand',cursive`; `--font-mono:ui-monospace,monospace`; Google Fonts `<link>` for `Cormorant Garamond` and `Great Vibes`
- scale: `--text-xs:0.75rem`; `--text-sm:0.875rem`; `--text-base:1rem`; `--text-lg:1.125rem`; `--text-xl:1.375rem`; `--text-2xl:1.75rem`; `--text-3xl:2.25rem`; `--text-4xl:3rem`; `--text-5xl:4rem`; hero `h1` in `Great Vibes` at `clamp()` display size
- icons: Google Material Symbols Rounded exclusively (`light_mode`/`dark_mode`, `expand_more`, `format_quote`, `check`, error/menu/social glyphs); pure CSS ornaments only (pearls via `radial-gradient` circles with highlight offsets, floral washes via layered gradients, dividers as dotted pearl strings)

## COMPONENT OVERRIDES
- btn: pill radius (`--radius-pill`); `.btn--primary` rose fill + double gilt frame (dark mode `#2b1c23` text on `#e093ab`); `.btn--danger` deep crimson fill distinct in light & dark; `.btn--success`/`.btn--error` via `--text-success`/`--text-error`
- card: `--color-surface` bg, double gilt frame (`border` + inset `outline`), `--radius-lg`, `--shadow-md` -> `--shadow-lg` hover lift (`translateY(-2px)`), `:focus-within` intensifies gilt outline; `.card--featured` intensifies double gilt frame + elevation + slight desktop scale
- other: `.nav` gilt-framed `--radius-lg`; `.input` rose focus ring via `box-shadow` + `color-mix`, `.input--valid` sage border + `check` icon, `.input--invalid` crimson border + `--text-error` + error icon; FAQ `<details>`/`<summary>` gilt-framed at `--radius-md` with 180deg-rotating `expand_more`

## SECTIONS
- header: sticky gilt-framed `.nav` (`--radius-lg`); `Great Vibes` brand mark ("The Gilded Season"); links to Features/How It Works/Testimonials/Pricing/FAQ; gilt-framed pill theme toggle (`light_mode`/`dark_mode`); compact `.btn--primary` "Request an Invitation" -> `#cta`
- hero: `min-height:80vh` centered flex column over `--floral-wash`; `.badge` eyebrow ("Now Assembling the Season"); `Great Vibes` `clamp()` `h1`; Cormorant lede; 2 CTAs (`.btn--primary` "Request an Invitation" -> `#cta`, `.btn` "Peruse the Offerings" -> `#features`); CSS pearl-string divider; optional pure-CSS gradient corner flourishes
- features: script eyebrow + serif `h2`; 1-to-3-col grid of `.card`s; each card has Material Symbol in gilt-ringed circle, `h3`, 2-3 line copy, inline text link
- how_it_works: 3 steps with ornate `Great Vibes` numerals (`1`, `2`, `3`) in gilt-ring circles, titles, copy; connected by CSS pearl-string line (horizontal desktop, vertical mobile)
- testimonials: 3 gilt-framed `.card`s; oversized script/CSS quote mark or `format_quote` symbol, 1-2 sentence quote, CSS `radial-gradient` pearl avatar (no images), aristocratic English name & title (e.g., "Lady Arabella Whitmore, Debutante of the Season")
- pricing: 3-tier grid ("The Debutante", "The Diamond", "The Duchess"); middle featured `.card--featured` with `.badge` "Most Sought After" & `.btn--primary`; each tier has script name, price, sage `check` feature list, `.btn`
- faq: 5-6 `<details>`/`<summary>` items in max-width column, gilt-framed at `--radius-md`
- cta: full-width `--color-surface-strong` panel with double gilt frame; script `h2`, short line, pill `.input` email capture + `.btn--primary` submit; simulated timeout -> `.btn--success` with "Your card has been sent."
- footer: top gilt hairline divider; script brand mark + 1-line tagline; 2-3 columns ("The Estate", "Correspondence", "Fine Print"); Material Symbol social buttons; JS-injected current year copyright

## DO / DONT
- do: enforce light/dark contrast pairings (never `#ffffff`; `#fefefe` near-white ceiling); repeat double gilt frame (`border` + negative `outline-offset`) on nav, cards, primary btn; craft pearls/florals/flourishes in pure CSS only
- dont: no inline SVGs, local icon files, emoji-as-icons, external image assets, Tailwind/CSS frameworks, lorem ipsum, or unrequested widgets (carousels, chat, cookie banners, analytics)
