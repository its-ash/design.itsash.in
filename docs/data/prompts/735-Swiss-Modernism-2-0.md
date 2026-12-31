# THEME: Swiss Modernism 2.0
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1950s Swiss International Style executed with 2020s CSS; grid-based, typographic, functional, asymmetric, mathematical 8px spacing (4px micro only), flat and honest (zero gradients, zero glassmorphism, zero decorative shadows), sharp corners everywhere, single Swiss red accent hue; short declarative factual English copy (no hype adjectives).
- brand: coherent minimal modular product wordmark (e.g., `RASTER`, `Kern`, or `Modul`); English copy; `localStorage` key `theme`.

## TOKENS
- light: `--primary: #000000`; `--secondary: #F5F5F5`; `--accent: #E10600` (fills/markers/large UI); `--accent-strong: #B80500` (AA text/hover fill on light); `--on-accent: #FFFFFF` (5.0:1); `--bg-primary: #F5F5F5`; `--bg-secondary: #FEFEFE` (never `#ffffff`); `--text-primary: #000000`; `--text-secondary: #4A4A4A`; `--text-success: #1A7F37`; `--text-error: #B42318`; `--border-default: rgba(0, 0, 0, 0.15)`; `--border-error: #B42318`; `--border-success: #1A7F37`.
- dark: `html[data-theme="dark"]` + `@media (prefers-color-scheme: dark)` (when no explicit `data-theme`); `--primary: #FFFFFF`; `--secondary: #141414`; `--accent: #E10600`; `--accent-strong: #FF3B30`; `--on-accent: #FFFFFF`; `--bg-primary: #000000`; `--bg-secondary: #141414`; `--text-primary: #FFFFFF`; `--text-secondary: #A3A3A3`; `--text-success: #4ADE80`; `--text-error: #F97066`; `--border-default: rgba(255, 255, 255, 0.16)`; `--border-error: #F97066`; `--border-success: #4ADE80`.
- shape: `--radius-sm: 0; --radius-md: 0; --radius-lg: 0` (mandatory sharp corners); `--shadow-sm: 0 1px 0 rgba(0,0,0,0.06)` (borders preferred); `--shadow-md: 0 24px 64px rgba(0,0,0,0.32)` (modal/toast only); `--spacing-gap: 1rem`; `--space-1: .5rem; --space-2: 1rem; --space-3: 1.5rem; --space-4: 2rem; --space-6: 3rem; --space-8: 4rem; --space-12: 6rem; --space-16: 8rem`.
- motion: `--transition-fast: 120ms`; `--transition-normal: 240ms`; `--ease-standard: cubic-bezier(0.2, 0, 0, 1)` (rational, no bounce); `--z-dropdown: 10`; `--z-header: 30`; `--z-modal: 100`; `--z-toast: 200`.

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Inter', 'Helvetica Neue', Helvetica, Arial, sans-serif` (Google Fonts Inter 400;500;700;800, Helvetica system fallback).
- scale: `--text-xs: .75rem; --text-sm: .875rem; --text-base: 1rem; --text-lg: 1.25rem; --text-xl: 1.5rem; --text-2xl: 2rem; --text-3xl: 2.5rem; --text-4xl: 3rem`; hero `clamp(2.5rem, 6vw + 1rem, 4.75rem)`, weight 800, tracking `-0.02em`, leading `0.98`; display leading `0.95-1.05`; uppercase micro-labels `12px`, tracking `>=0.12em`, `--accent-strong`.
- icons: Google Material Symbols Outlined (20/24px, `currentColor`, `aria-hidden="true"`, used sparingly: `dark_mode`/`light_mode`, `menu`, `check`, `warning`, `close`, `check_circle`, `add`).

