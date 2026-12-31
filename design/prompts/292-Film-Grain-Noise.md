# THEME: Film Grain / Noise
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Retro & Pop; analog film heritage, cinematic, tactile, warm; subtle photographic grain layered over every major surface (body, nav, cards, hero, footer) and warm radial gradients to prevent banding
- brand: invented analog-film product (e.g. photo editor or preset library for authentic film grain and film-stock emulation); English copy

## TOKENS
- light: ("Analog Paper", `[data-theme="light"]`, `@media (prefers-color-scheme: light)` fallback on `:root:not([data-theme])`) `--color-bg:#f2ecdf`; `--color-surface:#e9e1d2`; `--color-surface-strong:#ded4c1`; `--color-border:#c4b79f`; `--color-text:#26211c`; `--color-text-muted:#6e6252`; `--color-primary:#a35c1e`; `--color-accent:#4e7a63`; reduce grain intensity per theme while preserving AA contrast; never `#ffffff` (`#fefefe` max near-white, prefer warm paper)
- dark: (default in `:root`, "Darkroom", localStorage key `filmgrain-theme`) `--color-bg:#211d1a`; `--color-surface:#2b2622`; `--color-surface-strong:#35302a`; `--color-border:#4a423a`; `--color-text:#f2ece2`; `--color-text-muted:#bdb2a3`; `--color-primary:#d98c4a` (fill pairs w/ `#211d1a` text); `--color-accent:#7fa08f` (fill pairs w/ `#16241d` text); extend `--color-success`, `--color-error`, `--color-border-success`, `--color-border-error`; `--grain-image: url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='120' height='120'><filter id='n'><feTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='2' stitchTiles='stitch'/><feColorMatrix type='saturate' values='0'/></filter><rect width='100%25' height='100%25' filter='url(%23n)' opacity='0.5'/></svg>")`; `--grain-opacity:0.16`
- shape: `--radius-sm:4px`; `--radius-md:8px`; `--radius-lg:14px`; `--radius-pill:999px`; `--shadow-sm:0 2px 6px rgba(0,0,0,0.35)`; `--shadow-md:0 8px 20px rgba(0,0,0,0.42)`; `--shadow-lg:0 18px 40px rgba(0,0,0,0.5)`; `--space-1:4px`; `--space-2:8px`; `--space-3:12px`; `--space-4:16px`; `--space-6:24px`; `--space-8:32px`; `--space-12:48px`; `--space-16:64px`; `--space-24:96px`; `--spacing-gap:16px`; `--z-dropdown:1000`; `--z-modal:1100`; `--z-toast:1200`
- motion: `--ease-standard:cubic-bezier(0.2, 0, 0, 1)`; `--transition-fast:150ms`; `--transition-normal:300ms`; state transitions `var(--transition-normal) var(--ease-standard)`

## TYPOGRAPHY & ICONS
- fonts: `--font-sans:'Inter','Helvetica Neue',Arial,sans-serif`; `--font-display:'Fraunces','Georgia',serif` (substitutes Canela); `--font-mono:'IBM Plex Mono',ui-monospace,monospace`; Google Fonts `<link>`; mono uppercase letter-spaced "film-credit" kickers above Fraunces display headlines
- scale: `--text-xs:0.75rem`; `--text-sm:0.875rem`; `--text-base:1rem`; `--text-lg:1.125rem`; `--text-xl:1.375rem`; `--text-2xl:1.75rem`; `--text-3xl:2.25rem`; `--text-4xl:3rem`; `--text-5xl:4rem`; `--space-24` section rhythm
- icons: Google Material Symbols (Rounded); `dark_mode`/`light_mode`, `expand_more` (180deg rotate), `format_quote`, `check`, stars

## COMPONENT OVERRIDES
- btn: `.btn--primary` (amber fill, dark text), `.btn--ghost` (transparent, border), `.btn--danger` (`--color-error`, distinct in both themes); hover `translateY(-1px)` + `--shadow-md`; focus `--color-primary` outline + offset; active `translateY(0)` or `scale(0.97)`
- card: grain surface (`--color-surface` + `--grain-image`), `--color-border`, `--radius-lg`, `--shadow-md`; interactive hover `translateY(-2px)`; `.card--skeleton`, `.card--empty`
- other: vanilla custom CSS + BEM exclusively (`.nav`, `.btn`, `.card`, `.input`, `.badge`, `.nav__link`, `.faq__item`); CSS Grid allowed for 2D multi-card grids; input focused ring `rgba(217,140,74,0.28)` + primary border; single permitted SVG is `--grain-image` texture in `style.css`

## SECTIONS
- header: sticky `.nav` on grain surface; display-font wordmark, anchor links, theme toggle (`filmgrain-theme`), compact CTA; mobile hamburger menu
- hero: mono film-credit kicker, Fraunces headline, subcopy, `.btn--primary` + `.btn--ghost` (scroll to Pricing / Final CTA), grainy warm radial gradient (`radial-gradient(...), var(--grain-image)`), optional pure-CSS pseudo-element film-frame/sprocket motifs
- features: 3 cards (1-col mobile, 3-col desktop); Material icon, title, copy
- how_it_works: 3 steps w/ mono numerals `01 / 02 / 03`, desktop connecting rule (collapses on mobile), icon + title + copy
- testimonials: 3 cards; serif or `format_quote` icon, CSS circular initials avatar, name + muted role, optional star icons
- pricing: 3 tiers; middle tier featured (primary border, "Most Popular" `.badge`, elevated shadow); `check` icon lists; featured CTA `.btn--primary`
- faq: 5-6 real questions; `<details>`/`<summary>` preferred w/ `expand_more` 180deg rotation
- cta: centered display headline, `.input-group` email capture; loading -> success w/ `aria-live` confirmation
- footer: grain surface; secondary link groups (Product, Company, Resources), muted text, copyright

## DO / DONT
- do: preserve canonical `--color-*`/`--space-*`/`--radius-*` prefixes; layer grain on body, nav, cards, hero, footer and over gradients in both themes
- dont: use `#ffffff`, Tailwind, modals/popups, raw inline SVGs (outside `--grain-image`), or proprietary `Suisse Int'l`/`Canela` fonts
