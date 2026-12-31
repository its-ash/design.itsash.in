# THEME: Vienna Secession
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Vienna Secession (1897-1905), Art Nouveau warmth inside an Art Deco geometric grid (Klimt, Moser, Hoffmann, Wiener Werkstatte); strict symmetry, squared geometry, gold leaf, restrained CSS-only ornament, inscriptional lettering
- brand: Invent one coherent fictional artisan design atelier/studio (e.g., "Atelier Ver Sacrum"); refined, craftsmanlike, slightly ceremonial English copy; adapt Secession motto "To every age its art, to art its freedom"; zero lorem ipsum

## TOKENS
- light: Default `:root`; `--color-bg: #f2ede1` (warm parchment); `--color-surface: #fefefe` (overrides `#ffffff`); `--color-surface-strong: #e9e1cd`; `--color-border: #1a1a1a`; `--color-text: #1a1a1a`; `--color-text-muted: #5c5647`; `--color-primary: #b8942f` (gold leaf); `--color-accent: #6b1f2a` (wine red, focus/destructive); `--color-violet: #4b3a63` (badges/testimonial accents); `--text-success` / `--border-success: #466b52`; `--text-error` / `--border-error: #b3261e` (distinct from `--color-accent`)
- dark: `.dark` and `@media (prefers-color-scheme: dark)` (`.dark` wins); `--color-bg: #16130d`; `--color-surface: #211c13`; `--color-surface-strong: #2d2617`; `--color-border: #b8942f`; `--color-text: #f2ede1`; `--color-text-muted: #b3a684`; `--color-primary: #cfa64c`; `--color-accent: #b85a6e`; `--color-violet: #6d568f`; `--text-success` / `--border-success: #8fb573`; `--text-error` / `--border-error: #e08a76`
- shape: `--radius-sm/md/lg: 0px`, `--radius-pill: 999px` (`.badge` only); `--shadow-sm: 0 1px 0 rgba(26,26,26,.2)`, `--shadow-md: 0 2px 0 rgba(26,26,26,.25)`, `--shadow-lg: 0 4px 0 rgba(26,26,26,.3)` (dark mode alphas `.55/.6/.65`); `--space-1`..`--space-24`, `--spacing-gap: 24px`; `--z-dropdown: 1000`, `--z-modal: 1050`, `--z-toast: 1100`; signature: `--grid-squares` (repeating gold-square gradient), `--gold-border: 4px solid var(--color-primary)`, `--square-corner: 10px`
- motion: `--transition-fast: 120ms`, `--transition-normal: 240ms`, `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; disable all animations under `prefers-reduced-motion: reduce`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts + `preconnect`; `--font-display: 'Cinzel'` (headlines, prices, step numerals; inscriptional caps, `letter-spacing: .06em` to `.12em`, uppercase where specified); `--font-base` / `--font-sans: 'Josefin Sans'` (body, nav, buttons)
- scale: `--text-xs`..`--text-5xl`; fluid `clamp()` for hero `h1`
- icons: Google Material Symbols (Outlined) only; gold color seated inside 48px square frame with `2px` `--color-text` border; `dark_mode`/`light_mode`, `check` (square-framed), `expand_more` (180deg rotation)

## COMPONENT OVERRIDES
- btn: 2px solid border, hard offset shadow, 0px radius; primary keeps dark text (`#1a1a1a`) on gold in both modes + 4px `--grid-squares` bottom edge; hover `translate(-1px,-1px)` + `--shadow-md`; active `translate(0,0)`, `box-shadow: none`; focus-visible `2px solid var(--color-accent)` offset 2px; `.btn--loading` gold CSS border-spinner or animated Material `progress` icon; `.btn--danger` built on `--color-accent`; `.btn--success`/`.btn--error` with icon + label
- card: `--color-surface`, 2px border, 0px radius, 6px `--grid-squares` top band, `--space-6` padding; hover `translateY(-2px)` + `--shadow-md`; `:focus-within` border shifts to gold; `.card--skeleton` shimmer; empty state class defined
- other: `.badge` only element with `--radius-pill: 999px` (violet fill); `.input` focus gold border + `box-shadow: 0 0 0 2px var(--color-primary)`; `.theme-toggle` 44x44px with gold square band on hover; canonical base classes `.nav`, `.btn`, `.card`, `.input`, `.badge` extended with BEM

## SECTIONS
- header: Sticky `.nav` (surface bg, 6px `--grid-squares` bottom border); Cinzel wide-tracked wordmark; links (Features, Process, Testimonials, Pricing, FAQ); `.theme-toggle`; primary CTA "Join the Atelier"; <768px collapses to menu button (`--z-dropdown` flex-column panel)
- hero: 2-col flex (stacks mobile); left: violet `.badge` eyebrow, fluid uppercase Cinzel `h1` with gold-accented keyword, `--color-text-muted` intro, primary + secondary buttons, small trust line; right: CSS-only ornamental panel (concentric square frames, gold square grid fill, `--square-corner` corner marks, `--gold-border`, `--grid-squares` top/bottom bands; zero images)
- features: Cinzel `h2` + muted intro; 3 `.card`s in wrapped flex row (`flex: 1 1 280px`, 1 col mobile, 3 across >=768px); square-framed Material icon, Cinzel title, Josefin copy
- how_it_works: 3 bordered blocks with oversized gold Cinzel numerals `01 / 02 / 03`, title, 3-stage atelier journey copy; connected by horizontal `--grid-squares` band (vertical on mobile)
- testimonials: 3 quote cards with oversized Cinzel gold quote mark, quote body, name + role, violet `.badge` accents; subtle hover lift
- pricing: 3 cards (Apprentice / Craftsman / Master); middle featured (`--gold-border`, `--color-surface-strong`, violet "Most Popular" badge, slight desktop scale); Cinzel name, price, square-framed `check` feature list, CTA (primary on Craftsman, secondary on others)
- faq: 5-6 button-triggered accordion items (`grid-template-rows: 0fr -> 1fr` or `max-height`, `--transition-normal`, 180deg `expand_more` rotation)
- cta: Full-bleed band with `--grid-squares` top/bottom bands, centered flex column, Cinzel headline adapting Secession motto, supporting line, email `.input-group` (side-by-side input + primary btn, stacked mobile; loading -> `aria-live` success, error border + icon on invalid email)
- footer: 6px `--grid-squares` top edge; wrapped flex columns: brand (wordmark + 1-line desc), Studio (About, Journal, Contact), Support (FAQ, Help), Legal (Privacy, Terms); bottom bar with `©` + Secession motto in muted text

## DO / DONT
- do: Execute theme initialization synchronously first in `script.js`; build all ornament (square grids, concentric frames, corner marks, laurel-inspired repeating gradients) in pure CSS; keep gold as accent (full-gold fills limited to primary button and featured pricing border); include `color-scheme` meta for both modes
- dont: Put light text on gold; use `border-radius > 0` outside `.badge`; use blur shadows, image assets, inline SVGs, or raw hex/arbitrary Tailwind values outside canonical tokens
