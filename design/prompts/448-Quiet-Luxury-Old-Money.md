# THEME: Quiet Luxury / Old Money
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2022-present anti-logo stealth wealth minimalism (post-'Succession' costuming, Loro Piana-adjacent); muted neutrals (camel, cream, navy), near-still motion, generous `--space-24` section rhythm; sole ornament is 1px muted-gold `--hairline` repeated on nav, cards, and inputs
- brand: discreet letterspaced text wordmark only (e.g. "HARRINGTON & SONS") in nav and footer, visually weightless; no logo/icon marks, no raster images/external assets; original understated English copy, complete sentences, zero exclamation marks, zero hype words ("revolutionary", "unlock", "game-changing"), zero lorem ipsum

## TOKENS
- light: default `:root`; `--color-bg:#f6f2e9` (`--bg-primary`), `--color-surface:#fffdf8` (`--bg-secondary`), `--color-surface-strong:#ece3d1`, `--color-border:#d9cdad` (`--border-default`), `--color-text:#2a2620` (`--text-primary`), `--color-text-muted:#6b6153` (`--text-secondary`), `--color-primary:#1f2a44` (`--primary`), `--color-accent:#a9825c` (`--secondary`; decorative/hairlines/icons/large text only on cream; darken to `#7d5f42` for small AA text), `--color-hairline:#b8a575`, `--text-success:#4a6b52`, `--text-error:#9c4a3f`, `--border-success:#7d9a84`, `--border-error:#c48a7e`; near-white fallback `#fefefe`, never `#ffffff`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` on `<html>`; `--color-bg:#15171e`, `--color-surface:#1c1f28`, `--color-surface-strong:#252935`, `--color-border:#363b4a`, `--color-text:#efe9da`, `--color-text-muted:#a89e8c`, `--color-primary:#e8e0cb` (action color inverts), `--color-accent:#c9a273`, `--color-hairline:#7c6c49`, `--text-success:#9dbb9f`, `--text-error:#d69a8f`, `--border-success:#5d7a63`, `--border-error:#8a5a50`
- shape: `--radius-sm:2px`, `--radius-md:4px`, `--radius-lg:6px`, `--radius-pill:999px` (`.badge` only); `--shadow-sm:0 1px 2px rgba(42,38,32,0.06)`, `--shadow-md:0 4px 12px rgba(42,38,32,0.08)`, `--shadow-lg:0 12px 28px rgba(42,38,32,0.10)`; `--hairline:1px solid var(--color-hairline)`; `--space-1:4px`, `--space-2:8px`, `--space-3:12px`, `--space-4:16px`, `--space-6:24px` (`--spacing-gap`), `--space-8:32px`, `--space-12:48px`, `--space-16:64px`, `--space-24:96px`; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`
- motion: `--transition-fast:150ms`, `--transition-normal:300ms`, `--ease-standard:cubic-bezier(0.4,0,0.2,1)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` with `preconnect`; `--font-display:'Cormorant Garamond','Canela','Times New Roman',Georgia,serif` (weights 400/500/600 + italic; headlines, pull quotes); `--font-sans:'Inter','Neue Haas Grotesk','Helvetica Neue',system-ui,sans-serif` (weights 400/500; body, labels, buttons, nav); `--font-mono:ui-monospace,monospace`
- scale: `--text-xs:0.75rem`, `--text-sm:0.875rem`, `--text-base:1rem`, `--text-lg:1.125rem`, `--text-xl:1.375rem`, `--text-2xl:1.75rem`, `--text-3xl:2.25rem`, `--text-4xl:3rem`, `--text-5xl:4rem`; hero `h1` `clamp(2.5rem, 6vw, var(--text-5xl))`; labels/eyebrows small-caps `text-transform:uppercase; letter-spacing:var(--letterspace-label)` (`0.08em`) at `--text-xs`
- icons: Google Material Symbols Outlined (`font-variation-settings:'FILL' 0,'wght' 300`), used sparingly (features, step markers, pricing checks, `dark_mode`/`light_mode`, `menu`, `expand_more`); no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: pure custom CSS + strict BEM (`block__element--modifier`, no Tailwind); `.btn`, `.btn--primary`, `.btn--ghost`, `.btn--success`, `.btn--error`, `.btn--danger` (muted brick tones in light/dark); uppercase letterspaced sans, hairline border, `--radius-sm`; hover shifts border to `--color-hairline`, text to `--color-primary`, `--shadow-sm`; focus ring `2px solid var(--color-primary)` offset 2px; active `translateY(1px)`; `.is-loading` 1px hairline-colored spinner or gently rotating Material Symbol; dark mode `.btn--primary` inverts to cream bg `var(--color-primary)` with navy text `#1f2a44`
- card: `.card` surface bg, hairline border, `--radius-md`, `--shadow-sm`, `--space-8` padding, top-aligned editorial interior (justified flex exception); interactive hover `translateY(-2px)` + `--shadow-md`; focus-within border shifts to `--color-primary`; `.card--skeleton` shimmer; `.card--empty` Material Symbol + guidance text
- other: `.input` full-width, surface bg, no box border, single bottom hairline, `--radius:0`, focus bottom hairline `--color-primary`; `.badge` sole pill element; FAQ `<button aria-expanded>` accordion with hairline dividers and rotating `expand_more`; no modals

## SECTIONS
- header: sticky `--color-surface` bar, bottom hairline, discreet letterspaced wordmark, small-caps sans links (Features, How It Works, Pricing, FAQ) + theme toggle (`localStorage` key `theme`); below 768px `menu` button dropdown at `--z-dropdown`
- hero: full-width centered flex col, `--space-24` rhythm; small-caps eyebrow (`.badge`/label), single muted-gold hairline ornament, `h1` `--font-display` fluid `clamp(2.5rem, 6vw, var(--text-5xl))` in navy, muted `--text-lg` subcopy (`max-width:~60ch`), `.btn--primary` + ghost `.btn` (or hairline-underlined link); typography + whitespace only
- features: 3 `.card`s in flex row (col on mobile); outlined Material Symbol in accent camel, small-caps label, serif heading, muted body copy
- how_it_works: 3 steps separated by hairline dividers (vertical desktop, horizontal mobile); oversized serif numeral (`01`/`02`/`03`) in `--color-hairline`, small-caps step label, muted description
- testimonials: 3 quote cards (or 1 featured centered quote flanked by hairlines); `--font-display` italic quote, small-caps muted sans attribution (e.g. "J. M., Geneva"); static layout, no carousel
- pricing: 3 `.card` tiers; middle tier subtle emphasis (`--color-surface-strong` bg or navy header band + `.badge` "Most Requested"); serif tier name, price, Material check feature list, `.btn--primary` featured / `.btn` elsewhere
- faq: 5-6 items in hairline-separated accessible accordion
- cta: full-width `--color-surface-strong` panel (inverted in dark), centered flex col; serif headline, muted subcopy, email `.input-group` + `.btn--primary` submit with inline `aria-live` / `--z-toast` feedback
- footer: top hairline border, muted multi-col flex layout (col on mobile); wordmark, small-caps column labels, secondary links (About, Journal, Contact, Careers, Privacy, Terms) with hairline-colored underline on hover, copyright line

## DO / DONT
- do: author pure custom CSS + BEM only; keep 1px `--hairline` as sole ornament; invert `.btn--primary` to `#e8e0cb` bg with `#1f2a44` text in dark mode; darken light-mode accent text to `#7d5f42` for AA
- dont: use gradients, glows, neon accents, loud shadows, pill radii outside `.badge`, exclamation marks, hype copy, visible logo marks, raster images, inline SVGs, Tailwind, or modals
