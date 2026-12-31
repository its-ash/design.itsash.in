# THEME: Marble / Stone
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: luxury classical-museum (`claude-artisan/texture`); veined stone surfaces, gold hairlines, classical craftsmanship tone
- brand: English copy only; luxury museum/artisanal marble and stone vocabulary; no lorem ipsum

## TOKENS
- light: `--color-bg:#f7f4ee`; `--color-surface:#fdfcf9`; `--color-surface-strong:#efe9dd`; `--color-border:#d8cfbd`; `--color-text:#241f1a`; `--color-text-muted:#5c5346`; `--color-primary:#1f3d33`; `--color-accent:#b08a3e`; `--color-vein:#8a8272`; `--color-vein-dark:#38332b`; `--marble-veins`: diagonal vein-streak `linear-gradient` under stone-cream fill; `--gold-hairline:1px solid rgba(176,138,62,0.55)`; define `--text-success`, `--text-error`
- dark: derived charcoal-green stone backgrounds, cream text, muted gold veining under `@media (prefers-color-scheme:dark)` and `.dark`; enforce light-on-dark / dark-on-light contrast pairing
- shape: `--radius-sm:2px`; `--radius-md:4px`; `--radius-lg:8px`; `--radius-pill:999px`; `--shadow-sm`, `--shadow-md`, `--shadow-lg`; `--space-1`..`--space-24`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--ease-standard:cubic-bezier(0.2,0,0,1)`; `--transition-normal` easing on state changes

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` for `Cormorant Garamond` (`--font-sans`, body) and `Playfair Display` (`--font-display`, headings), fallback `Georgia, serif`
- scale: `--text-xs`..`--text-5xl`
- icons: Google Material Symbols exclusively

## COMPONENT OVERRIDES
- btn: marble-vein fill + `--gold-hairline` border; hover `translateY(-1px)` + `--shadow-sm`; focus `outline:2px solid var(--color-accent)` with offset; active `scale(0.97)`; define `.btn--primary` and visually distinct `.btn--danger` for light and dark modes
- card: `background:var(--marble-veins),var(--color-surface)`; `1px solid var(--color-border)`; `--radius-lg`; `--shadow-md`; hover `translateY(-2px)` + shadow shift; `:focus-within` border highlight
- other: inputs use gold accent focus ring; every raised surface (nav, cards, buttons) composites `--marble-veins` under stone-cream fill edged by `--gold-hairline`; Tailwind `@layer`/`@apply` or plain CSS mapped to `.btn`, `.card`, `.input`, `.badge`, `.nav`

## SECTIONS
- header: `.nav` raised marble-vein surface with gold hairline; links + light/dark toggle
- hero: headline, subheadline, primary CTA, `.badge`
- features: 3 `.card` items with Google Material Symbols
- how_it_works: 3 numbered steps
- testimonials: 3 classical-tone quote cards
- pricing: 3 tier cards; highlight middle tier with `.badge`
- faq: search `.input` + 5-6 accordion items (`<details>`/`<summary>` or ARIA-expanded buttons)
- cta: final CTA with newsletter `.input` + submit `.btn`
- footer: secondary links, newsletter support, social icons via Google Material Symbols, copyright

## DO / DONT
- do: composite `--marble-veins` under stone-cream fills on all raised surfaces with `--gold-hairline`; default flex containers to `align-items:center`; use consistent BEM naming (`.btn--primary`, `.card__title`)
- dont: use raw inline SVGs or local icon files; omit `--text-success`/`--text-error` or `.btn--danger`; break light/dark contrast pairing; leave lorem ipsum copy
