# THEME: 8-Bit Orbit
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1980s Retro-Tech, Neon, Pixel-Art, Cyberpunk arcade; mood: CRT screen glowing at 2am
- brand: "8-Bit Orbit" in English arcade tone; avoid trademarked phrases (e.g., "Ready Player One"); hand-authored CSS with `@layer` (tokens, base, layout, components, utilities) in `style.css` + single `<script defer src="script.js">`; Tailwind CDN forbidden

## TOKENS
- light: NONE (dark-only theme exception; `:root` is the dark palette mirrored under `@media (prefers-color-scheme: dark)` and `.dark`; `color-scheme: dark`; header toggle is "CRT FX" instead of light/dark)
- dark: `--primary:#F0A6CA` (Neon Pink: primary actions, brand borders, accents; NOT void canvas); `--secondary:#5EDCF4` (Neon Cyan: links, focus rings, glow accents); `--accent:#F4D03F` (Neon Yellow: badges, highlights, stars); `--bg-primary:#0A0E27` (Void page canvas); `--bg-secondary:#0F1B3D` (Deep Navy cards/header/CTA); `--text-primary:#E2D5F2` (Lavender headings/body); `--text-secondary:#A79BC9` (>=4.5:1 on both bg); `--text-success:#5EDCF4` ("SYSTEM ONLINE"); `--text-error:#FF6B9D`; `--border-default:#26345F`; `--border-success:#5EDCF4`; `--border-error:#FF6B9D`; pairing: dark bg + light text, filled buttons invert (Pink/Yellow/Cyan fill + Deep Navy text), `#fefefe` max if near-white needed, never `#ffffff`
- shape: `--radius-sm:0px`; `--radius-md:0px`; `--radius-lg:0px` (sharp pixel-art corners); `2px solid` borders on every card/button/input/badge/frame; `--shadow-sm:0 0 8px rgba(94,220,244,.35)`; `--shadow-md:0 0 16px rgba(240,166,202,.30)`; `--shadow-pixel:4px 4px 0 0 #050817` (hard offset, zero blur); `--glow-pink`/`--glow-cyan`/`--glow-yellow`: `0 0 8px <color>`; `--spacing-gap:1.5rem`; `--z-overlay:50`, `--z-dropdown:60`, `--z-modal:100`, `--z-toast:200`
- motion: `--transition-fast:150ms` (neon hue shifts); `--transition-normal:300ms`; `--ease-standard:cubic-bezier(.2,0,.2,1)`; `steps()` for chunky retro spinner/shimmer/blinking cursor; `prefers-reduced-motion`: CRT FX forced OFF, disable flicker/cursor/reveals/`steps()`, keep <=150ms color transitions only

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Tektur', monospace` (400;500;700;800;900) for headings, CTAs, numeric badges; `--font-base:'Space Mono', monospace` (400;700;400i) for body, meta, technical data
- scale: fluid `clamp()` sizing; `text-shadow:0 0 8px` neon glow on hero `h1`, section headers, key accents (never on body paragraphs); Tektur 900 hero `h1`; Tektur 700 uppercase tracked CTAs
- icons: Google Material Symbols Sharp only (zero inline SVGs or local icon files); glyphs: `tv`, `menu`, `memory`, `bolt`, `sports_esports`, `star`, `check`, `close`, `arrow_upward`

## COMPONENT OVERRIDES
- btn: 2px pixel border, 0px radius, Tektur 700 uppercase; `.btn--primary` (Neon Pink fill, navy text), `.btn--secondary` (transparent, 2px cyan border, cyan text), `.btn--danger` (neon red-magenta); hover `translate(-2px,-2px)` + growing pixel shadow + intensified glow + 150ms hue shift; focus `3px solid var(--secondary)` + glow offset; active `scale(0.97)` + high-contrast fill invert; `.is-loading` rotating pixel square using `steps()`
- card: `--bg-secondary`, 2px pixel border, `var(--shadow-pixel)`; hover `translateY(-2px)` + border hue shift + neon glow; `.card--skeleton` chunky `steps()` shimmer; `.card--empty` Material icon + guidance text
- other: `.input-group` cyan focus ring+glow, valid cyan border+check, invalid `#FF6B9D` border+error icon+message; FAQ `<details>`/`<summary>` or ARIA accordion with 2px pixel borders, rotating plus/minus icon, 150ms hover color shift; CSS-only pixel art via gradients + `box-shadow` pixel grids (no external images, `image-rendering:pixelated` if raster `<img>` ever used)

