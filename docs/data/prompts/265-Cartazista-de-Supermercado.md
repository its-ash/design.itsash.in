# THEME: Cartazista de Supermercado
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: retro-pop vernacular Brazilian retail poster art ("cartazista"); dense informative layouts, garrafais (oversized bottle-shaped) lettering, fluorescent inks, price ribbons, crepe-tape strips, atomic-marker strokes, paper-textured poster backgrounds
- brand: fictional hand-painted retail poster studio (e.g. "MEGASIGN CO."); English copy in loud retail-promotional voice (translate source terms: "OFERTA" -> "SALE", "PREÇO" -> "PRICE", "fitas crepon" -> "crepe tape", "letras garrafais" -> "garrafais lettering"); single decorative Portuguese word (e.g. "OFERTA!") permitted only as sticker/badge accent

## TOKENS
- light: `:root` paper palette: `--primary: #FF10F0` (neon pink); `--secondary: #0066CC` (dull blue); `--bg-primary: #FFF6E5` (cream poster paper, never `#ffffff`); `--bg-secondary: #FEFEFE`; `--text-primary: #000000`; `--text-secondary: #333333`; `--text-success: #007A00`; `--text-error: #B00000`; `--border-default: #000000`; `--border-error: #FF0000`; `--border-success: #008A00`; fluorescent accents: `--accent-yellow: #FFFF00`, `--accent-green: #00FF00`, `--accent-orange: #FF6600`, `--accent-red: #FF0000`, `--accent-purple: #FF00FF`, `--accent-pink: #FF10F0`
- dark: "Night Market" mode under `@media (prefers-color-scheme: dark)` and `.dark` (mandatory despite source light-only): `--bg-primary: #121212`; `--bg-secondary: #1E1E1E`; `--text-primary: #FEFEFE`; `--text-secondary: #C9C9C9`; `--border-default: #FEFEFE`; `--shadow-sm`/`--shadow-md` switch to `#FEFEFE` hard shadows; `--text-success: #5CFF5C`; `--text-error: #FF6B6B`; brightened success/error borders; fluorescents unchanged; contrast rule: `#000000` text on ALL fluorescent fills and cream/near-white surfaces; fluorescent text ONLY on black/near-black surfaces
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px`; `--shadow-sm: 3px 3px 0 #000`; `--shadow-md: 5px 5px 0 #000`; `--shadow-text: 2px 2px 0 rgba(0,0,0,0.2)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`, `--z-modal: 1050`, `--z-toast: 1100`; 4-5px solid `var(--border-default)` + asymmetric `border-radius` for wobbly hand-drawn frames
- motion: `--transition-fast: 120ms`; `--transition-normal: 250ms`; `--ease-standard: cubic-bezier(0.2, 0, 0.3, 1)`; `prefers-reduced-motion` disables shimmer, rotations, lifts, smooth scroll, long transitions

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Anton` (`--font-display`, substitutes forbidden system font 'Impact'), `Permanent Marker` (`--font-marker` handwritten annotations), `Archivo` 400/600/700 (`--font-base`)
- scale: display `text-transform: uppercase`, heavy weight, `letter-spacing: -0.5px`, `line-height: 0.95-1.1`, `--shadow-text`; hero `h1` `clamp(2.75rem, 8vw, 5.5rem)`
- icons: Google Material Symbols (Outlined), using `font-variation-settings` for filled variants (stars); `light_mode`/`dark_mode` toggle; rotating plus/minus FAQ icon

## COMPONENT OVERRIDES
- btn: `.btn` (`--radius-sm`, 3-4px black border, hard shadow, uppercase Anton); `--primary` fluorescent yellow + `#000` text; `--dark` `#000` + fluorescent yellow text; `--outline` transparent + black border (inverted in dark); `--danger` `--accent-red` + `#000` text + `#000` border; hover "poster lift" `translate(-2px, -2px)` + `7px 7px 0` shadow; focus 3px dashed outline offset 3px; active "stamp press" `translate(2px, 2px)` + collapsed shadow + `scale(0.97)`
- card: `.card` with `--bg-secondary` or fluorescent fill variants, 4px black border, hard shadow, `--radius-sm`; hover straightens rotation + `translateY(-2px)` + shadow grows; `focus-within` shifts/thickens border to `--primary`
- other: `.starburst` (`clip-path` polygon, rotated -6deg to 6deg, fluorescent fill + `#000` Anton text); `.ribbon` (price tag with punched-hole `radial-gradient` or ribbon-tail `clip-path`, rotated ~-2deg, Anton numerals); crepe tape pseudo-elements; marker highlight (`linear-gradient` swipe behind one headline word) + wavy/dashed dividers; `.input-group` thick marker focus ring (`--secondary` or dashed outline)

## SECTIONS
- header: sticky cream paper, 4px black bottom border; Anton uppercase wordmark ("MEGASIGN CO."), nav links with marker focus states, theme toggle, "GET A QUOTE" CTA
- hero: paper grain (`repeating-linear-gradient`), fluorescent yellow top strip + eyebrow + rotated "SALE!" starburst; Anton `h1` with marker-highlight swipe on one word; Archivo subcopy (48h turnaround); `.btn--primary` + `.btn--outline`; rotated "FROM $49" price-tag ribbon with punched hole; Permanent Marker annotation with underline; layered CSS fluorescent circles/strips/tape
- features: 3 mini-cartaz `.card`s in distinct fluorescent fills (yellow, pink, green) + `#000` text, Material Symbol in black circle chip, Anton title, corner ribbons ("HOT!", "NEW!", "TOP!"), alternating rotations (-1deg / 0 / 1deg)
- how_it_works: 3 steps with starburst/price-tag number chips (1, 2, 3 in Anton), Anton title, dashed marker connecting line (hidden on mobile)
- testimonials: 3 taped paper-note cards (`--bg-secondary`, top crepe-tape strip, alternating rotations), 5 filled Material Symbol stars + `"5/5"` text, quote in Permanent Marker or Archivo italic, small Anton caps attribution
- pricing: 3 supermarket price-cartaz `.plan` cards with fluorescent header bands (yellow/pink/green), Anton price, check list, CTA; middle `.plan--featured` (`WINDOW MEGA: $99`) uses black bg + fluorescent text, larger scale, elevated shadow, "BEST SELLER" starburst badge
- faq: 5-6 Q&As with marker borders and rotating Material Symbol plus/minus icon
- cta: full-width fluorescent yellow banner with paper texture, `#000` text, giant Anton headline, rotated "ORDER TODAY!" starburst, email `.input-group` + `.btn--dark` submit + toast
- footer: `#000` background in BOTH modes (adjust dark-mode borders so footer stays distinct from `--bg-primary`), 3 link columns (Product, Company, Support), Material Symbol social row, copyright

## DO / DONT
- do: compose every graphic via CSS only (no photos/images); rotate only decorative elements (-2deg to 2deg, straightening on hover); enforce Night Market dark mode with `#FEFEFE` hard shadows
- dont: use system font 'Impact', diffuse shadows, fluorescent text on cream/white, white text on orange/yellow/green, neon green body text on light bg, rotated body copy/inputs, `#ffffff`, or photos
