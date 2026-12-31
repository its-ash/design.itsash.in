# THEME: PIXEL ARCADE (1980s NES Aesthetic)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: retro 8-bit/16-bit 1980s NES arcade; blocky, nostalgic, crisp 0px edges, 4px/8px grid, hard-edged pixel shadows, `steps()` frame-by-frame motion, optional CRT scanlines.
- brand: coherent invented retro-game-creation product name (in the spirit of `"PIXELFORGE"`); authentic English arcade-voice copy throughout.

## TOKENS
- light: default when no system dark preference (storage key `theme`, `.dark`/`.light` on `<html>` + `prefers-color-scheme` fallback); `--primary: #0058f8` (NES blue) + `--primary-contrast: #fefefe`; `--secondary: #f8b800` (NES yellow) + `--secondary-contrast: #121212`; `--accent-red: #d82800`; `--accent-green: #00a800`; `--accent-cyan: #3cbcfc`; `--bg-primary: #f2ecdc` (arcade cream, never `#ffffff`); `--bg-secondary: #fefefe`; `--bg-invert: #121212` + `--text-invert: #f2ecdc`; `--text-primary: #121212`; `--text-secondary: #4f4a3d`; `--text-success: #0b6b0b`; `--text-error: #b71c1c`; `--border-default: #121212`; `--border-success: #0b6b0b`; `--border-error: #b71c1c`; `--pixel-outline: #121212`; `--pixel-shadow: #121212`.
- dark: `--primary: #3cbcfc` + `--primary-contrast: #121212`; `--bg-primary: #12121e`; `--bg-secondary: #1f1f33`; `--bg-invert: #fefefe` + `--text-invert: #12121e`; `--text-primary: #f8f8f8`; `--text-secondary: #a8a8c0`; `--text-success: #58d854`; `--text-error: #fc7460`; `--border-default: #e8e8f0`; `--border-success: #58d854`; `--border-error: #fc7460`; `--pixel-outline: #f0f0f0`; `--pixel-shadow: #000000`.
- shape: `--radius-sm: 0`; `--radius-md: 0`; `--radius-lg: 0`; `--shadow-sm: 2px 2px 0 0 var(--pixel-shadow)`; `--shadow-md: 4px 4px 0 0 var(--pixel-shadow)`; `--spacing-gap: 1rem` (4px/8px grid); 3-4px solid borders + stacked `box-shadow`; `image-rendering: pixelated` (`crisp-edges` fallback); `--z-scanlines: 80`; `--z-header: 90`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`.
- motion: `--transition-fast: 60ms`; `--transition-normal: 120ms`; `--ease-standard: linear`; color/fill swaps 0s instant; all loops use `steps()` (`steps(2)` 1s infinite cursor blink, `steps(1, end)` sprite frames); `prefers-reduced-motion: reduce` makes cursor static, centers static marquee, pauses sprites.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` (`preconnect`); `--font-display: 'Press Start 2P', 'VT323', monospace` (headings, buttons, prices, nav; uppercase; min 12px; `-webkit-font-smoothing: none`); `--font-base: 'VT323', monospace` (body, forms, FAQ answers; min 18px).
- scale: H1 `clamp(1.5rem, 5vw, 3rem)`; feature titles `<=16px` (`Press Start 2P`); input 20px (`VT323`); FAQ summary 12-14px (`Press Start 2P`).
- icons: Google Material Symbols Outlined (`FILL 1`) in blocky bordered chips; glyphs: `dark_mode`, `light_mode`, `menu`, `videogame_asset`, `add`, `person`, `star`, `check`. Pure-CSS pixel art (box-shadow grids, conic/repeating gradients) for sprites/hearts/coins/dithering/starfields (`aria-hidden="true"`).

