# THEME: Carbon Design System
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: IBM (2017-present) flat-platform, restrained, enterprise, data-dense; Corporate & SaaS; 2x grid; near-zero radius; 1px hairline borders; signature 2px solid bottom border (`--underline-active`) on inputs, active nav links, and buttons
- brand: invented enterprise SaaS product (e.g. enterprise data/analytics platform); confident, concrete English copy with real-sounding metrics, names, roles, prices; no lorem ipsum

## TOKENS
- dark: default in `:root`; `--color-bg`/`--bg-primary` `#161616`; `--color-surface`/`--bg-secondary` `#262626`; `--color-surface-strong` `#393939`; `--color-border`/`--border-default` `#525252`; `--color-text`/`--text-primary` `#f4f4f4`; `--color-text-muted`/`--text-secondary` `#c6c6c6`; `--color-primary`/`--primary` `#4589ff` (darken dark-mode primary button fill to `#0f62fe` if white text fails 4.5:1, keeping `#4589ff` for links/accents); `--color-accent`/`--secondary` `#08bdba`; `--text-success`/`--border-success` `#42be65`; `--text-error`/`--border-error` `#ff8389`; `--grid-tint` `rgba(255,255,255,0.02)`
- light: `[data-theme="light"]` + `@media (prefers-color-scheme: light)`; `--color-bg`/`--bg-primary` `#f4f4f4`; `--color-surface`/`--bg-secondary` `#fefefe`; `--color-surface-strong` `#e0e0e0`; `--color-border`/`--border-default` `#8d8d8d`; `--color-text`/`--text-primary` `#161616`; `--color-text-muted`/`--text-secondary` `#525252`; `--color-primary`/`--primary` `#0f62fe`; `--color-accent`/`--secondary` `#007d79`; `--text-success`/`--border-success` `#24a148`; `--text-error`/`--border-error` `#da1e28`; `--grid-tint` `rgba(0,0,0,0.02)`
- shape: `--radius-sm`/`--radius-md`/`--radius-lg` `0px`; `--radius-pill` `2px`; `--underline-active` `2px solid var(--color-primary)`; `--shadow-sm` `0 1px 2px rgba(0,0,0,0.3)`; `--shadow-md` `0 2px 6px rgba(0,0,0,0.35)`; `--shadow-lg` `0 4px 12px rgba(0,0,0,0.4)` (soften alpha in light); 2x spacing `--space-1` `4px`, `--space-2` `8px`, `--space-3` `16px`, `--space-4` `16px`, `--space-6` `24px`, `--space-8` `32px`, `--space-12` `48px`, `--space-16` `64px`, `--space-24` `96px`, `--spacing-gap` `16px`; container `max-width: 1584px`; breakpoints `672px`, `1056px`; `--z-dropdown` `1000`, `--z-modal` `2000`, `--z-toast` `3000`
- motion: `--transition-fast` `70ms`; `--transition-normal` `110ms`; `--ease-standard` `cubic-bezier(0.2, 0, 0.38, 0.9)`

## TYPOGRAPHY & ICONS
- fonts: IBM Plex Sans (400, 500, 600) bound to `--font-sans`, `--font-display`, `--font-base`; IBM Plex Mono (400, 500) bound to `--font-mono`
- scale: `--text-xs` to `--text-5xl`; expressive scale (large, tight headings) for hero and section titles; productive scale (compact, data-dense) for pricing tables, footer link grids, dashboard mock
- icons: Google Material Symbols Outlined (`dark_mode`/`light_mode`, feature/step icons, check marks, chevrons, hamburger, form validation, avatar fallbacks)

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--secondary`, `.btn--danger`; min height `48px`; `0px` radius; `--text-sm` label; hover `#4c4c4c` on surface-strong in dark (contrast-valid light equivalent); focus `outline: 2px solid var(--color-primary); outline-offset: -2px`; active `#6f6f6f` in dark, max `scale(0.97)`; `.btn--secondary` ghost with hairline border or text link with 2px bottom accent
- card: `.card`, `.card--skeleton`, `.card--empty`; `--color-surface` bg, 1px `--color-border`, `0px` radius; featured card `border-top: var(--underline-active)`; hover `--shadow-sm` to `--shadow-md` or border shift, max `translateY(-2px)`
- other: hand-written custom CSS only (no Tailwind/frameworks); strict BEM (`block__element--modifier`); adopt `.nav`, `.input`, `.badge`; `.input` focus uses 2px bottom `--underline-active` + inset box-shadow; one minimal inline `<head>` theme-bootstrap script (`localStorage` key `carbon-theme` -> `data-theme`) permitted to prevent FOUC; no modals/popups

## SECTIONS
- header: sticky (`--z-dropdown`); semibold IBM Plex Sans wordmark; anchor links (Features, How It Works, Pricing, FAQ) with 2px bottom accent on hover/active; theme toggle; primary CTA; mobile hamburger vertical menu
- hero: expressive `h1` up to `--text-5xl`, paragraph, primary + secondary buttons; CSS-only abstract enterprise dashboard panel (hairline-bordered surface, mono data rows, `--grid-tint` bg, 1 small `.badge`)
- features: 3 `.card`s with Material Symbol icon, `h3`, body copy
- how_it_works: 3 steps with mono numerals (`01` / `02` / `03`), icon, title, copy; hairline connector on desktop, stacked on mobile
- testimonials: 3 quote cards with quote text, IBM Plex Mono initials avatar tile, name, role, company
- pricing: 3 tiers; middle tier elevated (`border-top: var(--underline-active)` + `.badge` "Recommended"); check-icon feature lists; per-tier CTA
- faq: 5-6 `<button aria-expanded>` accordion items with 180deg rotating chevron
- cta: headline, short copy, email-capture form (label + `.input` + submit with ~1.2s loading -> check icon + `aria-live="polite"`)
- footer: 3-4 columns of secondary links (`href="#"` with real word/phrase labels) + legal line with auto-updating year

## DO / DONT
- do: keep dark theme default in `:root`; derive every padding/margin/gap strictly from `--space-*`; validate contrast in both themes
- dont: use `#ffffff` (use `#fefefe` for near-white); use Tailwind or CSS frameworks; add modals/popups; use external images, inline SVGs, or local icons
