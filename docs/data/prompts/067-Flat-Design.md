# THEME: Flat Design (2010s Modern)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2D minimalist 2010s flat design; bold solid colors, clean lines, simple geometric shapes, typography-focused, icon-forward, zero decorative clutter
- brand: invented SaaS product (e.g. team productivity, design, or budgeting); consistent real English marketing copy; no lorem ipsum

## TOKENS
- light: `--primary: #2471a3` (text/fills; `#3498db` large decorative shapes); `--secondary: #e67e22` (deep `#d35400`, highlights/featured tier/CTA band); `--accent-green: #27ae60` (deep `#1e8449`, success/pricing checks); `--accent-red: #e74c3c` (deep `#c0392b`, error/danger only); `--bg-primary: #ecf0f1` (never pure white); `--bg-secondary: #fefefe`; `--text-primary: #2c3e50`; `--text-secondary: #5d6d7e`; `--border-default: #bdc3c7`; plus `--text-success`, `--text-error`, `--border-error`, `--border-success`
- dark: `--bg-primary: #1e272e`; `--bg-secondary: #2a3a45`; `--text-primary: #f5f6fa`; `--text-secondary: #bdc3c7`; brightened accents: blue `#5dade2`, orange `#f39c12`, green `#2ecc71`, red `#ec7063`; bright accent fills pair with very dark text when contrast is higher; adjust lightness (never hue) for WCAG AA
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 4px` (4px hard cap); borders 1-2px solid strokes; `--shadow-sm: none`; `--shadow-md: none` (`box-shadow` forbidden everywhere); `--spacing-gap`; `--z-dropdown: 1000`, `--z-modal: 2000`, `--z-toast: 3000`
- motion: `--transition-fast: 150ms`; `--transition-normal: 200ms`; `--ease-standard: ease`; all transitions 150-200ms ease (nothing slower); hover via solid hue darkening (`--primary-hover` or `brightness(0.92)`) or opacity shift only

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Poppins` (weights 400, 600, 700, 800) bound to `--font-base`
- scale: weight 800 headlines, 600 subheads/labels, 400 body; uppercase eyebrow labels with letter-spacing above each section heading
- icons: Google Material Symbols only (raw inline SVGs and local icon files forbidden, overriding generic SVG specs); signature glyphs `dark_mode`, `light_mode`, `check`, `close`, chevron

## COMPONENT OVERRIDES
- btn: solid fills, `--radius-md` (4px), `--transition-fast` (150ms); `.btn-primary` (blue), `.btn-secondary` (orange), `.btn-outline` (2px solid accent border, transparent bg), `.btn-danger` (red); hover swaps to darker hue variant or `brightness(0.92)`; focus 3px solid outline + 2px offset (no glow); active `scale(0.97)`
- card: `--bg-secondary` surface, 2px solid `--border-default`, 4px radius, no shadow; interactive card hover shifts border-color to accent hue or bg tint (optional `translateY(-2px)`, no shadow); `:focus-within` 2px accent border
- other: modal uses solid reduced-opacity backdrop (no blur); FAQ uses 1-2px solid dividers and 200ms 180deg chevron rotation; toast uses solid background (no shadow); inputs use 2-3px solid `--primary` focus ring

## SECTIONS
- header: sticky `--bg-secondary` bar with 2px solid bottom border; bold text wordmark; anchor nav (Features, How It Works, Testimonials, Pricing, FAQ); `dark_mode`/`light_mode` toggle; compact `.btn-primary` CTA; mobile hamburger dropdown (`--z-dropdown`)
- hero: solid blue band (AA vs white text); pure CSS flat geometric shapes (solid circles, squares, rectangles, `clip-path` triangles) in orange/green/red (`aria-hidden="true"`) plus large Material Symbols (no raster images); uppercase eyebrow, `h1` (800), subheadline; primary CTA (orange fill, dark text, opens signup modal) + secondary CTA (2px white outline, transparent, anchors to How It Works)
- features: eyebrow + `h2` + one-line intro; 3 `.card`s in wrapping flex row (`flex: 1 1 280px`, column on mobile); Material Symbol inside solid accent tile (blue/orange/green; red reserved for errors) + `h3` + description; hover shifts tile or border color
- how_it_works: 3 steps in flex row (column on mobile); solid accent number badges (1, 2, 3 cycling blue/orange/green with white bold numerals) + `h3` + copy; 2px solid connector line between steps on desktop only
- testimonials: 3 quote cards; solid-color circle avatar with white initials (pure CSS, no images), quote, name, role; alternate accent colors across avatars and borders
- pricing: 3 tiers; middle tier featured with 2px `--secondary` border, solid orange "Most popular" chip, and solid accent header band (no scale or shadow); tier name, large bold price + billing note, feature list with green `check` and `close` Material Symbols; featured CTA `.btn-secondary`, others `.btn-outline`; all open signup modal
- faq: 5-6 realistic Q&As in max-width column using disclosure items with 1-2px solid dividers and 200ms rotating chevron
- cta: full-width solid orange band with dark text (AA verified, never white text); `h2` + supporting line + email `.input-group` + `.btn` submit (simulated `setTimeout` -> loading -> success + toast)
- footer: solid dark surface (AA legible in both themes); brand + tagline, 2-3 columns of links (Product, Company, Support), social Material Symbol links (`aria-label`), copyright line

## DO / DONT
- do: enforce 100% flat solid colors; adjust lightness (never hue) for AA contrast; pair dark-mode bright accents with dark text when contrast is higher; build visuals strictly from CSS shapes and Material Symbols; keep transitions 150-200ms ease
- dont: never use `box-shadow`, gradients, glows, blurs, or textures (including focus rings, overlays, toasts, cards); never exceed 4px border-radius; never use `#ffffff` for light bg or white text on the orange Final CTA band; never use inline SVGs, raster images, or red on non-error feature tiles
