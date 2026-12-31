# THEME: Z-Shape
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Infographic-style Z-flow landing page; flat-friendly minimal shadows, crisp 3px dark-outlined CSS vector compositions, alternating tinted bands.
- brand: Real contextual English copy; zero lorem ipsum; one consistent naming convention throughout (BEM or fixed utility classes `.btn`, `.card`, `.band`, `.step-number`, `.pricing-tier`).

## TOKENS
- light: `--primary:#5DADE2` (Sky Blue); `--secondary:#F5B041` (Amber); accent red `#E74C3C`; dark slate `#34495E`; Twitter Blue `#1DA1F2`; light grey `#ECF0F1`; `--text-primary`/`dark text:#333333` (paired with `#34495E`); `--bg-primary:#fefefe` (never pure `#ffffff`); alternating bands `#fefefe` and `#ECF0F1`/light sky-blue tints; dark bands pair with light text; include `--bg-secondary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default` (`3px solid #333333` for flat vector outlines), `--border-error`, `--border-success`.
- dark: `@media (prefers-color-scheme: dark)` + `.dark` class; dark bands `#1f2a36` / `#283744` with light text (never pure black); distinct `.btn-danger` and downgrade/destructive tier styling in dark mode.
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`; `--shadow-sm`, `--shadow-md` (minimal flat-friendly shadows only); `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`; flat CSS geometric vector shapes with thick `3px solid #333333` outlines.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; hero character entrance fade/slide-in on load; zig-zag scroll-reveal via `IntersectionObserver` in `script.js` wrapped in `@media (prefers-reduced-motion: no-preference)`.

## TYPOGRAPHY & ICONS
- fonts: `--font-heading:"Oswald"` (Google Fonts, condensed bold uppercase headings); `--font-base:"Inter"` (Google Fonts, body).
- scale: Oswald bold uppercase display/section headings; Inter body copy.
- icons: Google Material Symbols only (sun/moon toggle, person glyph in hero anchor, numbered-circle feature icons, circle avatar icons, pricing check icons, FAQ chevron); zero inline SVG, zero local icon files.

## COMPONENT OVERRIDES
- btn: `.btn` 44x44px flex target; `.btn-danger` visually distinct in light and dark modes; loading CSS spinner with zero dimension shift.
- card: `.card` subtle border + `--shadow-sm`, hover `translateY(-2px)` + shadow shift, focus-within border highlight; `.pricing-tier` cards.
- other: Tailwind CSS (CDN or build) or clean custom CSS with `@layer`/`@apply`; `.band` alternating full-width sections; `.step-number` numbered badges; native `<details>`/`<summary>` FAQ accordion (CSS-only toggle, rotating chevron on `[open]`).

## SECTIONS
- header: theme toggle (sun/moon Material Symbol, `aria-pressed`/`aria-label`, `localStorage` + `prefers-color-scheme` fallback).
- hero: full-width `--bg-primary` tinted band; condensed bold uppercase Oswald headline, subheadline, primary CTA; opposite-side flat vector "character anchor" (CSS shapes + Material Symbols person icon + thick `3px` dark outline) starting Z-flow with entrance fade/slide-in.
- features: 3 `.card` items in flex row (wrap on mobile); Material Symbol inside `3px` dark-stroked numbered circle, bold title, short description.
- how_it_works: 3-step zig-zag numbered list (1, 2, 3); alternating bands (`#fefefe` -> light sky-blue -> `#fefefe`); step 1 icon-left/text-right, step 2 `flex-direction: row-reverse` (icon-right/text-left), step 3 icon-left/text-right; collapses vertically on mobile; `IntersectionObserver` reveal.
- testimonials: 2-3 quote cards on tinted band; Material Symbol avatar in thick-outlined circle, quote, name/role.
- pricing: 3 `.pricing-tier` cards; middle tier highlighted with Amber `#F5B041` border/badge; name, price, check-icon feature list, CTA button; distinct dark-mode destructive/downgrade tier styling.
- faq: native `<details>`/`<summary>` accordion styled via CSS only (no JS); chevron Material Symbol rotates on `[open]`.
- cta: high-contrast Sky Blue `#5DADE2` or Dark Slate `#34495E` band, light text, bold headline, single primary CTA button.
- footer: Dark Slate `#34495E` band, light text, secondary links flex row (column on mobile), small legal line.

## DO / DONT
- do: build character/avatar illustrations with CSS shapes + `3px solid #333333` outlines + Material Symbols; keep `script.js` strictly to theme toggle + scroll reveal.
- dont: use pure `#ffffff` or pure `#000000` backgrounds, inline SVGs, local icon files, or JS for FAQ toggling.
