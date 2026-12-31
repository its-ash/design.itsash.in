# THEME: Old West / Saloon
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1860s frontier trading post, wanted posters, trading-post notices, saloon signage; dark mode as "lantern-lit saloon interior"
- brand: **"Frontier Ledger"**, dead-simple SaaS invoicing for independent tradespeople; English copy with light period flavor in headings/microcopy ("EST. 1867", "Tariffs", "Settle up") and plain clear body copy; no lorem ipsum, no external images

## TOKENS
- light: `--bg-primary:#e8d9b8` (aged paper); `--bg-secondary:#f0e4c8` (parchment); `--bg-tertiary:#d8c397` (rawhide); `--text-primary:#2c1608` (iron-black ink); `--text-secondary:#6b4a28` (faded ink); `--text-success:#4a6b2a` (sagebrush); `--text-error:#a11a0e` (dried-blood); `--primary:#7a2e17` (burnt sienna); `--secondary:#8a3d1f` (sienna); `--accent:#c99a3b` (dusty gold, decorative/large type only); `--star:#3a3226` (tin-star bronze); `--border-default:#8a3d1f`; `--border-error:#a11a0e`; `--border-success:#4a6b2a`; `#fefefe` only if near-white needed (never `#ffffff`)
- dark: `@media (prefers-color-scheme: dark)` on `:root:not(.light)` and `:root.dark`; `--bg-primary:#1a1008`; `--bg-secondary:#2a1a0e`; `--bg-tertiary:#3a2412`; `--text-primary:#f0e4c8`; `--text-secondary:#c9b08a`; `--text-success:#9cc06a`; `--text-error:#e2695a`; `--primary:#a34426`; `--secondary:#b05a33`; `--accent:#d4a94e`; `--star:#d8c397`; `--border-default:#6b4a28`; `--border-error:#e2695a`; `--border-success:#9cc06a`; `--shadow-sm:0 3px 10px rgba(0,0,0,0.5)`; `--shadow-md:0 8px 20px rgba(0,0,0,0.6)`
- shape: `--radius-sm:2px`; `--radius-md:4px`; `--radius-lg:8px`; `--radius-pill:999px`; `--shadow-sm:0 3px 10px rgba(44,22,8,0.24)`; `--shadow-md:0 8px 20px rgba(44,22,8,0.28)`; `--spacing-gap:16px`; `--space-1:4px`, `--space-2:8px`, `--space-3:12px`, `--space-4:16px`, `--space-6:24px`, `--space-8:32px`, `--space-12:48px`, `--space-16:64px`, `--space-24:96px`; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`; `--blur-none:0px`
- motion: `--transition-fast:150ms`; `--transition-normal:250ms`; `--ease-standard:cubic-bezier(0.3, 0, 0.2, 1)`
- effects: `--paper-grain: repeating-radial-gradient(circle at 25% 30%, rgba(44,22,8,0.06) 0px, transparent 3px, transparent 9px), repeating-linear-gradient(4deg, rgba(44,22,8,0.04) 0 1px, transparent 1px 6px)`; `--rope-frame: repeating-linear-gradient(135deg, #7a2e17 0 3px, #c99a3b 3px 6px)`; `--wood-grain: repeating-linear-gradient(88deg, rgba(44,22,8,0.10) 0 2px, transparent 2px 14px, rgba(44,22,8,0.05) 14px 16px, transparent 16px 42px), linear-gradient(180deg, var(--bg-tertiary), rgba(122,46,23,0.35))`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Rye` (`--font-display:'Rye','Ultra','Impact','Arial Black',serif`) + `Roboto Slab` (`--font-base:'Roboto Slab',Georgia,serif`); write font rules in longhand (never `font:` shorthand with variables)
- scale: `--text-xs:0.75rem`, `--text-sm:0.875rem`, `--text-base:1rem`, `--text-lg:1.125rem`, `--text-xl:1.375rem`, `--text-2xl:1.75rem`, `--text-3xl:2.25rem`, `--text-4xl:3rem`, `--text-5xl:4rem`; `clamp()` fluid sizing; Rye uppercase + slight tracking for h1, h2s, prices, step numbers, badges; never long paragraphs in Rye
- icons: Google Material Symbols (Outlined) only (`star`, `grade`, `receipt_long`, `schedule`, `fact_check`, `check`, `close`, `menu`, `expand_more`, `progress`, `dark_mode`, `light_mode`); no inline SVGs, local files, or emoji

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--ghost`, `.btn--danger`; `2px solid var(--primary)`, `--radius-sm`, `--transition-fast` + `--ease-standard`; hover `translateY(-1px)` + `--shadow-sm` (primary `--shadow-md`); `:focus-visible { outline: 2px dashed var(--star); outline-offset: 3px; }`; `.is-loading` swaps label for spinning `progress` icon; `[disabled]` `opacity: 0.45`; `.is-success` / `.is-error` (e.g. check icon + "Signed")
- card: `--bg-secondary` + `background-image: var(--paper-grain)`, `2px solid var(--secondary)`, `--radius-md`, `--shadow-md`; `:focus-within` border shifts to `--accent`; star-badge medallion (`--radius-pill`, `--primary` bg, `2px` gold border)
- other: `.input` has `2px` `--primary` border, `--radius-sm`, `--bg-secondary`, focus border `--accent` + `--shadow-sm`, valid/invalid `2px` `--border-success`/`--border-error`; FAQ disclosure rotates `expand_more` 180deg and closes on `Esc`; custom CSS only (no framework, order: tokens, base, layout, components, sections, utilities), BEM only; solid surfaces (`--blur-none: 0px`), no glow effects

## SECTIONS
- header: sticky flex row, `--wood-grain` surface, `4px` `--primary` bottom border, Rye wordmark + star icon, links (Features, How It Works, Pricing, FAQ), theme toggle, primary CTA "Open Your Ledger"; mobile `menu` drawer (`--z-dropdown`)
- hero: wanted-poster frame (outer `--rope-frame`, inner `2px dashed var(--star)`, `--space-12` padding, centered flex col); eyebrow `"★ ESTABLISHED 1867 ★"`, Rye h1 ("Honest Invoices, Settled Frontier-Fast"), 1-sentence subhead, primary CTA + ghost CTA ("See the Tariffs" -> `#pricing`), 5 decorative gold stars
- features: 3 `.card`s with star-badge icons (`receipt_long`, `schedule`, `fact_check`) covering invoicing, payment reminders, record-keeping
- how_it_works: 3 numbered steps (Rye numerals in star badges: sign up, post invoice, get paid) joined by `--rope-frame` divider on desktop, vertical with left rule on mobile
- testimonials: 3 aged frontier-letter cards with 5-star ratings (plus SR text alt), short quote, invented period name/trade
- pricing: 3 tiers ("Drifter" free, "Shopkeeper" middle highlighted with `"MOST POPULAR ★"` badge + `--rope-frame` border + stronger shadow + primary CTA, "Cattle Baron" premium); Rye price, period, 4-5 `check` lines
- faq: 5 accordion items over `--paper-grain` background
- cta: full-width `--wood-grain` band framed by `--rope-frame`, Rye h2, email `.input-group` showing loading -> success
- footer: `--wood-grain`, brand + tagline, 3 link columns (Product anchors; Company & Legal `href="#"` allowed), JS-injected current year + small star icons

## DO / DONT
- do: apply `--paper-grain` on `body`/cards/FAQ, `--wood-grain` on nav/CTA/footer, `--rope-frame` on hero/featured tier/CTA; collapse multi-col rows below `~48em` (breakpoints `~48em`, `~64em`)
- dont: use `#ffffff`, external images, glow effects, untokenized `backdrop-filter`, `--text-secondary` on `--accent`, `font:` shorthand with variables, inline SVGs, or emoji icons