## COMPONENT OVERRIDES
- btn: sharp corners, weight 700, `padding: 0 1.5rem`; `.btn--primary` (`--primary` fill, inverse text), `.btn--accent` (`--accent` fill, `--on-accent`), `.btn--outline` (1px `--border-default`); hover shifts fill to `--accent-strong`; `:focus-visible` `2px solid var(--accent)`, `outline-offset: 2px`; `.btn--loading` CSS border spinner (`currentColor`); `.btn--danger` outlined only (1px `--border-error` + `--text-error` + `warning` icon, never solid fill).
- card: `--bg-secondary`, `1px solid var(--border-default)`, `border-radius: 0`, `padding: var(--space-4)`, `align-items: flex-start` (editorial top-align); `.card--interactive` hover `border-color: var(--accent)` + `translateY(-2px)`; `.card--skeleton` uses opacity pulse `0.55 -> 1` (no gradient); `.empty-state` hairline-bordered.
- other: macro-layout 12-col CSS Grid (`max-width: 80rem`, `repeat(12, 1fr)`, `gap: var(--spacing-gap)`, breakpoints `480/640/768/1024/1280px`; Flexbox reserved for component internals); native `<dialog class="modal">` via `showModal()` (`::backdrop rgba(0,0,0,0.6)`, triggered by Hero primary CTA & featured pricing CTA "Request early access"); `.toast`; `.input-group` `align-items: stretch` + `box-shadow` 2px focus ring + blur-after-touch validation; numbered micro-labels (`01 Features`..`06 Get started`) above 1px hairline rule; `scroll-margin-top: 5rem`.

## SECTIONS
- header: sticky solid `--bg-primary`, 1px bottom border, `--z-header`; cols 1-3 wordmark, cols 7-10 nav (Features, How it works, Pricing, FAQ), cols 11-12 theme toggle + primary CTA; `<768px` `menu` hamburger.
- hero: asymmetric left-weighted 12-col; `h1` cols 1-7; `--text-secondary` copy cols 1-5 (`max-width: 34rem`); CTA flex row (`.btn--accent` + `.btn--outline`); cols 9-12 pure-CSS decorative modular grid (`aria-hidden="true"`, hairline cells, 1 `--accent` block, oversized outlined numeral, no images/SVG).
- features: label `01 Features` (cols 1-4) + asymmetric intro (cols 8-12); three `.card--interactive` spanning 4 cols each (1-4, 5-8, 9-12; full-width `<1024px`), accent Material icon, `F.01` tag, h3, body, "Learn more".
- how_it_works: `02 How it works`; 3 x 4-col steps connected by continuous 1px top rule (left hairline rule on mobile); oversized `--text-4xl` 800 numerals `01 / 02 / 03` (`02` in `--accent`).
- testimonials: `03 Testimonials`; featured quote cols 1-7 (`--text-xl` 500, 2px `--accent` left border) + 2 secondary quotes stacked cols 8-12; 48px square `--primary` monogram tile (initials, no photos).
- pricing: `04 Pricing`; 3 x 4-col equal-height tiers ($0 / $12 per user/mo / $24 per user/mo); middle tier 2px `--accent` border + "Most popular" accent tab + `.btn--accent`; sides hairline + `.btn--outline`; tabular numerals, `check` features, fine print.
- faq: `05 FAQ`; cols 3-10 accordion, `<button aria-expanded>` + `role="region"`, Material `add` rotating 45deg, `grid-template-rows: 0fr -> 1fr`, one open at a time, 1px dividers.
- cta: `06 Get started`; full-bleed inverted band (light `#000000` bg/`#FFFFFF` text; dark `#FEFEFE` bg/`#000000` text); `h2` cols 1-8, 1-line copy, inline flex `.input-group` + `.btn--accent` (`<640px` stacks) -> loading -> inline success + `.toast` + privacy microcopy.
- footer: 1px top border, `--bg-secondary`; cols 1-4 wordmark + tagline + monogram; cols 5-12 Product/Company/Resources link lists; bottom bar (`justify-content: space-between`): copyright year, legal links, "Back to top", hover underline in `--accent-strong`.

## DO / DONT
- do: enforce 12-col Grid, 8px spacing multiples, sharp corners (`0`), 1px hairlines, pure color blocks, single Swiss red accent, and declarative factual copy.
- dont: use any gradients (even on skeletons), glassmorphism, decorative shadows, bounce easing, second accent colors, centered-everything symmetry, or `overflow-x: hidden` band-aids.