## SECTIONS
- header: sticky `--bg-secondary`, 2px bottom border; CSS pixel-grid logo mark + "8-BIT ORBIT" Tektur wordmark; nav links (Features, How It Works, Testimonials, Pricing, FAQ) with 150ms pink->cyan hover shift; `.btn--primary` "PRESS START"; CRT FX toggle (`tv`, `aria-pressed`, `aria-label="Toggle CRT scanline effects"`, `localStorage` key `crt-fx`, default ON); mobile hamburger (`menu`, panel `--z-dropdown`, Esc/link close)
- hero: Tektur 900 `h1` with cyan neon glow ("TAKE YOUR PRODUCT INTO THE 8-BIT ORBIT"); Space Mono subheadline; `.btn--primary` "INSERT COIN" + `.btn--secondary` "VIEW DEMO"; mono trust line + Material icon ("9,000+ operators online"); CSS pixel-art planet with orbiting rings and rocket sprite; optional blinking-cursor "PRESS ANY KEY"
- features: 3 cards; global section header pattern (Space Mono cyan eyebrow `[ SYS.01 // FEATURES ]` + Tektur `h2` with 2px segmented pixel underline); Material Sharp icons (`memory`, `bolt`, `sports_esports`) in alternating neon colors; Tektur titles + Space Mono copy (Pixel-Perfect Precision, Zero-Lag Engine, Infinite Combos)
- how_it_works: 3 steps; Tektur yellow `01`/`02`/`03` badges + titles + mono copy (Insert Coin -> Choose Your Craft -> Enter Orbit); dashed pixel connector (horizontal flex row desktop, vertical column mobile)
- testimonials: 3 cards; CSS pixel-art avatar or Tektur initials block; 5-star row with Material `star` in `--accent`; Space Mono quote, name, role; hover lift + glow
- pricing: 3 tiers: CABINET ($0), ARCADE ($19, featured: yellow 2px border, glow, "MOST PLAYED" text badge, `.btn--primary`), TOURNAMENT ($49); Monthly/Yearly segmented toggle (`aria-pressed`, 150ms price shift, `aria-live="polite"` "Showing yearly prices - save 20%"); cyan `check` / muted `close` lists; focus-within highlight
- faq: 5-6 arcade-flavored items (setup, pricing, compatibility, support); 2px pixel borders; Space Mono answers
- cta: `--bg-secondary` band with glow accents; Tektur glowing `h2` ("READY, PLAYER? PRESS START."); email `.input-group` + `.btn--primary` "JOIN THE ARCADE" (~1.2s `.is-loading` -> `aria-live` "REGISTRATION COMPLETE - WELCOME, PLAYER")
- footer: logo + one-line mono blurb; 4 link columns (Product, Company, Support, Legal); social links as Space Mono uppercase text links (no SVG brand logos); copyright "© 2025 8-BIT ORBIT - ALL RIGHTS RESERVED"; back-to-top `.btn--secondary` with `arrow_upward`
- extra: fixed full-viewport CRT scanlines overlay + faint vignette (`::after` on `body` or dedicated element, `repeating-linear-gradient` ~2px period, <=6% darkening, `pointer-events:none`, `aria-hidden="true"`, `z-index:var(--z-overlay)`) toggled by CRT FX; CSS pixel starfield background

## DO / DONT
- do: keep `#0A0E27` as void canvas and `#F0A6CA` as Neon Pink accent; enforce 0px radius and hard `#050817` pixel shadows; invert filled buttons to Deep Navy text; use `steps()` for chunky retro animations
- dont: build a light palette; use `#ffffff` (use `#fefefe` max); apply neon `text-shadow` to body paragraphs; use blur filters on pixel art; use inline SVGs, CSS Grid, Tailwind CDN, or "Ready Player One"
