# THEME: Acubi
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Korean-origin cyber-Y2K minimal fashion-tech aesthetic (2022-present); cool-toned grey, silver, black, white, metallic + muted; clean lines, low-rise restraint, edgy, understated; hairline chrome details, brushed-metal accents, generous negative space, mono micro-labels; technical understated English copy, sentence-case headings, short declarative lines, zero exclamation points, zero emojis
- brand: coherent Acubi archive/fashion brand ("ACUBI"); realistic English copy, zero lorem ipsum

## TOKENS
- light: derived "silver daylight" set under `@media (prefers-color-scheme: light)` + light override; `--bg-primary: #f2f3f5` (never `#ffffff`); `--bg-secondary: #e9ebef`; `--bg-elevated: #fefefe` (elevated cards only); `--text-primary: #121316`; `--text-secondary: #4e535c`; `--primary: #26282d`; `--text-on-primary: #f2f3f5`; `--secondary: #0369a1`; `--text-success: #047857`; `--text-error: #b91c1c`; `--border-default: #7f848e`; `--border-error: #b91c1c`; `--border-success: #047857`; `--metal-gradient: linear-gradient(135deg, #b9bec7 0%, #eef0f3 22%, #9298a1 48%, #dfe3e8 74%, #b9bec7 100%)`; `--shadow-sm/md/lg`: `rgba(16,19,22,0.10 / 0.12 / 0.16)`
- dark: theme-native `:root` default + `.dark`/`data-theme="dark"` (`localStorage['acubi-theme']`, OS fallback); `--bg-primary: #121316`; `--bg-secondary: #1c1e22`; `--bg-elevated: #26282d`; `--text-primary: #f2f3f5`; `--text-secondary: #a7abb3`; `--primary: #c7ccd4`; `--text-on-primary: #121316`; `--secondary: #7dd3fc`; `--text-success: #34d399`; `--text-error: #f87171`; `--border-default: #35383f`; `--border-error: #f87171`; `--border-success: #34d399`; `--metal-gradient: linear-gradient(135deg, #7d828c 0%, #dde1e6 22%, #6b6f78 48%, #c7ccd4 74%, #7d828c 100%)`; `--shadow-sm: 0 1px 3px rgba(0,0,0,0.4)`; `--shadow-md: 0 6px 20px rgba(0,0,0,0.5)`; `--shadow-lg: 0 16px 40px rgba(0,0,0,0.55)`
- shape: `--radius-sm: 2px` (buttons/inputs); `--radius-md: 4px` (cards); `--radius-lg: 8px`; `--radius-pill: 999px` (badges only); `--hairline: 1px solid var(--border-default)`; `--space-1..--space-24` (4/8/12/16/24/32/48/64/96px); `--spacing-gap: var(--space-4)`; `--z-nav: 200`; `--z-dropdown: 300`; `--z-modal: 400`; `--z-toast: 600`; max shell `1200px`
- motion: `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `--transition-fast: 150ms`; `--transition-normal: 300ms`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` (400, 500, 600, 700) + `IBM Plex Mono` (400, 500); `--font-base: 'Inter', 'Helvetica Neue', 'Pretendard', system-ui, sans-serif`; `--font-display: 'Inter', 'Helvetica Neue', 'Pretendard', sans-serif` (weight 600, tight tracking); `--font-mono: 'IBM Plex Mono', ui-monospace, monospace`
- scale: `--text-xs: 0.75rem`..`--text-5xl: 3.8rem` fluid via `clamp()`; body `letter-spacing: 0.01em`; `.mono-label` uppercase, `letter-spacing: 0.08em`, `--text-xs`/`--text-sm`, `--text-secondary`
- icons: Google Material Symbols Outlined (`.material-symbols-outlined`); `dark_mode`, `light_mode`, `menu`, `check`, `progress_activity`

