# THEME: Soft Editorial
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Literary, elegant, warm-classical, quiet 2010s Sunday-supplement mood; Cormorant Garamond headlines on warm parchment/paper; gentle sage, blush, and lemon block washes; generous whitespace, minimal decoration
- brand: Fictional literary product (e.g., "Marginalia", a quiet reading journal); warm editorial English copy; no lorem ipsum

## TOKENS
- light: `--bg-primary: #F5F0E5` (warm parchment canvas); `--bg-secondary: #F2EEDF` (paper panels/cards); `--primary: #E1A4C2` (pink); `--secondary: #7A9A7A` (sage); `--sage: #7A9A7A`; `--blush: #E8B0A8`; `--lemon: #E8D870`; `--pink: #E1A4C2`; wash variants (tinted bg blocks only): Sage `#B7C7A8`, Blush `#E8C9B6`, Lemon `#D6DD63`, or `color-mix(in srgb, var(--sage|--blush|--lemon) 14-18%, transparent)`; `--text-primary: #2A241B` (ink); `--text-secondary: #6B5F4E` (muted ink); `--text-success: #4C6B4C`; `--text-error: #9C3D2E`; `--border-default: #DCD4C2`; `--border-error: #9C3D2E`; `--border-success: #4C6B4C`
- dark: "lamplight ink" override (`.dark` + `prefers-color-scheme: dark`, light paper default first paint, `localStorage` key `"theme"`): `--bg-primary: #211B13`; `--bg-secondary: #2B241A`; `--text-primary: #F2EEDF`; `--text-secondary: #CFC5AD`; `--primary: #E1A4C2`; `--secondary: #9DBE9D`; `--sage: #9DBE9D`; `--blush: #EFBFB6`; `--lemon: #EFE28A`; `--text-success: #A9C9A9`; `--text-error: #E8A18C`; `--border-default: rgba(242, 238, 223, 0.16)`; `--border-error: #E8A18C`; `--border-success: #A9C9A9`
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px`; `--shadow-sm: 0 1px 2px rgba(42, 36, 27, 0.06)` (dark `rgba(0, 0, 0, 0.35)`); `--shadow-md: 0 6px 18px rgba(42, 36, 27, 0.10)` (dark `rgba(0, 0, 0, 0.45)`); `--spacing-gap: clamp(4rem, 8vw, 8rem)` (vertical section gaps); `--z-dropdown: 10`; `--z-modal: 100`; `--z-toast: 200`
- motion: `--transition-fast: 200ms`; `--transition-normal: 350ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; theme `background-color`/`color` transition at `var(--transition-normal)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-display: 'Cormorant Garamond', Georgia, serif` (400, 500, 600, italic 400); `--font-base: 'Inter', system-ui, sans-serif` (400, 500, 600)
- scale: headlines, pull quotes, prices, step numerals in `--font-display` with fluid `clamp()`; hero `h1` `clamp(2.75rem, 6vw, 5rem)`; body/nav/buttons/labels in `--font-base` at `1.125rem`, `line-height: 1.7`
- icons: Google Material Symbols Rounded (`<span class="material-symbols-rounded">`); `light_mode`, `dark_mode`, `menu`, `check`, `expand_more`, `progress`

## COMPONENT OVERRIDES
- btn: `.btn-primary` ink fill + paper text; `.btn-secondary` hairline ink border on paper; `.btn-ghost` text only; `.btn-danger` distinct in both themes; signature hover `opacity: 0.8` over `var(--transition-fast)` (200ms, no loud brightness shifts); focus outline 2px, offset 3px; active `scale(0.97)`
- card: `.card` `--bg-secondary`, `1px solid var(--border-default)`, `--radius-lg`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md`; `:focus-within` border highlights in sage; `.card--skeleton` shimmer + `.empty-state` CSS patterns defined; `.pricing-card`
- other: Tailwind CSS (build/CDN) or custom CSS with `@layer`/`@apply` consistently (never mix) + BEM; FAQ via `<button>` + `role="region"` (`grid-template-rows: 0fr -> 1fr`, `expand_more` 180deg) or animated `<details>`/`<summary>`; no modal

## SECTIONS
- header: slim sticky bar on parchment, hairline bottom border; Cormorant Garamond wordmark; links (Features, How It Works, Testimonials, Pricing, FAQ) with `opacity: 0.8` hover; theme toggle; mobile `menu` button (`--z-dropdown`)
- hero: Cormorant Garamond `h1` `clamp(2.75rem, 6vw, 5rem)`, quiet subhead, `.btn-primary` + `.btn-ghost`; minimal CSS-only sage/blush/lemon tinted blocks behind/beside headline (contained, zero overflow)
- features: 3 `.card`s in flex row (column `< 640px`); each holds tinted panel rotating sage -> blush -> lemon with Material icon in ink, Cormorant title, copy
- how_it_works: 3 steps with oversized Cormorant numerals (`01`, `02`, `03`), title, short copy; flex row -> column; optional hairline CSS connector
- testimonials: 2-3 editorial pull quotes in large italic Cormorant Garamond; text-based CSS `::before` oversized quote mark in accent tint (not SVG); `--text-secondary` attributions; hairline separators
- pricing: 3 `.pricing-card` tiers; middle tier featured (sage hairline border, slight elevation, text label e.g. "Most loved" in both themes, `.btn-primary`); others `.btn-secondary`; large Cormorant prices; `check` icon lists
- faq: 4-6 authored questions separated by hairlines in CSS accordion
- cta: centered flex column on subtle blush-tinted paper panel; Cormorant headline, 1 supporting sentence, `.input-group` email capture (Loading -> Success + `aria-live`)
- footer: hairline top border; wordmark; secondary links (About, Journal, Privacy, Terms, Contact) in `--text-secondary` with signature hover; copyright; flex-wrap -> column

## DO / DONT
- do: enforce `align-items: center` default on flex containers (comment exceptions e.g. top-aligned card body text); pair ink-on-accent or use Pink/Lemon as borders/washes passing contrast; use `#fefefe` only if near-white is unavoidable
- dont: never use `#ffffff`; never place low-contrast text on Pink/Lemon fills; never use inline SVGs, local icons, or modals; never omit dark mode
