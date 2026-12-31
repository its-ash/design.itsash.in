# THEME: Aaron Poe & Co (Minimalist Editorial)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Gallery-white editorial minimalism with ~80% whitespace, `100-120px` dividerless section gaps, tight negative tracking, floating top pill nav, hairline borders, and single Coral Rose `#ea587d` accent.
- brand: Fictional brand name, product, and meaningful English copy (no lorem-ipsum-only). Never use "Aaron Poe & Co", its logo, trademarks, or product names.

## TOKENS
- light: `--color-coral-rose: #ea587d` (active nav dot, headings, category labels, section border, recommended tier border; never button fill); `--color-pure-white: #fefefe` (canvas/cards; `#fefefe` instead of `#ffffff`); `--color-cloud: #f2f2f2` (pill nav bg, inset shadow divider); `--color-bone: #d9d8d4`; `--color-char: #282828` (body/nav/bio text); `--color-ink: #121212` (project tile title); `--color-black: #000000` (wordmark); `--color-fog: #b3b3b3`; `--color-mist: #cccccc` / `#e5e5e5` (card borders). Contrast pairing enforced.
- dark: `.dark` and `@media (prefers-color-scheme: dark)` invert canvas to `#121212` and text to `#fefefe`; coral accent remains `#ea587d`.
- shape: `--page-max-width: 720px` centered; `--spacing-gap: 16px`; `--section-gap: 120px` (`100-120px`, no visible dividers); `--card-padding: 24px`. Radii: `--radius-sm: 4px`, `--radius-md: 4px`, `--radius-lg: 24px` (pill nav). Flat: no drop shadows; `--shadow-subtle: rgb(242, 242, 242) 0px 0px 0px 1px inset`. `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`.
- motion: `--transition-fast: 150ms ease`; `--transition-normal: 250ms ease`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`.

## TYPOGRAPHY & ICONS
- fonts: Google Font `Geist` (weights 300, 400, 500; `--font-base` / `--font-display`, OpenType `"ss02", "lnum"`, fallback `Inter, Satoshi, General Sans, sans-serif`); `--font-body` system stack (`-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif`). Negative letter-spacing at all sizes.
- scale: micro `8px` (lh `1.00`, ls `-0.056em`); `--text-caption-sm: 10px` (lh `1.17`, ls `-0.037em`); `--text-body: 16px` (lh `1.38`, ls `-0.025em`); `--text-subheading: 18px` (lh `2.67` bio/subheading, ls `-0.011em`); `--text-heading: 30px` (lh `1.07`, ls `-0.033em` / `-0.99px` @24-30px).
- icons: Google Material Symbols/Icons for any icons (no raw inline SVGs or local files); wordmark has no icon.

## COMPONENT OVERRIDES
- btn: Ghost Button ("Start a Project"): text-only in pill nav, `12-14px` weight 400 `#282828`, no default fill/border; hover `#f2f2f2` bg or `1px solid #282828` border. Never `#ea587d` fill.
- card: Hairline Card (`#fefefe`, `1px solid #e5e5e5` or `#cccccc`, `4px` radius, `24px` pad, no drop shadow, optional `rgb(242,242,242) 0px 0px 0px 1px inset`). Project Tile (`4px` radius, `1px` border, `32-48px` pad, Geist 500 `16px` `#121212` title, Geist 400 `14px` `#282828` desc, `#ea587d` category label).
- other: Wordmark bold text-only `#000000`/`#282828` `18-20px` tight tracking flush-left. Bio Text Block centered `520-640px` max-w, Geist `16-18px` 400 `#282828`, lh `1.38-1.5` (or `2.67`), 2 paragraphs with 1 blank line, no decoration. Section Heading `#ea587d` Geist 300-500 `24-30px` (`-0.99px` ls, lh `1.07`), optional `1px solid #ea587d` border-bottom `24px` below. Inset Border Divider (`1px` inset `#f2f2f2`).

## SECTIONS
- header: Top-left wordmark with generous left margin; centered floating horizontal Pill Nav (`#f2f2f2` bg, `24px` radius, `8px` pad, `~40px` h, no shadow, 3 items `~16px` gap in Geist `12px` 400 `#282828` `-0.4px` ls, `8px 16px` item pad; active item prefixed with `6px` `#ea587d` dot `8px` left of text with `2px` gap, no bold/bg/underline shift) + Ghost Button.
- hero: Top-left wordmark, centered floating pill nav, centered Bio Text Block `~200px` from top, vast whitespace.
- features: 3 Hairline Cards in responsive flex row (stack mobile).
- how_it_works: 3 steps with numbered `#ea587d` labels and tight tracking.
- testimonials: Centered Geist quotes inside Hairline Card containers.
- pricing: 3 Hairline Card tiers, `#ea587d` accent border on recommended tier.
- faq: Semantic `<details>/<summary>` expandable items with hairline borders.
- cta: Centered `#ea587d` heading + Ghost Button.
- footer: Minimal secondary links + wordmark.

## DO / DONT
- do: Maintain ~80% whitespace and `100-120px` dividerless section gaps; negative letter-spacing at all sizes; Geist `"ss02", "lnum"`; `#ea587d` for active dot, headings, labels, borders. If modifying existing markup: no new DOM nodes/HTML tags, CSS classes only, ask user before adding JS.
- dont: No drop shadows on cards/buttons/nav; never use `#ea587d` as button fill; no positive letter-spacing; no new chromatic colors; no dark mode as default.
