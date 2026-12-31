# THEME: Retro Arcade Pixelado
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 8-bit classic online arcade; CRT monitor aesthetic; sharp pixel geometry; glitch & scanline micro-interactions
- brand: fictional online classic arcade; English arcade-themed copy only

## TOKENS
- light: cabinet mode; faded CRT-beige tone; near-white `--bg-primary: #fefefe` (never `#ffffff`); dark `--text-primary` / `--text-secondary` paired for contrast; shared tokens: `--primary: #0000FF` (Electric Blue), `--secondary: #FF0000` (Cherry Red), `--accent-yellow: #FFFF00`, `--accent-green: #00FF00`, `--accent-purple: #800080`, `--accent-cyan: #00FFFF`, `--text-success: #00FF00`, `--text-error: #FF0000`, `--border-default: #00FFFF`, `--border-success`, `--border-error`
- dark: default theme; CRT black `--bg-primary: #000000`; `--bg-secondary`; `--text-primary: #FFFF00` with `2px 2px #FF0000` text-shadow accents; `--text-secondary`; `--border-default: #00FFFF`
- shape: `--radius-sm: 0` (pixel corners), `--radius-md: 2px`, `--radius-lg: 4px`; `--shadow-sm`, `--shadow-md` hard offset pixel shadows (e.g. `4px 4px 0 #000000`); `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast: 120ms`, `--transition-normal: 250ms`, `--ease-standard: steps(4, end)`; `crt-scanline` 5s linear infinite overlay; fast glitch/fade transitions; `prefers-reduced-motion` falls back to instant fades

## TYPOGRAPHY & ICONS
- fonts: Google Font `"Press Start 2P"` bound to `--font-base` for headings and labels only; readable fallback body font (`Inter`) for long paragraphs
- scale: 8-bit display headings with `text-shadow: 2px 2px #FF0000` in dark CRT mode; legible sans body sizing
- icons: Google Material Symbols only; pure CSS (`box-shadow` pixel grids, gradients) allowed exclusively for decorative pixel-art graphics

## COMPONENT OVERRIDES
- btn: 2px solid `#00FFFF` border; hard pixel shadow; active `scale(0.97)` + quick glitch offset; loading via rotating Material Icon; distinct `.btn-danger` in both themes; Web Audio API oscillator blip on click (mutable, off-by-default-safe until user gesture)
- card: `--bg-secondary`; 2px `#00FFFF` border; hard pixel shadow; hover `translateY(-2px)` + shadow shift; `:focus-within` cyan border highlight
- other: global `crt-scanline` overlay (`5s linear infinite`); `repeating-linear-gradient` scanline-textured borders; screen-flicker on section transitions; fast glitch/fade modal transitions; invalid inputs show `#FF0000` border + `--text-error`

## SECTIONS
- header: dark-mode default toggle + Web Audio sound mute toggle
- hero: pure-CSS pixel-art graphic (`box-shadow` pixel grid/gradients); 8-bit headline with `text-shadow: 2px 2px #FF0000`; primary CTA button
- features: 3 cards ("500+ Classic Games", "Global Leaderboards", "Play Instantly in Browser")
- how_it_works: 3 numbered steps connected by a pixel dotted line
- testimonials: 3 player quotes with avatar placeholders and star ratings
- pricing: 3 tiers: Free ("Coin-Op"), Pro ("High Score", highlighted middle tier), Arcade ("Full Cabinet")
- faq: accessible accordion (`<details>`/`<summary>` or ARIA widget) with inline expanding answers
- cta: Final CTA newsletter signup form with validation feedback
- footer: secondary links, Material Symbols social icons, copyright

## DO / DONT
- do: default to dark CRT mode (`#000000` bg, `#FFFF00` text, `2px 2px #FF0000` shadow); build pixel-art graphics with pure CSS `box-shadow` grids/gradients; use `steps(4, end)` easing and mutable Web Audio API blips
- dont: never use `#ffffff` in light mode (use `#fefefe` / faded CRT-beige); never use inline SVGs, local icon files, or external audio files; never set long body paragraphs in `Press Start 2P`; never include lorem ipsum
