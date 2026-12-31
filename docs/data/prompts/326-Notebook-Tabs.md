# THEME: Notebook Tabs
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 Editorial Tactile era, Luxury & Editorial; physical premium notebook: cream paper `.page` (`#f8f6f1`) on dark outer backdrop (`#2d2d2d`), colorful pastel vertical section tabs on right edge, binder holes on left edge, smooth 300ms page-turn transitions
- brand: 1 coherent fictional premium journaling/note-organization product (e.g., "Quire"); luxury editorial English copy; zero lorem ipsum

## TOKENS
- light: `--primary: #2d2d2d` (Outer Dark, CTA fill on paper with `#f8f6f1` text); `--secondary: #c7b8ea`; `--bg-primary: #2d2d2d` (outer dark); `--bg-secondary: #f8f6f1` (Page Cream paper); `--text-primary: #1a1a1a`; `--text-secondary: #5c574e` (`>= 4.5:1` on cream); `--text-on-dark: #f8f6f1`; `--text-success: #1f7a4d`; `--text-error: #b3261e`; `--border-default: #e4ddcd`; `--border-success: #1f7a4d`; `--border-error: #b3261e`; tab pastels: `--tab-mint: #98d4bb`, `--tab-lavender: #c7b8ea`, `--tab-pink: #f4b8c5`, `--tab-sky: #a8d8ea`, `--tab-cream: #ffe6a7` (tab text always `#1a1a1a`); `#fefefe` max if near-white needed (never `#ffffff`)
- dark: explicit override of source ("No dark mode"): subdued nocturnal variant via `.dark` class + `@media (prefers-color-scheme: dark)` + `localStorage` + header toggle; deepen `--bg-primary` to `#1a1a1a`; dim `--bg-secondary` to muted warm cream (e.g., `#eae3d4`); desaturate tab tokens ~10-15%; adjust `--text-secondary`, borders, shadows (`>= 4.5:1`); tab text stays `#1a1a1a`; CTA on dark surfaces uses cream fill with dark text
- shape: `--radius-sm: 4px`, `--radius-md: 8px`, `--radius-lg: 16px`; `--shadow-sm: 0 2px 8px rgba(0,0,0,0.08)`, `--shadow-md: 0 4px 20px rgba(0,0,0,0.15)`, `--shadow-lg: 0 12px 32px rgba(0,0,0,0.22)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 10`, `--z-modal: 100`, `--z-toast: 200` (header and tabs stack below modal and toast)
- motion: `--transition-fast: 150ms`, `--transition-normal: 300ms`, `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; 300ms page-turn section reveal (`opacity: 0` + slight `rotateY`/`translate` with `transform-origin: left center` -> `.is-visible` via IntersectionObserver); `prefers-reduced-motion: reduce` collapses to fade/none + `scroll-behavior: auto`

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Bodoni Moda', Georgia, serif` (400/700, italic 400 for quotes); `--font-base: 'DM Sans', sans-serif` (400/500); Google Fonts `<link>` + `preconnect`
- scale: fluid `clamp()` display sizes (e.g., hero `clamp(2.5rem, 6vw, 4.5rem)`); `scroll-margin-top` on anchored sections
- icons: Google Material Symbols (Rounded), ligature-based (`edit_note`, `dark_mode`, `light_mode`, `format_quote`, `check`, `close`, etc.); binder holes are CSS-drawn decorative elements (`aria-hidden="true"`), not icons; zero inline SVGs/images/emojis

