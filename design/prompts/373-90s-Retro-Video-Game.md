# THEME: 90s Retro Video Game
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Pixel Art, Neon, Y2K, Chunky, Nostalgic (1995-2005 arcade era)
- brand: fictional browser arcade subscription or retro-arcade product; English arcade copy ("PRESS START", "INSERT COIN", "PLAYER'S CHOICE", "HIGH SCORE")

## TOKENS
- light: "Day Arcade" (`:root`); `--primary: #FF69B4` (Hot Pink); `--secondary: #9B59B6` (Cyber Purple); `--accent-lime: #CCFF00`; `--accent-blue: #00BFFF`; `--accent-orange: #FF6B35`; `--accent-green: #00FF41`; `--accent-yellow: #FFD700`; `--accent-bubblegum: #FF85A2`; `--bg-primary: #FFF0F7` (never pure white); `--bg-secondary: #FEFEFE`; `--text-primary: #2D1B4E`; `--text-secondary: #6E5B8E`; `--text-success: #0B7A3E`; `--text-error: #C4001E`; `--border-default: #2D1B4E`; `--border-error: #C4001E`; `--border-success: #0B7A3E`; `--shadow-color: #2D1B4E`; `--glow-strength: 0.35`
- dark: "Night Arcade / CRT" (`.dark` and `@media (prefers-color-scheme: dark)`); `--bg-primary: #0D0B21`; `--bg-secondary: #1B1440`; `--text-primary: #F2EDFF`; `--text-secondary: #B9A9E0`; `--text-success: #00FF41`; `--text-error: #FF5D7A`; `--border-default: #B9A9E0`; `--border-error: #FF5D7A`; `--border-success: #00FF41`; `--shadow-color: #000000`; `--glow-strength: 1`
- shape: `--radius-sm: 0px` (pixel-sharp); `--radius-md: 4px`; `--radius-lg: 10px` (CRT panels); `--shadow-sm: 3px 3px 0 var(--shadow-color)`; `--shadow-md: 6px 6px 0 var(--shadow-color)` (hard offset, zero blur); `--spacing-gap: 1.5rem`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; `--z-scanline: 400`
- motion: `--transition-fast: 120ms`; `--transition-normal: 250ms`; `--ease-standard: cubic-bezier(0.34, 1.56, 0.64, 1)`; `--ease-pixel: steps(3, end)`

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Press Start 2P', monospace` (display/hero, "STAGE" numerals, prices; uppercase, line-height >=1.6); `--font-heading` / `--font-base: 'Rubik', sans-serif` (weights 400/500/700/800/900; chunky 800+ titles, buttons, body)
- scale: fluid `clamp()` sizing; restrict Press Start 2P to headings/short labels; Rubik for all body and FAQ answers
- icons: Google Material Symbols Rounded (`FILL 1`), chunky large size, neon tint, glow `text-shadow`; glyphs: `light_mode`/`dark_mode`, `menu`, `sports_esports`, `bolt`, `palette`, `star`, `check_circle`, `error`, `expand_more`, `progress`

## COMPONENT OVERRIDES
- btn: Rubik 800 uppercase, letter-spaced, 4px pixel border, `--shadow-sm`; `.btn--primary` (Hot Pink to Cyber Purple gradient, light text); `.btn--secondary` (`#CCFF00` fill, `#2D1B4E` `--text-primary` text); `.btn--ghost` (transparent, neon border); `.btn--danger` (Neon Orange/red, distinct in both themes); hover `translate(-2px, -2px)`, `--shadow-md`, `0 0 10px var(--primary)`; focus-visible `outline: 3px solid var(--accent-lime); outline-offset: 3px`; active `scale(0.97)` + shadow collapse to 0; loading uses blinking pixel square or rotating `progress`
- card: `--bg-secondary`, 4px `--border-default` pixel border, hard shadow, `--spacing-gap` padding; hover `translateY(-2px)`, larger shadow, neon border glow; `:focus-within` border shifts to `--primary`; `.card--crt` (`--radius-lg`, `box-shadow: inset 0 0 100px rgba(0,0,0,0.3)` + dark-mode vignette)
- other: custom CSS only with `@layer base, components, utilities`; `.pixel-border` (`4px solid var(--border-default)` + stepped pixel corner notches via layered `box-shadow` or `clip-path`, `--radius-sm`); `.crt-scanlines` fixed overlay (`repeating-linear-gradient` 2px dark / 4px transparent lines, `--z-scanline`, `pointer-events: none`, opacity <=0.10 light / <=0.15 dark, optional 8s linear drift); `.blink` (`@keyframes blink { 50% { opacity: 0 } }` `steps(1)` >=1s, <=3 flashes/sec); FAQ uses native `<details>`/`<summary>` (Rubik 700, 180deg rotating `expand_more`, `--primary` open accent)

## SECTIONS
- header: sticky; Press Start 2P wordmark; smooth-scroll links (Features, How It Works, Pricing, FAQ); `.btn` theme toggle (`aria-label` "Switch to Night Arcade mode" / "Switch to Day Arcade mode"); mobile `menu` drawer
- hero: full-viewport `.crt-screen`; gradient `linear-gradient(180deg, #FF69B4, #9B59B6)` light / `linear-gradient(180deg, #9B59B6, #0D0B21)` dark; `.blink` "INSERT COIN" eyebrow; Press Start 2P `h1` (`background-clip: text` gradient allowed + neon `text-shadow` scaled by `--glow-strength`); Rubik subhead; `.btn--primary` "START PLAYING" + `.btn--ghost` "VIEW PRICING"; pure-CSS 8-bit starfield/clouds/hearts/coins/gamepad (`box-shadow` pixel art, `aria-hidden`, contained); scroll cue
- features: 3 `.card` grid (`align-items: stretch` exception commented); Material Symbol in pixel-bordered tile, Rubik 800 title, copy
- how_it_works: 3 steps; Press Start 2P "STAGE 1/2/3" pixel badge, Rubik 800 title, copy; dashed pixel connector on desktop; optional IntersectionObserver reveal
- testimonials: 3 `.card--crt` panels; CSS pixel-art avatar or initials tile; 5x `star` rating; themed quote, name, handle
- pricing: 3 tiers; middle `.card--featured` `scale(1.05)` desktop, gradient border, CSS "PLAYER'S CHOICE" ribbon, stronger glow; Press Start 2P name + price + "/month"; `check_circle` feature list; featured `.btn--primary`, others `.btn--ghost`
- faq: 4-6 native `<details>` items in centered single column with themed intro
- cta: gradient `.crt-screen` panel; "READY PLAYER ONE?" headline; email `.input-group` + `.btn--primary` "JOIN THE ARCADE" ("PLAYER ADDED!" success); privacy microcopy
- footer: `--bg-secondary` (darkest tone in dark mode); logo + tagline, Product/Company/Support columns, Material Symbol social tiles, `"© 2025 [PRODUCT]. ALL RIGHTS RESERVED."`
- extra: fixed `<div class="crt-scanlines" aria-hidden="true">`

## DO / DONT
- do: pair light backgrounds with dark text and vice versa; apply `overflow-x: clip` on `body`; keep base text AA-compliant under neon `text-shadow`; use `image-rendering: pixelated` on any raster art; disable blink/scanline drift/float/transforms under `prefers-reduced-motion`
- dont: use neon accents (`#CCFF00`, `#00FF41`, `#FFD700`, `#00BFFF`) as text on light backgrounds; use Press Start 2P for body/FAQ answer copy; flash >3x/sec; use `#ffffff`, inline SVGs, local icon files, or emoji icons
