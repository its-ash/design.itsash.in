# THEME: Risograph
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1980s stencil printing -> 2010s indie-zine revival; limited bright spot-ink palette, visible misregistration & grain, overprint `multiply`/`screen` blends, handmade, imperfect, zine-like; custom CSS in `@layer` (`tokens -> base -> layout -> components -> utilities`); BEM naming
- brand: indie-zine / print-studio English copy; no external images/photos (CSS halftone/overprint art, initials in ink circles for avatars)

## TOKENS
- light: `--bg-primary:#f3ecde`; `--bg-secondary:#f3ecde` (cards differentiate via 2px borders + halftone fills); `--text-primary:#1a1a1a`; `--text-secondary:#444444`; `--primary:#ff5b45`; `--secondary:#0078bf`; extended spot inks `--ink-yellow:#ffd200`, `--ink-green:#00a95c`, `--ink-pink:#ff48b0`; `--text-success:#00713f`; `--text-error:#b3001b`; `--border-default:#1a1a1a`; `--border-success:#00a95c`; `--border-error:#d40029`; `--blend-overprint:multiply`
- dark: Black Paper (fluoro ink on black paper) under `@media (prefers-color-scheme: dark)` and `.dark`; `--bg-primary:#161412`; `--bg-secondary:#211d19`; `--text-primary:#f3ecde`; `--text-secondary:#b8b0a3`; `--border-default:#f3ecde` (cream borders); bright spot inks preserved; `--blend-overprint:screen` (ink shapes glow on black paper)
- shape: `--radius-sm:0px`; `--radius-md:2px`; `--radius-lg:4px`; `--radius-pill:999px`; hard offset misregistration shadows (never soft blurs): `--shadow-sm:3px 3px 0 0 var(--secondary)`, `--shadow-md:6px 6px 0 0 var(--primary)`; `--spacing-gap:24px`, `--space-1` (4px) to `--space-24` (96px), max-width `~1120px`; `--grain` CSS `data-URI` noise on fixed `body::before` (`pointer-events:none`, opacity `~0.06` light / `~0.1` dark); `--halftone:radial-gradient(var(--primary) 30%, transparent 31%) 0 0 / 6px 6px`; subtle `-0.75deg` to `0.75deg` tilt on select cards/badges/stickers (never body text)
- motion: `--transition-fast:120ms`; `--transition-normal:240ms`; `--ease-standard:linear` (mechanical print feel); `--z-dropdown:1000`; `--z-modal:2000`; `--z-toast:3000`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-base:'Space Grotesk', system-ui, sans-serif`, `--font-display:'Archivo Black', sans-serif` (display headings with second-ink `text-shadow` e.g. `3px 3px 0 var(--secondary)`), `--font-mono:'Space Mono', monospace` (kickers/numerals)
- scale: fluid sizing, Space Mono uppercase kickers & `01 / 02 / 03` numerals, Archivo Black `h1`
- icons: Google Material Symbols Rounded exclusively (`dark_mode`, `light_mode`, check, error, chevron, etc.); raw inline SVG icons & local icon files forbidden (CSS `data-URI` grain/noise texture permitted)

## COMPONENT OVERRIDES
- btn: 2px solid border, hard offset shadow; `.btn--primary` (primary ink fill, `#111` text), `.btn--secondary` (blue ink), `.btn--ghost`, `.btn--danger` (if added, distinct in both modes); hover `translate(-1px,-1px)` + growing offset shadow; active `translate(1px,1px)` shadow collapse (or `scale(0.97)`); `.is-loading` rotating dashed ring or pulsing Material Symbol; `.is-success`/`.is-error`
- card: `--bg-secondary`, 2px `--border-default`, `--radius-md`; hover `translateY(-2px)` + growing misregistration shadow; `:focus-within` border shifts to `--secondary`; `.card--skeleton` grain-sweep shimmer; `.card--empty` with Material Symbol
- other: `.input` 2px `--primary` outline focus ring, check/error Material Symbols + `aria-live="polite"`; FAQ uses `<button aria-expanded>` accordion with rotating chevron Material Symbol (no modals for FAQ)

## SECTIONS
- header: sticky wordmark, anchor links, Material Symbol theme toggle, CTA; mobile hamburger (`--z-dropdown`)
- hero: `.badge`, Space Mono uppercase kicker, Archivo Black `h1` with misregistration `text-shadow`, subcopy, primary+secondary CTAs, CSS halftone/overprint artwork (primary + blue inks)
- features: 3 cards with Material Symbol in ink circle, title, desc; pink/blue/yellow spot-ink rotation
- how_it_works: 3 steps with Space Mono `01 / 02 / 03` numerals, dashed connector line (hidden on mobile), titles & copy
- testimonials: 3 quote cards in responsive grid; halftone initial avatars in ink circles, quote, name, role
- pricing: 3 tiers; featured middle tier with ink bg, cream text, slightly rotated "Most Popular" badge, check-icon lists, per-tier CTAs
- faq: 5-6 accessible `<button aria-expanded>` accordion items
- cta: blue overprint ink panel (`mix-blend-mode:var(--blend-overprint)`), headline, email capture form with loading -> success/error feedback
- footer: 2px top border, 3-4 secondary link cols, Material Symbol social icons with `aria-label`, copyright, mini wordmark

## DO / DONT
- do: enforce hard solid offset shadows, second-ink `text-shadow` misregistration, `body::before` grain overlay, `mix-blend-mode:var(--blend-overprint)` (`multiply` light / `screen` dark), one spot ink per section focus
- dont: soft blur shadows, spot inks on small body text, external photos/images, inline SVG icons, rotation on body text blocks, Tailwind or external JS libs
