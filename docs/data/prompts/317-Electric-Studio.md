# THEME: Electric Studio
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Bold, clean, high-contrast Corporate & SaaS; 2024-2026 Studio Clean; vertical two-panel split (near-white top, electric blue bottom), 4px accent bars, oversized quote typography, minimal confident spacing
- brand: Coherent fictional SaaS/design studio named "Electric Studio"; realistic professional English copy; no lorem ipsum

## TOKENS
- light: `--primary: #4361ee` (accent blue); `--secondary: #2d3abe` (dark blue); `--bg-primary: #fefefe` (exception: replaces `#ffffff` top panel with `#fefefe`, never pure white); `--bg-secondary: #f5f5f5`; `--bg-footer: #0a0a0a`; `--text-primary: #0a0a0a`; `--text-secondary: #888888` (large >=24px/19px bold text & decorative meta only); `--text-secondary-strong: #6b6b6b` (AA small body copy); `--text-on-primary: #fefefe` (text on blue panels & primary buttons); `--text-success: #15803d`; `--text-error: #dc2626`; `--border-default: #e5e5e5`; `--border-success: #16a34a`; `--border-error: #dc2626`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` class (class wins), `color-scheme: light`/`dark`, `localStorage` key `theme` (`light`/`dark`); `--bg-primary: #0a0a0a`; `--bg-secondary: #161616`; `--bg-footer: #111111` (+ `--border-default` top border); `--text-primary: #f5f5f5`; `--text-secondary: #a0a0a0`; `--text-secondary-strong: #b8b8b8`; `--border-default: #262626`; `--text-success: #4ade80`; `--text-error: #f87171`; `--border-success: #4ade80`; `--border-error: #f87171`; keep `--primary: #4361ee` for large accents, add `--primary-bright: #6c84f4` for AA small blue text/links; `.split-top` uses `#0a0a0a` + light text, `.split-bottom` switches to `--secondary` (`#2d3abe`) + `#fefefe` text, accent bars on blue panels use `--text-on-primary`
- shape: `--radius-sm: 4px`; `--radius-md: 8px`; `--radius-lg: 16px`; `--shadow-sm: 0 1px 2px rgba(10, 10, 10, 0.08)`; `--shadow-md: 0 12px 32px rgba(10, 10, 10, 0.14)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`; verbatim signature blocks: `.split-top`, `.split-bottom`, `.accent-bar { width: 4px; background: var(--primary); }`, `.quote-hero { font-size: clamp(2rem, 5vw, 4rem); font-weight: 800; line-height: 1.1; }`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; optional IntersectionObserver reveal (fade-up: opacity + 12px translate, disabled under `prefers-reduced-motion`)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Manrope` (weights 400, 500, 600, 700, 800) bound to `--font-base: 'Manrope', sans-serif`
- scale: Display/H1 `.quote-hero` 800 `clamp(2rem, 5vw, 4rem)` leading 1.1, tracking `-0.02em` to `-0.03em`, line length ~16-20ch; section H2 800 `clamp(1.75rem, 4vw, 2.5rem)`; subheads/buttons 600-700; body 400/500
- icons: Google Material Symbols (Rounded); required: `bolt` (brand mark), `format_quote` (hero/testimonials), `arrow_forward` (CTAs), `check` (pricing/valid), `expand_more` (FAQ), `dark_mode`/`light_mode` (theme toggle, `aria-label` "Switch to dark mode"/"Switch to light mode"), `progress_activity` (loading spinner)

## COMPONENT OVERRIDES
- btn: `.btn` Manrope 600, `--radius-md`; `.btn--primary` (`--primary` bg, `--text-on-primary` text); `.btn--secondary` (transparent, 1.5px `currentColor` border); inside blue panels `.btn--primary` inverts via `.btn--inverse` or parent selector to `#fefefe` bg / `--primary` text; focus ring `--primary`
- card: `.card` `--bg-primary` (or `--bg-secondary` on tinted sections), 1px `--border-default`, `--radius-lg`, `--shadow-sm`; `.skeleton` shimmer CSS defined (static page renders zero CLS)
- other: `.faq-item` single-open accordion (`<h3><button class="faq-item__trigger">`, `grid-template-rows: 0fr -> 1fr` at 300ms, `expand_more` rotates 180deg); `.input-group` + `.input-group__feedback`; Tailwind CSS (Play CDN or `@layer`/`@apply`) or custom CSS mapped to tokens + BEM

## SECTIONS
- header: Embedded in hero `.split-top` corners: top-left wordmark (`bolt` + "Electric Studio" Manrope 800, tight tracking); top-right theme toggle; subtle decorative `.accent-bar` corner crop-marks in remaining corners
- hero: `min-height: 100svh` vertical split (unchanged stack on mobile): `.split-top` (~60%, `--bg-primary`) over `.split-bottom` (~40%, `--primary` light / `--secondary` dark); 4px `.accent-bar` junction seam + left-edge content bars (`--text-on-primary` on blue panels); `.quote-hero` H1 with oversized `format_quote` or CSS `::before` quotation marks; `.split-bottom` holds one-line Manrope 500 value prop + wrapping CTA row (inverted primary + white-outlined secondary scrolling to Pricing / How It Works)
- features: Section heading + one-line intro; 3 `.card`s in flex row (stack <768px); Material Symbol in small accent-tinted centered container, title (700), copy (`--text-secondary-strong`)
- how_it_works: 3 steps in flex row -> col; oversized numerals (`01` / `02` / `03`, Manrope 800, `--primary`), optional `.accent-bar` horizontal connector rules, title (700), short description
- testimonials: 2-3 pull-quotes in flex row -> col echoing `.quote-hero` (Manrope 700 clamp + `format_quote`) + attribution (name + role/company in `--text-secondary`)
- pricing: 3 static tiers in flex row -> col (no billing toggle); middle tier featured (`--primary` border or full blue-panel treatment, "Most popular" badge, slight elevation/scale); Manrope 800 price, billing note, `check` feature list, `.btn--primary` on featured / `.btn--secondary` on others
- faq: 5-6 Q&As, single-open accordion, centered `max-width: 800px`
- cta: Full-width blue panel (`--primary` light / `--secondary` dark) echoing `.split-bottom` + 4px `.accent-bar` edge detail; Manrope 800 headline, subcopy, `.input-group` email form + inverted `.btn--primary`, privacy microcopy; inline loading -> `check` success or `--text-error`
- footer: `--bg-footer` (`#0a0a0a` light / `#111111` + `--border-default` top border dark), light text; brand wordmark + tagline, 2-3 link columns (Product, Company, Legal -> section anchors), social row with Material Symbols or text labels (no brand-logo SVGs), copyright, optional repeated theme toggle

## DO / DONT
- do: Preserve `.split-top`, `.split-bottom`, `.accent-bar`, `.quote-hero` verbatim as top-level blocks; restrict `#888888` to large/meta text and use `--text-secondary-strong` (`#6b6b6b`) for small body copy
- dont: Add modals/popups, empty states, pricing billing toggles, pure `#ffffff`, inline SVGs, or brand-logo SVGs
