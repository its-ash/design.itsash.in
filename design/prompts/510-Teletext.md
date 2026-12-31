# THEME: Teletext
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1970s-90s broadcast teletext/videotex (BBC Ceefax, ITV Oracle, French Minitel, teletext subtitle overlays); black broadcast screen, crisp un-anti-aliased edges, blocky Unicode mosaic graphics, section page numbers
- brand: Invent one coherent fictional retro service (e.g., `VIEWDATA` team-broadcast/status service) with real English copy; zero lorem ipsum

## TOKENS
- light: `.theme-light` ("paper teletext"); `--bg-primary: #fefefe` (never `#ffffff` as bg); `--bg-secondary: #eeeeee`; `--text-primary: #000000`; `--text-secondary: #0000ff`; 7 palette accents unchanged; yellow/green/cyan must never be running text on `#fefefe` (render as colored chips/borders carrying black text); light input = `#000000` bg + `#00ff00` text
- dark: `:root` / `.theme-dark` (default); `--bg-primary: #000000`; `--bg-secondary: #1a1a1a`; `--text-primary: #ffffff`; `--text-secondary: #00ff00`; `--primary: #00ff00`; `--secondary: #0000ff`; `--tt-red: #ff0000`; `--tt-yellow: #ffff00`; `--tt-blue: #0000ff`; `--tt-magenta: #ff00ff`; `--tt-cyan: #00ffff`; `--tt-white: #ffffff`; `--tt-black: #000000`; `--text-success: #00ff00`; `--text-error: #ff0000`; `--border-default: #00ffff`; `--border-error: #ff0000`; `--border-success: #00ff00`; dark input = `#ffffff` bg + `#000000` text + `#555555` placeholder; contrast pairs: yellow/green/cyan/magenta/white bg -> black text, black bg -> white/bright palette text, red/blue bg -> white text; neutral grays allowed only for disabled/placeholder
- shape: `--radius-sm: 0px`; `--radius-md: 0px`; `--radius-lg: 0px`; `--shadow-sm: 4px 4px 0 var(--tt-cyan)`; `--shadow-md: 8px 8px 0 var(--tt-blue)` (hard-edged offset block shadows only); optional `--glow: 0 0 10px rgba(0,255,0,0.35)` (hero headline max); `--mosaic-block: repeating-linear-gradient(0deg, currentColor 0 2px, transparent 2px 4px)` (only permitted gradient); `--spacing-gap: 24px`; `--z-dropdown: 10`; `--z-modal: 100`; `--z-toast: 1000`
- motion: `--transition-fast: 0s steps(1, end)`; `--transition-normal: 0s steps(1, end)`; `--ease-standard: steps(1, end)` (instant hardware snap); only animation = blinking block cursor & flashing text, gated behind `prefers-reduced-motion` and never on essential content

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `VT323` bound to `--font-base`, `--font-display`, `--font-mono` with `'Courier New', monospace` fallback (sanctioned substitute for Bedstead)
- scale: `--text-xs` through `--text-5xl` rem scale
- icons: Google Material Symbols for functional UI icons; Unicode block/mosaic characters (`█ ▓ ▒ ░ ▄ ▀ ■`) exclusively for decorative graphics (never raster images or SVGs)

## COMPONENT OVERRIDES
- btn: `.btn` (`#ffff00` bg, `#000000` text, hover -> `#ffffff`), `.btn--primary` (`#ff0000` bg, `#ffffff` text, hover -> `#ff00ff` in-palette snap replacing `#ff4444`), `.btn--danger` (`#ff00ff` bg, `#000000` text, 4px `#ff0000` border); `:focus-visible` 4px `#ff00ff` outline + 2px offset; loading swaps label for blinking `█` block spinner; success snaps to `#00ff00` bg + black text + check symbol, error snaps to `#ff0000` bg + white text + error symbol
- card: `--bg-primary`, 4px solid `#00ffff` border, 0 radius, `--space-4` padding; hover snaps `--shadow-sm` / `translateY(-2px)`; `:focus-within` border snaps to `#ffff00`; skeleton = CSS blinking `▓▒░` mosaic blocks; empty state = block char glyph + guidance
- other: Tailwind via `@layer`/`@apply` mapped to canonical tokens (never parallel `--color-*` tokens); `.input-group` focus 4px `#ffff00` outline; FAQ uses native `<details>`/`<summary>` with page number (`P601`...) + `▶` snapping to `▼` + yellow on open; top-right fixed `aria-live="polite"` toast (`--z-toast`, `#000000` bg, 4px `#00ffff` border, symbol + text); no unrequested modals, carousels, or chat widgets

## SECTIONS
- header: `#0000ff` bar, `#ffffff` text, 4px `#00ffff` bottom border, sticky (`--z-dropdown`), mosaic logo (`█▓▒`) + name, page-number links (`P200<`...), `dark_mode`/`light_mode` toggle ("Switch to light teletext mode" / "Switch to dark teletext mode")
- hero: P100 header bar; `--bg-primary`; oversized VT323 H1 (white, 1 word yellow) + blinking `█` cursor + optional `--glow`; green `--text-secondary` subhead; `.btn--primary` (-> Pricing) + `.btn` (-> How It Works); Unicode block mosaic illustration; teletext status strip (`brand · P100 · optional live clock`)
- features: P200 yellow header bar + black text; 3 `.card`s with Material Symbol inside colored chip (red/yellow/green + black icon), title, 2-line copy, page tag (`P201`-`P203`)
- how_it_works: P300; 3 steps with oversized `01`/`02`/`03` in red/yellow/green blocks + black text, title, short copy, `▶▶` block arrows (removed/stacked mobile)
- testimonials: P400; 3 `.card`s with alternating borders (magenta/cyan/green), `--text-primary` quote, cyan attribution, yellow `■■■■■` rating + `"5/5"` text
- pricing: P500; 3 tiers; middle tier 4px yellow border + magenta `"MOST POPULAR"` badge (black text); large VT323 price; green `■` bullets; per-tier `.btn` running loading blink -> success snap + toast
- faq: P600; 5-6 `<details>` items (`P601`...) with real Q&A
- cta: P700; full-width green block + black text (valid both modes), big headline, newsletter `.input-group`, privacy microcopy
- footer: P900; `#000000` bg, 4px cyan top border; brand + mosaic logo + tagline; Product/Company/Legal link columns; page-number link row (`P100 P200 P300`...); green copyright; magenta `:focus-visible` outlines

## DO / DONT
- do: restrict fills/text/borders strictly to the 7 teletext colors; open every section with a colored teletext page-number bar
- dont: use smooth gradients, `border-radius > 0`, soft shadows, blurs, opacity fades, raster images, inline SVGs, `#ff4444`, green/yellow/cyan running text on `#fefefe`, or parallel `--color-*` tokens
