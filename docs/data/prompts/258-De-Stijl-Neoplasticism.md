# THEME: De Stijl / Neoplasticism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Art & Illustration; De Stijl / Neoplasticism (1917-1931); Mondrian *Composition* & Rietveld Schroder House; strictly horizontal/vertical lines, thick black rules, solid primary color planes + white/gray/black, asymmetric off-balance compositions, pure abstraction, universal harmony
- brand: single coherent geometric art studio / print shop (e.g. "COMPOSITION" or "NEOPLASTIC STUDIO"); English copy on geometric prints, commissions, workshops; logo mark = 3 small primary-color squares + display wordmark

## TOKENS
- light: `--primary: #d40000` (neoplastic red); `--secondary: #0000c8` (neoplastic blue); `--yellow: #ffd500`; `--black: #0d0d0d`; `--bg-primary: #f7f7f2` (off-white ground); `--bg-secondary: #ffffff` (explicit palette exception for surface planes; use `#fefefe` for any other near-white); `--text-primary: #0d0d0d`; `--text-secondary: #333333`; `--text-success: #0000c8`; `--text-error: #d40000`; `--border-default: #0d0d0d`; `--border-error: #d40000`; `--border-success: #0000c8`; `--rule: 6px solid #0d0d0d`; `--rule-thin: 2px solid #0d0d0d`; yellow plane pairs with `--black` text, red/blue planes pair with white/near-white text
- dark: `@media (prefers-color-scheme: dark)` & `.dark`; `--bg-primary: #111111`; `--bg-secondary: #1c1c1c`; `--text-primary: #f7f7f2`; `--text-secondary: #b5b5ad`; `--primary: #ff2a2a`; `--secondary: #6666ff`; `--yellow: #ffd500`; invert rules, borders, and `--shadow-md` offset to `#f7f7f2`; validate WCAG AA on red/blue/yellow planes
- shape: `--radius-sm: 0px`; `--radius-md: 0px`; `--radius-lg: 0px`; `--radius-pill: 0`; `--shadow-sm: none`; `--shadow-md: 8px 8px 0 0 #0d0d0d` (zero-blur offset for overlays/toasts only); `--spacing-gap: 16px`; `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`; breakpoints ~640/768/1024px
- motion: `--transition-fast: 120ms`; `--transition-normal: 240ms`; `--ease-standard: linear`

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Archivo Black', 'Poppins', sans-serif`; `--font-base: 'Poppins', sans-serif`; Google Fonts `<link>`; Futura/Century Gothic allowed only as local fallbacks after Google Fonts
- scale: Archivo Black uppercase, tight leading, `--text-4xl`/`--text-5xl` desktop scaling fluidly; Poppins body
- icons: Google Material Symbols; axis-aligned geometric glyphs preferred (`menu`, `add`, `remove`, `east`, `west`, `horizontal_rule`, `maximize`); functional exception for `close`, `check`, `dark_mode`/`light_mode`

## COMPONENT OVERRIDES
- btn: BEM (`.btn`, `.btn--primary` red, `.btn--secondary` blue, `.btn--yellow` yellow, `.btn--outline` surface, `.btn--danger` red); `border: var(--rule-thin)`, flat fill, `--font-display` uppercase; hover `filter: brightness(0.96)` + `translateY(-1px)`; focus `outline: 2px solid var(--secondary); outline-offset: 2px`; loading (`aria-busy="true"`) renders rectangular block-blink loader (alternating primary square), NO circular spinner
- card: `.card`, `.card--featured`; flex col, `--bg-secondary`, `--rule-thin`, `padding >= var(--spacing-gap)`, solid primary-color top or side band (red/blue/yellow asymmetrically sized); hover `translateY(-2px)` + plane-color shift or border thickening; `:focus-within` border `var(--secondary)`; skeleton uses flat opacity-pulse rectangular blocks (NO gradient shimmer)
- other: custom CSS + strict BEM (`.nav`, `.input`, `.badge`, `.accordion`, `.accordion__item`, `.footer__links`); CSS Grid allowed ONLY for Mondrian gap-as-rule compositions (container bg = rule color, `gap` = rule thickness, children = flat planes); overlays use solid black reduced-opacity backdrop (NO blur); JS limited to theme toggle (`localStorage` key `"theme"`), mobile nav toggle, FAQ accordion, newsletter form validation/states

## SECTIONS
- header: flex row, thick bottom rule (`--rule`); 3-square logo + display wordmark; nav links, rectangular theme toggle, compact CTA; mobile `menu` toggle -> full-width rectangular panel (`--z-dropdown`, `aria-expanded`)
- hero: asymmetric Mondrian CSS Grid (gap-as-rule); large white plane with uppercase Archivo Black H1 (`--text-5xl`), subcopy, `.btn--primary` "Explore the Collection" (`east` icon) + `.btn--outline` "Commission a Piece"; unequal decorative planes (`aria-hidden="true"`): red, blue, yellow, gray
- features: display title above 3 `.card`s stretching to equal height, each with distinct primary plane (original compositions, archival prints, custom commissions)
- how_it_works: 3 steps with oversized display numerals `01 / 02 / 03` on distinct primary planes; horizontal black rule connector on desktop, vertical rules on mobile
- testimonials: 2-3 quotes in asymmetric flex layout; thick left vertical rule, larger body text, attribution, at least one yellow plane with black text; rectangular `.badge` (`--radius-pill: 0`)
- pricing: 3 tiers in flex row; middle featured tier has `--rule` border, yellow header plane + black text, rectangular "MOST POPULAR" badge, Archivo Black prices, `list-style: square` features, `.btn--primary`; others `.btn--outline`
- faq: 5-6 items (prints, shipping, commissions, licensing, workshops); button + `role="region"` accordion swapping `add`/`remove` icons; `grid-template-rows: 0fr -> 1fr` with `var(--transition-normal) var(--ease-standard)`
- cta: blue plane with white text, uppercase display headline, newsletter `.input` + `.btn--yellow` "Subscribe" (black text), validation + loading + `aria-live="polite"`
- footer: light mode black plane with off-white text (inverted in dark mode); 3-square brand mark, 2-3 secondary link columns (Shop, Studio, Support, Legal), copyright

## DO / DONT
- do: keep flat design ("Shadow, Blur" resolved as zero-blur `--shadow-md` on overlays/toasts only); always pair blue success / red error with icon + text
- dont: use any `border-radius > 0`, circles, pills, rotated/skewed elements, diagonal lines/chevrons/gradients, soft shadows, `blur()`, `backdrop-filter`, color gradients/washes, curved SVGs, or circular spinners