## COMPONENT OVERRIDES
- btn: min-height 48px, 12px `--font-display`, 3-4px `--pixel-outline`, `--shadow-md`, 0 radius; variants `--primary`, `--secondary`, `--ghost`, `--danger` (error-red fill, black outline); hover shadow `6px 6px 0`; focus-visible 3px `--accent-cyan` outline + 3px offset; active overrides `scale(0.97)` with `translate(2px, 2px)` + 0 shadow; `.is-loading` uses CSS `steps()` pixel spinner; `.is-success`/`.is-error` flash `--accent-green`/`--accent-red` + icon + `aria-live`.
- card: 4px pixel outline, `--shadow-md`, 0 radius; hover `translateY(-4px)` + 6px shadow; focus-within shifts outline to `--primary`; `.card--skeleton` uses `steps()` opacity keyframes; `.card--empty` (`videogame_asset` + guidance).
- other: Tailwind Play CDN (`https://cdn.tailwindcss.com`, no inline `tailwind.config`) for layout utilities only + BEM in `style.css` for all visuals; `.input` 4px border, 48px height, 20px VT323, focus 3px `--primary` outline + offset pixel ring; FAQ uses native `<details class="faq__item">`/`<summary>` with instant 45deg `add` rotation (no transition); no modals; optional fixed CRT scanlines (`<=5%` black repeating gradient, `pointer-events: none`, `--z-scanlines`).

## SECTIONS
- header: sticky HUD bar, `--bg-secondary`, 4px bottom border, `--z-header`; wordmark + anchors (Features, How It Works, Pricing, FAQ) + theme toggle + small `.btn--primary` `"Start"`; `<768px` `menu` button dropdown (`--z-dropdown`, Esc + outside click close, moves focus inside).
- hero: `min-height: calc(100vh - 64px)`, centered; light bg = cream + `conic-gradient` checkerboard dither band; dark bg = `#12121e` + `radial-gradient` starfield on 8px grid; kicker `"★ NEW GAME ★"`, H1 + blinking block cursor, VT323 subhead, `.btn--primary` `"Press Start"` + `.btn--secondary` `"Explore Features"`, blinking `"PRESS START"` prompt, 1 animated CSS pixel sprite (`aria-hidden`).
- extra: Marquee Strip (after Hero, optional pre-footer repeat) - black bar, yellow `Press Start 2P` text (`"INSERT COIN ★ PRESS START ★ HIGH SCORE ★ 1UP..."`), duplicated track (`aria-hidden="true"`), pauses on hover/focus.
- features: 3 `.card`s (row -> col); bordered icon chip + `Press Start 2P` title + VT323 body + optional `"NEW"`/`"1UP"` pixel badge.
- how_it_works: 3 steps labeled `LEVEL 1` / `LEVEL 2` / `LEVEL 3` (number plate in bordered square + Material icon + h3 + VT323) joined by `repeating-linear-gradient` dashed pixel line (horizontal desktop, vertical mobile).
- testimonials: 3 quote cards; blocky dither or `person` avatar square, VT323 quote, 12px `Press Start 2P` name, VT323 `--text-secondary` role, 5 `star` icons + sr-only `"Rated 5 out of 5 stars"`.
- pricing: 3 equal-height tiers (`items-stretch`); name, large price + `"/month"`, 4-6 features with `--text-success` `check` icons; middle `--featured` has extra 4px accent outline, `"MOST POPULAR"` badge, larger padding (no scale transform), `.btn--primary` (others `.btn--secondary`).
- faq: max-width 720px; 5-6 native `<details>` items.
- cta: full-width `--primary` / `--primary-contrast` panel; email `.input` (48px) + `.btn` `"Start Playing"` (regex validation, `aria-describedby` + `aria-live`, ~1.2s `.is-loading`, `.is-success` `"READY PLAYER ONE - check your inbox"` or `.is-error`).
- footer: `--bg-invert` / `--text-invert`; brand + tagline, 3 columns (Product / Company / Support), Material social icon buttons (`aria-label`), pixel dashed divider above legal bar (auto year + Privacy/Terms).

## DO / DONT
- do: keep transitions `<=120ms linear` (0s color swaps ok); snap spacing/sizes to 4px/8px grid; apply `-webkit-font-smoothing: none` on display font and `image-rendering: pixelated`; document flex `align-items` exceptions at top of `style.css`.
- dont: use Tailwind color/`rounded-*`/`shadow-*` utilities, inline `tailwind.config`, `border-radius > 0`, blurred shadows, modals, `scale()` on featured pricing/active button, `Press Start 2P` < 12px, or `VT323` < 18px.