## COMPONENT OVERRIDES
- css_arch: Tailwind Play CDN permitted for structural utilities only (flex, gaps, padding, breakpoints) mapped back to `style.css` tokens/classes; flat hyphenated semantic naming ONLY (`.page`, `.tab`, `.binder-hole`, `.btn`, `.card`, `.input-group`, `.modal`, `.toast`, `.faq-item`) with `--` modifiers (`.tab--mint`, `.btn--primary`, `.btn--danger`, `.card--featured`, `.is-loading`, `.is-visible`) - NEVER mix BEM `__` or camelCase
- btn: DM Sans 500; on paper `--primary` + cream text, on dark cream + dark text; `.btn--danger` defined & distinct in both themes
- card: `--bg-secondary`, `--border-default`, `--radius-md`, `--shadow-sm`; feature and pricing cards carry tab-color accents (top rule or icon chip)
- other: `.page` (`background: var(--bg-secondary)`, `box-shadow: var(--shadow-md)`, `border-radius: var(--radius-md)`, `max-width` ~1200px centered on `--bg-primary`, optional faint ruled-line `repeating-linear-gradient` of `--border-default` at low alpha); `.tab` (`writing-mode: vertical-rl; font-size: clamp(0.5rem, 1vh, 0.7rem); padding: 12px 6px; border-radius: 0 8px 8px 0;`, protruding from right edge of `.page`, stacked with `--spacing-gap`, pastel map Features=mint, How It Works=lavender, Testimonials=pink, Pricing=sky, FAQ=cream, hover `translateX` + shadow, active `aria-current="true"` + extended position + bolder weight, transparent pseudo-element for `>= 44px` hit target, reserve right margin, `< 880px` restyles as wrapped horizontal chip row `writing-mode: horizontal-tb`); `.binder-hole` (`width: 12px; height: 12px; border-radius: 50%; border: 2px solid #ccc; background: var(--bg-primary)`, tokenizable ring, left-edge column, `aria-hidden="true"`); `.faq-item` (`<button>` + region, `aria-expanded`/`aria-controls`, plus/close Material Symbol rotating 90deg, 300ms animation); `.modal` ("Start your notebook" form, deterministic `@example.com` server error, `>= 1s` loading); `.toast` fixed at `--z-toast` (`aria-live="polite"`)

## SECTIONS
- header: sticky on `--bg-primary`, cream text (`--text-on-dark`), Bodoni wordmark, `dark_mode`/`light_mode` toggle, compact "Get started" button (opens modal)
- hero: inside `.page`; eyebrow label, Bodoni 700 headline, DM Sans subcopy, primary CTA ("Start your notebook" -> modal) + ghost link to `#features`; optional CSS-only stacked-paper or ruled-line motif
- features: 3 cards; Material Symbol in tab-colored chip (mint, lavender, pink), Bodoni title, DM Sans copy
- how_it_works: 3 steps; oversized Bodoni numerals `01/02/03`, CSS dotted connector rule, icon + copy; row->col
- testimonials: 3 quote cards; italic Bodoni quote, `format_quote` Material Symbol, name + role, optional star rating (`aria-label`)
- pricing: 3 tiers (e.g., Pocket free / Signature featured with lavender "Most popular" ribbon & elevated shadow/border / Atelier premium); Bodoni prices, check-icon lists, CTA opens modal
- faq: 5-6 items (`<button>` + region accordion, 300ms)
- cta: centered Bodoni headline, subcopy, inline email `.input-group` + submit (loading -> check/toast or invalid/error)
- footer: on `--bg-primary` outside `.page`; cream text, wordmark + tagline, secondary link columns (Product, Company, Legal: About, Journal, Careers, Contact, Privacy, Terms), Material Symbol social icons, copyright
- extra: `.tab` right-edge navigation rail + `.binder-hole` left-edge column + `.modal` ("Start your notebook") + `.toast` notification region

## DO / DONT
- do: preserve exact `.tab` vertical CSS metrics (`writing-mode: vertical-rl`, `clamp(0.5rem, 1vh, 0.7rem)`, `12px 6px`, `0 8px 8px 0`) and `.binder-hole` (`12px`, `#ccc` ring, `--bg-primary` fill); convert tabs to horizontal chips `< 880px`; treat `@example.com` as deterministic modal submit error
- dont: use BEM `__` or camelCase class names (flat hyphenated + `--` modifiers only); stack header or tabs above `--z-modal`/`--z-toast`; use `#ffffff`
