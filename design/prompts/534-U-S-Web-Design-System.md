# THEME: U.S. Web Design System
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Flat, high-legibility, trust-first U.S. federal aesthetic; subtle shadows only (never heavy depth); plain-language English copy (short sentences, zero jargon); Section 508 focus.
- brand: Coherent civic or public-service fictional product in plain-language English.

## TOKENS
- light: `--color-bg:#ffffff` (`#fefefe` if near-white needed); `--color-surface:#f0f0f0`; `--color-surface-strong:#e6e6e6`; `--color-border:#a9aeb1`; `--color-text:#1b1b1b`; `--color-text-muted:#565c65`; `--color-primary:#005ea2`; `--color-accent:#b50909`; `--color-primary-dark:#1a4480`; `--color-focus:#2491ff`; `--gov-band:linear-gradient(180deg,var(--color-primary-dark) 0%,var(--color-primary-dark) 70%,var(--color-accent) 70%,var(--color-accent) 100%)`; `--trust-rule:4px solid var(--color-primary)`.
- dark: `@media (prefers-color-scheme:dark)` & `.dark`; `--color-bg:#1b1b1b`; `--color-surface:#21282e`; `--color-surface-strong:#2b333a`; `--color-text:#fefefe`; `--color-text-muted:#a9aeb1`; `--color-primary:#58b0ff` (contrast-adjusted on dark surfaces); `--color-accent:#b50909` kept distinct for destructive actions.
- shape: `--radius-sm:4px`; `--radius-md:6px`; `--radius-lg:8px`; `--radius-pill:999px`; `--shadow-sm`, `--shadow-md`, `--shadow-lg` (subtle only); `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast`, `--transition-normal`; `--ease-standard:cubic-bezier(0.2,0,0,1)`; button active `scale(0.97)`; card hover `translateY(-2px)`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Public Sans` (`--font-base`, `--font-display`; official USWDS typeface); `Roboto Mono` (`--font-mono` if needed).
- scale: High-legibility federal hierarchy; plain-language short sentences.
- icons: Google Material Symbols only; no inline SVGs or local icon files.

## COMPONENT OVERRIDES
- btn: Primary uses `--color-primary` bg, white text, `border-bottom:3px solid var(--color-accent)` (trust rule); hover shifts toward `--color-primary-dark`; focus `outline:3px solid var(--color-focus); outline-offset:2px`; `.btn-danger` uses `--color-accent:#b50909` in both themes.
- card: `--color-surface` bg, `border-left:var(--trust-rule)`, `--shadow-sm`, `--radius-sm`; hover `--shadow-md` or `translateY(-2px)`.
- other: Tailwind CSS or clean CSS via `@layer`/`@apply` mapped to tokens; consistent BEM naming (`.btn--primary`, `.card__title`).

## SECTIONS
- header: Nav with `--gov-band` top edge (deep federal-blue rule + thin red hairline); reachable theme toggle (`Switch to dark mode` / `Switch to light mode`).
- hero: Headline, subheadline, primary CTA button, secondary link-button; `--gov-band` rule along top of page.
- features: 3 cards, each with Material Symbol icon, title, description.
- how_it_works: 3 numbered steps with connecting visual rhythm.
- testimonials: Quote cards with attribution.
- pricing: 3 tiers; middle tier visually emphasized with `Most popular` badge; each tier has a CTA button.
- faq: Accessible accordion (`<details>`/`<summary>` or ARIA `button`+`region`), 5-6 plain-language questions.
- cta: Full-width band using `--color-primary-dark` bg, light text, primary action button (optional email capture form).
- footer: Multi-column secondary links, plain-language legal/privacy links.

## DO / DONT
- do: Pair light backgrounds with dark text and vice versa in both modes; apply `--gov-band` on nav top edge and `--trust-rule` on every card's left border; write real plain-language copy.
- dont: Heavy depth shadows; jargon or lorem ipsum; inline SVGs or local icons; relying solely on color to communicate state.
