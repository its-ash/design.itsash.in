# THEME: Brazilian Political Symbols
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2026+ digital political debate; serious editorial and data-journalism outlet; authoritative, informative, structured, critical, modern, clear, impactful, unbiased; abstract geometric civic graphics, mini bar charts, direct distraction-free transitions (no parallax, scroll hijacking, autoplay carousels, or looping decorative motion)
- brand: Independent Brazilian political news and analysis platform decoding political symbols, institutions, and electoral data (e.g. "Simbolo - The Brazilian Political Review"); 100% English copy (proper nouns with diacritics allowed); strictly non-partisan (no party or candidate references, promotion, or visual favoritism; civic/institutional motifs only)

## TOKENS
- light: `:root`: `--primary: #001F3F` (brand navy); `--secondary: #36454F` (charcoal); `--bg-primary: #FEFEFE` (never `#FFFFFF`); `--bg-secondary: #F1F4F8`; `--text-primary: #001F3F`; `--text-secondary: #36454F`; `--text-success: #1B7A3A`; `--text-error: #CC0000`; `--border-default: #D8DFE7`; `--border-error: #CC0000`; `--border-success: #2ECC40`; `--accent-alert: #CC0000`; `--accent-gold: #FFD700` (badges/hover underlines only, never text on light); `--accent-orange: #FF8C00` (data-viz series only on light); `--accent-green: #2ECC40` (data-viz/success graphics); `--ink: #000000` (footer bottom bar); `--on-primary: #FEFEFE`; `--focus-ring: #CC0000`; `--shadow-sm`/`--shadow-md` using `rgba(0,31,63,.12)` / `rgba(0,31,63,.16)`
- dark: mandatory (`@media (prefers-color-scheme: dark) { :root:not(.light) }` + `.dark` on `<html>`, `localStorage` + deferred `script.js` + masthead toggle, overriding light-only source spec): `--primary: #0E3A66`; `--secondary: #9FB3C8`; `--bg-primary: #001225`; `--bg-secondary: #0A2A4A`; `--text-primary: #F2F6FA`; `--text-secondary: #A9BDD1`; `--text-success: #2ECC40`; `--text-error: #FF6B6B`; `--border-default: #24466B`; `--border-error: #FF6B6B`; `--border-success: #2ECC40`; `--accent-alert: #CC0000`; `--accent-gold: #FFD700`; `--accent-orange: #FF8C00`; `--accent-green: #2ECC40`; `--ink: #000000`; `--on-primary: #F2F6FA`; `--focus-ring: #FFD700`; `--shadow-sm`/`--shadow-md` using `rgba(0,0,0,.55)` / `rgba(0,0,0,.6)`
- shape: `--radius-sm: 4px`; `--radius-md: 8px`; `--radius-lg: 16px`; `--spacing-gap: 1.5rem`; `--spacing-section: clamp(4rem, 8vw, 6.5rem)`; `--container-max: 1200px`; `--container-pad: clamp(1rem, 4vw, 2rem)`; `--z-header: 900`; `--z-dropdown: 1000`; `--z-modal: 1100` (reserved); `--z-toast: 1200` (reserved)
- motion: `--transition-fast: 0.15s`; `--transition-normal: 0.4s`; `--ease-standard: ease-in-out`; restrained once-per-element IntersectionObserver reveal (opacity + `8px` `translateY`); `scroll-padding-top` for sticky masthead; reduced motion disables transforms, reveals, and smooth scroll (loading spinners exempt)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Roboto` (400/500/700, `--font-base`); `Playfair Display` (700/800, `--font-heading` for headings and card titles); `Roboto Mono` (400/500, `--font-mono` for statistics, step numerals, data labels)
- scale: fluid `clamp()` sizing; breakpoints 768px/1024px
- icons: Google `Material Symbols Outlined`; glyphs include `add` (rotating FAQ trigger), `dark_mode`, `light_mode`, check/error/social icons

## COMPONENT OVERRIDES
- btn: Roboto 500 uppercase with letter-spacing; `.btn--primary` (`--primary` bg, `--on-primary` text), `.btn--outline` (2px `--primary` border; light border/text in dark), `.btn--ghost`, `.btn--danger` (alert-red bg, white text); focus `outline: 2px solid var(--focus-ring); outline-offset: 2px`
- card: `--bg-secondary`, 1px `--border-default`, `--radius-md` (invert to `--bg-primary` on `--bg-secondary` section bands); hover `translateY(-2px)` + `--shadow-md` + border shift; `.skeleton` & `.empty-state` classes defined
- other: clean custom CSS only (NO Tailwind, NO JS libraries); BEM exclusively with required blocks `.political-graphic`, `.data-visualization`, `.statistic-highlight`; NO modals, dialogs, or toasts (mobile nav dropdown only at `--z-dropdown`, moves focus to first link on open, returns to toggle on close)

## SECTIONS
- header: sticky masthead (`--bg-primary`, `border-bottom: 2px solid var(--accent-alert)`, `--z-header`); Playfair Display wordmark; anchor links; theme toggle; hamburger (<768px)
- hero: light bg, navy serif `h1`, uppercase kicker with short 2px `--accent-alert` underline, unbiased subcopy, `.btn--primary` "Explore the Analysis" + `.btn--outline` "Our Methodology", CSS-only `.political-graphic` (`aria-hidden="true"`, layered plenary arc via `conic-gradient` + ballot grid via `repeating-linear-gradient` + ascending bars in navy/red/gold/orange, `aspect-ratio` & `clamp()`), 3 `.statistic-highlight` items (e.g. "35+ institutions monitored", "5,000+ documents analyzed", "100% independent funding"; Roboto Mono numeral + label, hover sweeps 2px gold `::after` underline and shifts numeral toward `--accent-alert` via `--transition-fast`)
- features: 3 cards: (1) Symbol Lexicon (flags, coats of arms, institutional iconography), (2) Electoral Data Hub (includes CSS `.data-visualization` mini bar chart with visible mono labels), (3) Critical Analysis (non-partisan methodology breakdowns); Material icon, serif title, copy, text link
- how_it_works: 3 steps `01`/`02`/`03` (`--font-mono`, `--accent-alert` numerals) connected by CSS timeline line (horizontal desktop, vertical mobile): choose institutions/symbols -> explore sourced analysis -> receive weekly critical briefing
- testimonials: 3 quote cards; serif pull-quote, oversized gold quote mark, CSS initials-circle avatar (no raster images), Brazilian names and civic roles (political scientist, investigative journalist, civics educator); hover quote-highlight micro-interaction
- pricing: 3 tiers: "Citizen" (Free), "Analyst" (R$ 39/month, featured: gold border + "Most Popular" badge), "Institution" (R$ 129/month); check-icon feature lists, per-tier CTAs, 1-line independence/funding note
- faq: 5-6 accordion items (independence/funding, methodology, data sources, bias policy, cancellation); first item open by default; rotating `add` icon
- cta: full-width `--primary` navy band (`--on-primary` text), serif headline, email `.input-group`, microcopy ("No spam. Unsubscribe anytime.")
- footer: dark navy surface; brand + 1-line mission, 3 secondary link groups (Platform, Company, Legal), Material social icons, `--ink` (`#000000`) bottom bar with copyright and independence tagline

## DO / DONT
- do: write clean custom CSS only; keep all imagery civic/institutional; pair `.data-visualization` bars with visible mono labels; implement full dark mode despite light-only source spec
- dont: never reference or favor any real Brazilian party or candidate; never use `#FFFFFF`, Tailwind, raster images, SVG, modals/toasts, parallax, scroll hijacking, autoplay carousels, or looping decorative motion
