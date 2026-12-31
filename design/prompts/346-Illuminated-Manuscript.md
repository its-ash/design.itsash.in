# THEME: Illuminated Manuscript
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Cultural & Heritage (500-1500 CE); hand-ruled aged vellum & parchment, historical pigments (rubric red, gold leaf, ultramarine, sepia, verdigris), sharp 2px panels with ornamented corners, low candlelight shadows, CSS-only illumination (no images).
- brand: "Scriptorium" (name refinable if concept stays coherent): digital archive of high-resolution illuminated manuscript facsimiles, scholarly marginalia, conservation-grade color rendering; refined, scholarly, warm modern English with medieval flavor ("Begin your folio journey"), never Middle English, never gimmicky; real copy everywhere, zero lorem ipsum or placeholders.

## TOKENS
- light: `--bg-primary: #f3e6c4` (aged vellum, never `#ffffff`; `#fefefe` only if near-white needed); `--bg-secondary: #f8edd0`; `--bg-strong: #efdbaa`; `--text-primary: #2a1a10` (iron-gall ink); `--text-secondary: #5a4632`; `--primary: #7a1f2b` (rubric red); `--secondary: #b8860b` (goldenrod); `--gold: #c9971f`; `--blue: #1e3a6e` (ultramarine); `--border-default: #7a5a1e`; `--text-success`/`--border-success` verdigris green (e.g., `#2f6b4f`); `--text-error`/`--border-error` saturated crimson distinct from `--primary` (e.g., `#b3261e`); body radial gold glow.
- dark: "Candlelit Scriptorium" (`@media (prefers-color-scheme: dark)` + `.dark` on `<html>`): `--bg-primary: #1e1409`; `--bg-secondary: #2a1c0f`; `--bg-strong: #33220f`; `--text-primary: #f3e6c4`; `--text-secondary: #cbb488`; `--primary: #a63a46`; `--secondary: #d4a017`; `--gold: #e3b64e`; `--blue: #6b8cc4`; `--border-default: #8a6a2a`; subdue radial gold glow; pure `#000` forbidden; pigment identity & AA contrast verified for all tokens, focus rings, borders, badges.
- shape: `--radius-sm`, `--radius-md`, `--radius-lg: 2px` (sharp hand-ruled panels); `--radius-pill: 999px`; `--shadow-sm: 0 1px 3px rgba(42,26,16,0.25)`; `--shadow-md: 0 4px 10px rgba(42,26,16,0.3)` (optional `--shadow-lg`); `--spacing-gap`; max-width `~72rem`; `--z-dropdown: 100`, `--z-modal: 1000`, `--z-toast: 1100`; canonical verbatim signature tokens: `--gilt-border`, `--vine-rule`, `--illum-corner`.
- motion: `--transition-fast: 150ms`, `--transition-normal: 300ms`, `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `scroll-margin-top` for sticky nav; `prefers-reduced-motion` disables transforms, shimmer, and smooth scroll.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` with `preconnect`: `--font-base: 'EB Garamond', 'Palatino', Georgia, serif` (400/500/600/700 + italics); `--font-display: 'UnifrakturMaguntia', 'Cinzel', serif` (UnifrakturMaguntia 400; Cinzel optional for subheads & Roman numerals).
- scale: `--font-display` strictly for large display headings and wordmark ONLY (never body, buttons, labels, error text); rubricated section eyebrows in `--primary` letter-spaced small caps; ornate gilded drop caps (`::first-letter` or `.drop-cap`, full word intact for screen readers) opening hero prose + 1 paragraph per major section (gold letter on rubric-red medallion or rubric letter on gold); italic EB Garamond for marginalia & quotes.
- icons: Google Material Symbols (Rounded) exclusively; `light_mode`/`dark_mode`, pricing `check`, FAQ `expand_more`, feature gold medallions, modal close.

## COMPONENT OVERRIDES
- btn: `.btn--primary` (rubric red ground, parchment text, gold border, `translateY(-1px)` hover), `.btn-danger`; EB Garamond 600; `:focus-visible` ring in `--secondary`/`--gold` (2px offset); consistent active state (`scale(0.97)` or `translateY(0)`).
- card: `.card` with `--bg-secondary`, 2px `--border-default`, `--radius-lg` (`2px`), `--shadow-md`, gilt inner 1px gold rule (`::before`), `--illum-corner` gold dots; hover `translateY(-2px)` + `--shadow-md`->`--shadow-lg` (or gold glow); focus-within gold/red border highlight; `.card--skeleton` shimmer; empty state fallback.
- other: CSS organized in `@layer` (`tokens -> base -> layout -> components -> utilities`); BEM (`block__element--modifier`); `.input:focus` uses `--primary` border + 3px gold-tinted shadow; gilt frames, `--vine-rule` horizontal dividers, marginalia offset into wide margins (`>=48rem`, inline or hidden on mobile without overflow); CSS-only ornament (gradients, borders, pseudo-elements).

## SECTIONS
- header: sticky; blackletter wordmark, anchor links (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, primary CTA ("Enter the Archive"), gilt bottom border + `--vine-rule` underneath; wraps/collapses cleanly on mobile.
- hero: rubricated eyebrow, `.badge` ("A Digital Scriptorium"), blackletter `<h1>`, opening prose with gilded drop cap, supporting subhead, 2 CTAs (`.btn--primary` + secondary), decorative marginalia.
- features: 3 cards (e.g., Gold-Leaf Facsimiles, Living Marginalia, Conservation-Grade Color); Material icon in gold medallion, title, prose with drop cap or rubricated initial, hover lift.
- how_it_works: 3 steps with Roman numerals I, II, III in gold medallions (Cinzel or blackletter), connected by `--vine-rule` on desktop (vertical column on mobile): Digitize the folio -> Curate the scholarship -> Illuminate the reading experience.
- testimonials: 3 manuscript-styled quotes (rubricated opening marks, italic EB Garamond) in cards with `--illum-corner` flourishes; plausible scholarly attributions (conservator, medieval studies professor, curator).
- pricing: 3 tiers (e.g., Apprentice free, Scribe featured, Patron) with `align-items: stretch` (documented flex exception); featured tier has gold `.badge` ("Most Illuminated"), emphasized gilt border, elevated styling, `.btn--primary`; `check` feature lists.
- faq: 5-6 accordion items with rotating `expand_more`.
- cta: framed panel (gilt border + `--vine-rule`), blackletter headline, supporting line, email capture form (`aria-live` inline confirmation, or accessible modal).
- footer: `--vine-rule` top border, secondary links (About the Scriptorium, Collections, Conservation, Privacy, Terms, Contact), fictional copyright small print in `--text-secondary`.

## DO / DONT
- do: extend canonical tokens (`--gilt-border`, `--vine-rule`, `--illum-corner`) verbatim without renaming or deleting; validate every section, state, focus ring, border, and badge in BOTH light and dark modes for WCAG AA.
- dont: use pure `#ffffff` or pure `#000`/`#000000`; use neon colors or rounded panels (`>2px`); use `--font-display` on body, buttons, labels, or error text; use Middle English, image assets, raw inline SVGs, local fonts/icons, or emoji.
