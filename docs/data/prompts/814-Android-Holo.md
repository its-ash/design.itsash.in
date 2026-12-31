# THEME: Android Holo
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2011-2014 pre-Material Android (Honeycomb, Ice Cream Sandwich, Jelly Bean stock UI, Google Now, Holo Dark/Light); near-black chrome, minimal flat surfaces, single glowing cyan/holo-blue accent for every interactive highlight, thin geometric condensed sans with uppercase labels, glow substituting for drop-shadow elevation
- brand: invent one consistent fictional product identity suited to retro-Android/Holo; English copy throughout; single accent discipline (cyan only for interactive highlights; red for destructive/error; green for confirmation; no other accent hues)

## TOKENS
- dark: **Holo Dark is base `:root`** (default): `--color-bg:#000000`; `--color-surface:#0c0f10`; `--color-surface-2:#171b1c`; `--color-text:#e8f7fa`; `--color-text-muted:#8a9a9d`; `--color-primary:#33b5e5`; `--color-primary-bright:#8fdce8`; `--color-divider:#2a2f30`; `--color-danger:#ff4444`; `--color-success:#99cc00` (Holo green); aliases `--primary:var(--color-primary)`, `--secondary:var(--color-primary-bright)`, `--bg-primary:var(--color-bg)`, `--bg-secondary:var(--color-surface)`, `--text-primary:var(--color-text)`, `--text-secondary:var(--color-text-muted)`, `--text-success:var(--color-success)`, `--text-error:var(--color-danger)`, `--border-default:var(--color-divider)`, `--border-error:var(--color-danger)`, `--border-success:var(--color-success)`; `--holo-underline:linear-gradient(90deg,transparent,var(--color-primary),transparent)`; `--bg-image:none`
- light: **Holo Light** under `@media (prefers-color-scheme:light)` and `.theme-light` (or `[data-theme="light"]`), `localStorage` persistence: `--color-bg:#f3f3f3` (never `#ffffff`); `--color-surface:#fefefe`; `--color-surface-2:#e5e5e5`; `--color-text:#171b1c`; `--color-text-muted:#5f6b6d`; `--color-primary:#0077aa`; `--color-primary-bright:#005f82`; `--color-divider:#d1d1d1`; `--color-danger:#cc0000`; `--color-success:#4d7c0f`; `--shadow-glow:0 0 8px rgba(0,119,170,0.35), 0 0 1px rgba(0,119,170,0.6)`; `--shadow-glow-strong:0 0 16px rgba(0,119,170,0.55), 0 0 2px rgba(0,119,170,0.8)`
- shape: `--radius-sm:0px`, `--radius-md:2px`, `--radius-lg:2px`, `--radius-pill:999px`; `--blur-none:0px`; glow-only elevation `--shadow-sm:0 0 1px rgba(51,181,229,0.35)`, `--shadow-md:var(--shadow-glow)`, `--shadow-glow:0 0 8px rgba(51,181,229,0.55), 0 0 1px rgba(51,181,229,0.9)`, `--shadow-glow-strong:0 0 16px rgba(51,181,229,0.75), 0 0 2px rgba(143,220,232,0.9)`; space `--space-1:4px`, `--space-2:8px`, `--space-3:12px`, `--space-4:16px`, `--space-6:24px`, `--space-8:32px`, `--space-12:48px`, `--space-16:64px`, `--space-24:96px`, `--spacing-gap:var(--space-4)`; `--z-nav:90`, `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`
- motion: `--ease-standard:linear` (era-authentic crisp timing); `--transition-fast:0.1s`; `--transition-normal:0.2s`; `prefers-reduced-motion:reduce` disables transitions, spinner rotation, shimmer, and smooth scrolling

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Roboto Condensed` (300/400/700) -> `--font-sans:'Roboto Condensed','Droid Sans','Helvetica Neue',Arial,sans-serif`, `--font-display:'Roboto Condensed','Droid Sans',sans-serif`; Google Fonts `Roboto Mono` -> `--font-mono:'Droid Sans Mono',ui-monospace,monospace` (local fallback retained); uppercase + `letter-spacing:0.05em-0.1em` on nav links, buttons, badges, card titles, kickers, tier names, footer headings; body stays sentence case
- scale: `--text-xs:0.6875rem`, `--text-sm:0.8125rem`, `--text-base:0.9375rem`, `--text-lg:1.0625rem`, `--text-xl:1.25rem`, `--text-2xl:1.5rem`, `--text-3xl:2rem`, `--text-4xl:2.75rem`, `--text-5xl:3.5rem`
- icons: Google Material Symbols Outlined via `<link>`; glyphs: `dark_mode`, `light_mode`, `menu`, `person`, `check`

## COMPONENT OVERRIDES
- btn: uppercase condensed label; hover border -> `--color-primary`, text -> `--color-primary-bright`, primary intensifies to `--shadow-glow-strong`; focus-visible renders `--shadow-glow` ring (>=3:1 contrast); active `background:rgba(51,181,229,0.12)` + `scale(0.97)`; loading rotating cyan CSS arc or animated Material icon; disabled opacity `0.35`, grayscale; `.btn--danger` uses `--color-danger` + red glow
- card: `--color-surface`, 1px `--border-default` hairline, `--radius-md` (2px); hover border -> `--color-primary` + soft glow (`translateY(-2px)` optional, never drop shadow); focus-within primary border + glow; `.card--skeleton` cyan-tinted shimmer over `--color-surface-2`; variants `.card--feature`, `.card--step`, `.card--testimonial`, `.card--pricing`, `.card--featured`
- other: `.input` Holo underline field (transparent bg, bottom hairline `--border-default`; focus switches to 2px primary bottom border + glow); `.badge` uppercase condensed; FAQ `<button aria-expanded>` + answer region, rotating chevron, hover cyan text or `--holo-underline`, focus-visible glow ring; preserve base `.nav`, `.btn`, `.card`, `.input`, `.badge` BEM blocks

## SECTIONS
- header: sticky `.nav` (`--z-nav`), uppercase condensed wordmark, anchor links (`--holo-underline` on hover), theme toggle (`dark_mode`/`light_mode`), `.btn--primary`; mobile `menu` button (`aria-expanded`) opens dropdown at `--z-dropdown` or wraps cleanly
- hero: full-bleed near-black band, kicker `.badge`, condensed uppercase `<h1>` with glowing cyan `text-shadow` on key phrase (only place text may glow), muted subcopy, `.btn--primary` + `.btn`, faint pure-CSS cyan radial glow behind composition
- features: 3 `.card--feature` cards in flex row, glowing cyan Material Symbol icon, uppercase title, muted copy
- how_it_works: 3 `.card--step` items with oversized glowing cyan `01 / 02 / 03` numerals (mono or condensed), thin cyan connector line (horizontal desktop, hidden/vertical mobile), uppercase titles + copy
- testimonials: 3 `.card--testimonial` cards with `--holo-underline` accent, quote, `person` Material Symbol inside bordered glowing circle, name + muted uppercase role
- pricing: 3 `.card--pricing` tiers; middle `.card--featured` (primary border, glow, "MOST POPULAR" `.badge`, `.btn--primary`); uppercase tier name, large condensed price, cyan `check` feature list, muted fine print
- faq: 5-6 accordion items with rotating chevron and `--holo-underline` hover
- cta: full-width `--color-surface-2` band, uppercase headline, subcopy, inline `.input-group` Holo underline email + `.btn--primary`, privacy microcopy
- footer: `<footer>` with top divider, 3-4 link columns (Product, Company, Resources, Legal), brand, copyright, small print; link hover cyan + `--holo-underline`

## DO / DONT
- do: order `style.css` as verbatim Holo Dark `:root` -> semantic aliases -> Holo Light overrides -> base `.nav/.btn/.card/.input/.badge` -> extensions and sections; add `scroll-margin-top` for sticky nav; validate AA contrast in both Holo Dark and Holo Light
- dont: write any `box-shadow` with y-offsets (glow substitutes for all drop shadows); use `#ffffff` in light mode (`#f3f3f3` bg / `#fefefe` surface); introduce any accent hue besides cyan (red error/danger and green confirmation only); add text glow outside hero key phrase
