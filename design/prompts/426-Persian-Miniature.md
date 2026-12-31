# THEME: Persian Miniature
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 13th-17th century Persianate manuscript painting (Timurid/Safavid miniature, Shahnameh/Behzad court-scene aesthetics); dense intricate detail across flattened multi-perspective compositions; jewel-toned mineral pigments (lapis blue, vermillion, gold leaf); ornamental floral (islimi) borders framing every panel; fine precise linework; subtle shadow and blur effects; manuscript-night mood in dark mode.
- brand: Fictional, evocative, consistent English brand (e.g., digital art or storytelling platform); real thematic English copy throughout (no lorem ipsum).

## TOKENS
- light: `--color-bg: #f6ecd2`; `--color-surface: #fbf5e4`; `--color-surface-2: #ecdcb0`; `--color-text: #2a1a3d`; `--color-text-muted: #5c4a70`; `--color-primary: #1c398e` (lapis blue); `--color-accent: #a61b29` (vermillion); `--color-gold-leaf: #c9972c`; `--color-turquoise: #2f7d6b`. Map generic aliases (`--primary`, `--text-success`) onto `--color-*` rather than duplicating.
- dark: `@media (prefers-color-scheme: dark)` and `.dark` on `<html>`/`<body>`; `--color-bg: #1a1028`; `--color-surface: #241a38`; `--color-surface-2: #2f2247`; `--color-text: #f6ecd2`; `--color-text-muted: #c4b2d6`; `--color-primary: #4a6fd4` (lightened lapis for contrast); `--color-accent: #d44553`; `--color-gold-leaf: #d9ab3f`; `--color-turquoise: #4fa38d`. Pair light bg with dark text and vice versa; verify contrast in both modes.
- shape: `--radius-sm: 4px`; `--radius-md: 10px`; `--radius-lg: 20px`; `--radius-pill: 999px`; `--shadow-gilt-frame: 0 0 0 3px #c9972c, 0 4px 14px rgba(42,26,61,0.25)`; `--shadow-panel: 0 2px 10px rgba(42,26,61,0.18)`; `--space-1`..`--space-24`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; `--islimi-border: repeating-linear-gradient(90deg, #c9972c 0 3px, transparent 3px 14px)`; `--lapis-vermillion-wash: linear-gradient(135deg, rgba(28,57,142,0.08), rgba(166,27,41,0.08))`.
- motion: `--ease-standard: cubic-bezier(0.4, 0.0, 0.2, 1)`; `--transition-fast: .15s`; `--transition-normal: .25s`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` for `Cormorant Garamond` and `Scheherazade New`; `--font-sans: 'Cormorant Garamond', 'Scheherazade New', serif`; `--font-display: 'Scheherazade New', 'Cormorant Garamond', serif`.
- scale: `--text-xs` through `--text-5xl`.
- icons: Google Material Symbols only (sun/moon theme toggle, feature medallions, pricing checks, rotating FAQ chevron, valid/error input indicators, footer social links).

## COMPONENT OVERRIDES
- btn: BEM `.btn`, `.btn--primary`, `.btn--danger`; hover applies `--shadow-gilt-frame`; `:focus-visible` gold outline ring; `.btn--danger` uses vermillion `--color-accent` distinct in both modes; success/error states use `--color-turquoise` and `--color-accent`.
- card: `.card` uses `--color-surface`, islimi top rule via `::before`, `--shadow-panel`, `:focus-within` gold border highlight.
- other: Strict BEM across `.nav`, `.card`, `.input`, `.input-group`, `.badge`, `.btn`; `.badge` is turquoise pill (`--color-turquoise`, `--radius-pill`) with `--color-gold-leaf` border; `.input` focused uses `--shadow-gilt-frame` ring, valid uses turquoise border + check icon, invalid uses vermillion border + error icon/text.

## SECTIONS
- header: `.nav` flex row with gold bottom border plus `--islimi-border` `::after` rule; brand name, anchor links, Material Symbol sun/moon theme toggle, and `.btn--primary`.
- hero: Full-width panel framed by `--islimi-border` (CSS gradients/CSS-drawn motifs only); `--lapis-vermillion-wash` surface; subtle blurred-glow decorative layer behind `--font-display` headline; subcopy; primary + secondary CTA buttons; `.badge`.
- features: 3 `.card`s in responsive flex row; each card holds a Material Symbol inside a gold-framed medallion, title, and copy.
- how_it_works: 3 numbered steps with gold numeral medallions connected visually by an islimi dashed rule; vertical stack on mobile.
- testimonials: 3 quote `.card`s with attribution and `--color-turquoise` accents.
- pricing: 3 tier `.card`s; middle tier visually elevated (`--shadow-gilt-frame`, `"Most Illuminated"` `.badge`); tier name, price, feature list with Material Symbol check icons, `.btn` (downgrade/destructive actions use `.btn--danger`).
- faq: Native `<details>/<summary>` (or accessible accordion) styled with gold borders and a rotating Material Symbol chevron.
- cta: Full-width framed panel, `--font-display` headline, email `.input-group` (valid/invalid states), `.btn--primary` showing loading to success state on submit with `aria-live="polite"` feedback.
- footer: Secondary links in flex columns, brand mark, copyright, Material Symbol social icons.

## DO / DONT
- do: Use `--color-*` and BEM selectors consistently; Flexbox layouts defaulting to `align-items: center`; pair state colors with Material Symbols/text; use CSS gradients for ornamental borders and decorative motifs.
- dont: Use inline SVGs, local icon files, emoji as icons, raster images for hero/borders, lorem ipsum, mixed naming conventions, or duplicate generic token names (`--primary`, `--text-success`).