## COMPONENT OVERRIDES
- btn: `--radius-sm`, `--bg-elevated`, `var(--hairline)`, weight 500; `.btn--primary` metal-gradient (text `#0a0b0d`, weight 600, >=4.5:1 against all stops - lighten dark stop to `#9298a1` or fall back to `var(--primary)` + `var(--text-on-primary)`); `.btn--ghost` (transparent, hairline underline on hover); `.btn--danger`, `.btn--sm`; hover `border-image: var(--metal-gradient) 1` or `--secondary` border; focus `1px solid var(--secondary)` offset 3px; active `scale(0.97)`; `.is-loading` (`progress_activity`); `.is-success`/`.is-error`
- card: `--bg-secondary`, `--radius-md`, `var(--space-6)` padding, `1px` `border-image: var(--metal-gradient) 1` top hairline, `--shadow-md`; hover `translateY(-2px)` + `--shadow-lg`; focus-within top edge shifts to `--secondary`; `.card--skeleton` metal shimmer; `.state--empty`
- other: signature `1px` brushed-metal `border-image: var(--metal-gradient) 1` hairline on nav bottom, card top, and button hover (note `border-image` ignores `border-radius`, acceptable at 2px, use solid border on larger radii); `.input` (`--bg-elevated`, `--hairline`, `--radius-sm`, focus `box-shadow: 0 0 0 1px var(--secondary)`); `@layer tokens, base, layout, components, states, utilities`; BEM (`.nav`, `.btn`, `.card`, `.input`, `.badge`, `.mono-label`, `.faq__trigger`)

## SECTIONS
- header: sticky `.nav` (`--bg-secondary`/elevated, subtle backdrop blur allowed, metal hairline bottom edge, `--z-nav`); left wordmark "ACUBI" (`letter-spacing: 0.2em`), anchors (`SYSTEM`, `PROTOCOL`, `SIGNALS`, `ACCESS`, `FAQ`), theme toggle, `.btn--sm` "Enter archive"; `<768px` collapses to `menu` dropdown (`--z-dropdown`)
- hero: full-viewport centered col; `.badge` mono eyebrow (e.g., "SEOUL / EST. 2022 - CYBER-Y2K MINIMAL"), display `h1`, muted sub-line, `.btn--primary` "Enter the archive" + `.btn--ghost` "View the drop"; ultra-subtle repeating `linear-gradient` low-alpha hairline grid background; compact mono stats row below CTAs
- features: "01 / SYSTEM" mono eyebrow + `h2` + muted intro; 3 `.card`s (`minmax(240px, 1fr)`): `.badge` Material icon chip, `h3`, muted copy, optional hairline-underline link
- how_it_works: "02 / PROTOCOL"; 3 desktop-row steps connected by hairline rules; oversized mono numeral (`01`/`02`/`03`) in `--text-secondary`, `h3`, muted copy
- testimonials: "03 / SIGNALS"; 3 `<figure>` quote cards with hairline left edge or oversized mono quote glyph, CSS circular mono initials avatar (`--bg-elevated` + `--hairline`), name, muted handle (e.g., `@mina.exe`)
- pricing: "04 / ACCESS"; 3 tier cards (`Signal` free / `Chrome` featured / `Archive` top); middle `.card--featured` (metal hairline frame, `--shadow-lg`, `.badge` "MOST SELECTED", slight desktop scale/offset); 4-5 `check` rows; `.btn--primary` featured, default others
- faq: "05 / FAQ"; 5 accordion items (`h3 > button.faq__trigger`, `grid-template-rows: 0fr -> 1fr`) covering fit/sizing, shipping, returns, care, authenticity; single col `max-width: 720px`
- cta: "06 / TRANSMIT"; full-width `--bg-elevated` panel with metal hairline frame + `--shadow-lg`; display headline, muted line, email `.input-group` + `.btn--primary` "Transmit" (~1s `.is-loading` -> `.is-success` "Signal received. Welcome to the archive."); muted disclaimer "No spam. Unsubscribe with one click."
- footer: top hairline; brand block (wordmark + blurb) + `SHOP` (New drop, Base layers, Hardware, Gift cards), `COMPANY` (Journal, Stores, Careers, Contact), `LEGAL` (Terms, Privacy, Shipping, Returns); social row of Material icon buttons (`aria-label`, hairline-underline hover); bottom bar copyright + mono tag (e.g., "DESIGNED IN THE COLD")

## DO / DONT
- do: restrict chrome to 1px `border-image: var(--metal-gradient) 1` hairlines; suppress transitions on `<html>` until first paint; validate zero horizontal scroll down to 360px
- dont: use retro kitsch, neon Y2K colors, thick borders, glassmorphism blobs, large-surface gradients, exclamation points, emojis, or duplicate token names
