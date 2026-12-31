# THEME: Aspelin Reitan
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Warm-neutral architectural gallery-walk; flat, outlined, full-bleed photography, spacious 100px vertical rhythm
- brand: Fictional brand, product, and English copy; never use "Aspelin Reitan", its logo, trademarks, or product names; no lorem-ipsum-only copy

## TOKENS
- light: `--color-warm-parchment: #ffebd0` (`--primary`, `--bg-primary`; primary canvas, never `#ffffff`); `--color-candlelight: #fff8e9` (`--bg-secondary`; near-white/elevated surfaces); `--color-obsidian: #000000` (`--text-primary`, `--border-default`); `--color-walnut-shell: #2f2116` (`--secondary`, `--text-secondary`; dark sections, footer); `--color-aged-bronze: #4f3622` (secondary dark surface); `--color-amber-glow: #fee197` (active accents, nav active state, middle pricing border); `--color-muted-gold: #987f61` (dark-section link borders); `--text-success: #2d6a4f` (`--border-success`); `--text-error: #9b2226` (`--border-error`); pair light bg with Obsidian text and Walnut Shell bg with Warm Parchment text
- dark: `@media (prefers-color-scheme: dark)` & `.dark`: swap `--bg-primary` to `--color-walnut-shell`, `--text-primary` to `--color-warm-parchment`, borders to `--color-warm-parchment`; keep `--color-amber-glow` accent
- shape: `--radius-sm: 8px; --radius-md: 8px; --radius-lg: 8px` (buttons/links only; images/cards `0px`); `--shadow-sm: none; --shadow-md: none`; `--spacing-gap: 12px`, `--spacing-8` to `--spacing-120` (`8, 12, 16, 20, 24, 36, 40, 60, 64, 100, 120px`); `max-width: 1200px`; section gap `100px`; card padding `40px`; element gap `12-20px`; `--z-dropdown: 100; --z-modal: 200; --z-toast: 300`
- motion: `--transition-fast: 150ms ease; --transition-normal: 250ms ease; --ease-standard: ease`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Inter', sans-serif` (ModernEra substitute), Google Fonts weights `400, 500` only; single typeface (no serifs, display, or mono)
- scale: `--text-caption: 16px; --text-body: 18px; --text-subheading: 20px; --text-heading-sm: 24px; --text-heading: 28px; --text-display: 40px`; body `18px / 1.25` Inter 400 (never `<16px`); max `40px`, max weight `500`
- icons: Google Material Symbols/Icons only; no inline SVGs or local files; no icons, illustrations, or decorative graphics over photos

## COMPONENT OVERRIDES
- btn: flat and outlined only (no filled CTAs); dark-section nav btn: transparent bg, `1px` Warm Parchment border, `8px` radius, `16px 8px` pad, `16px` weight 400 Warm Parchment; cream-section action btn: transparent bg, `1px` Obsidian border, `8px` radius, `18px 16px` pad, `16px` weight 500 Obsidian (hover fills Obsidian with Warm Parchment text)
- card: `0px` radius, no shadows; feature cards have no container chrome or border; `40px` padding where applicable
- other: every link pairs with a visible border/bottom-line (`#987f61` Muted Gold on dark); newsletter input in footer; FAQ uses accordion (modal rules apply only if popup used)

## SECTIONS
- header: transparent bar (no bg fill); wordmark top-left (`16-18px` Inter 500, letter-spaced); outlined portfolio button and menu text label top-right (English copy; source ref "Portefølje"/"Meny")
- hero: `100vh` full-bleed photo bg, no tint overlay; headline bottom-left (`40px` Inter 400 Warm Parchment, `40px` inset from left/bottom)
- features: 3 cards on Warm Parchment (3-col grid, stack mobile); sharp `0px` borderless photo, `40px` gap below, left-aligned name (`16px` Inter 400 Obsidian); no card box
- how_it_works: 3 steps in a row on cream (stack mobile); number label, heading (`24px` Inter 500), description (`18px`); outlined connectors or flex row
- testimonials: dark editorial section (Walnut Shell `#2f2116` or full-bleed photo); Warm Parchment quote (`20-24px`), author (`16px`), Muted Gold bottom border on quote
- pricing: 3 tiers side-by-side on cream (stack mobile); Obsidian outlined borders, tier name, price (`28-40px`), feature list, outlined CTA; middle tier may use Amber Glow (`#fee197`) accent border
- faq: cream canvas accordion; question (`18-20px` Inter 500 Obsidian), answer (`18px`), Obsidian bottom borders, CSS-transition expand/collapse
- cta: dark editorial section (Walnut Shell or full-bleed photo); Warm Parchment headline (`28-40px`), Warm Parchment outlined action button
- footer: Walnut Shell `#2f2116` bg, `40px` padding, Warm Parchment `16px` Inter 400 text; 1- or 2-col layout; outlined CTAs; newsletter input; secondary links with Muted Gold bottom borders

## DO / DONT
- do: use `#ffebd0` primary canvas and `#fff8e9` near-white; keep `100px` section gaps; pair every link with a bottom border; anchor sections with full-bleed photography
- dont: use filled CTAs, shadows, gradients, `#ffffff` canvas, white text on Warm Parchment, weights `>500`, type `>40px` or `<16px`, serifs/display/mono fonts, rounded cards/images, or graphics over photos
