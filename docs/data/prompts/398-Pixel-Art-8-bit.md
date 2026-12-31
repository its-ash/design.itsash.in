# THEME: Pixel Art 8-bit
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1980s NES/arcade screen retro gaming; blocky shapes, hard 4px borders, hard-offset shadows, limited NES palette, step-based motion, CRT scanline overlay
- brand: Fictional English retro game asset studio / pixel-art creation platform (e.g. PIXELFORGE); punchy arcade voice (`PRESS START`, `INSERT COIN`, `LEVEL UP`, `HIGH SCORE`, `1UP`, `CONTINUE?`, `GAME OVER`); localStorage key `"pixel-theme"`; copyright `"© 2025 PIXELFORGE. ALL RIGHTS RESERVED."`; no lorem ipsum

## TOKENS
- light: DAY MODE; `--bg-primary: #FCFCFC` (Pixel White, never `#ffffff`); `--bg-secondary: #F0F0F0`; `--text-primary: #0D0D0D` (NES Black); `--text-secondary: #4A4A4A`; `--primary: #0058F8` (Pixel Blue); `--secondary: #F8D800` (Pixel Yellow); `--accent-green: #00A800`; `--accent-red: #E40058`; `--accent-cyan: #00E8D8`; `--accent-orange: #F87800`; `--text-success: #008000`; `--text-error: #E40058`; `--border-default: #0D0D0D`; `--border-success: #00A800`; `--border-error: #E40058`; `--focus-ring: #00E8D8`; `--shadow-color: #0D0D0D`; explicit filled pairings: `#F8D800` bg -> `#0D0D0D` text (never white), `#0058F8` bg -> `#FCFCFC` text, `#00A800` bg -> `#0D0D0D` text, `#E40058` bg -> `#FCFCFC` text
- dark: NIGHT MODE; `--bg-primary: #0D0D0D`; `--bg-secondary: #1F1F1F`; `--text-primary: #FCFCFC`; `--text-secondary: #B8B8B8`; `--border-default: #FCFCFC`; `--shadow-color: #FCFCFC` (hard white shadows/borders on black); `--text-success: #00A800`; lightened red for dark-mode error body text; `.dark`/`.light` on `<html>` override `prefers-color-scheme`; `color-scheme: light dark`
- shape: `--radius-sm: 0; --radius-md: 0; --radius-lg: 0` (THEME EXCEPTION: zero rounded corners); `--shadow-sm: 4px 4px 0 var(--shadow-color)`; `--shadow-md: 8px 8px 0 var(--shadow-color)`; `--spacing-gap: 1rem`; strict 4px grid (`4/8/12/16/24/32/48/64`px) for all borders, shadow steps, padding, gaps, icon boxes; `--z-dropdown: 100; --z-modal: 200; --z-toast: 300; --z-crt: 400`
- motion: THEME EXCEPTION: step-based timing only, no smooth easing or interpolated fades; `--transition-fast: 100ms steps(2)`; `--transition-normal: 200ms steps(4)`; `--ease-standard: steps(4, end)`; `prefers-reduced-motion: reduce` disables blink, spinner, skeleton, scanline flicker, accordion animations

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Press Start 2P', monospace` (headings, buttons, labels, badges); `--font-base: 'VT323', monospace` (body copy)
- scale: VT323 body `>=18px`, line-height `>=1.5`; Press Start 2P uppercase on buttons/labels at legible sizes
- icons: Google Material Symbols (Outlined) rendered inside blocky 4px-bordered square containers on the 4px grid; `star` (ratings), `check`, `close`, `expand_more`, `menu`/`close`

## COMPONENT OVERRIDES
- btn: Press Start 2P uppercase; `border: 4px solid var(--border-default)`; `box-shadow: var(--shadow-sm)`; hover shifts bg/brightness + shadow `4px 4px` -> `6px 6px` (`--transition-fast`); focus `4px solid var(--focus-ring)` outline with 4px offset (no blur); active THEME EXCEPTION: `transform: translate(4px, 4px)` + `box-shadow: none` instead of `scale(0.97)`; `.is-loading` CSS square spinner rotating in `steps(4)`; `.btn--danger` uses `--accent-red` bg with `#FCFCFC` text in both themes
- card: `border: 4px solid var(--border-default)`; `box-shadow: var(--shadow-sm)`; hover `translateY(-2px)` + `--shadow-md` in steps; focus-within border `var(--primary)`; skeleton THEME EXCEPTION: blinking solid two-tone block placeholders with `steps(2)` (no gradient shimmer)
- other: inputs use 4px border, VT323 `>=18px`, 4px `var(--focus-ring)` focus outline, zero radius; modal uses `steps()` transitions at `--z-modal`; CRT scanline overlay (`body::after` or fixed element, `z-index: var(--z-crt)`, `pointer-events: none`) uses THEME EXCEPTION hard-stop `repeating-linear-gradient` (2px transparent / 2px low-opacity black in light, low-opacity white in dark) with optional `steps()` flicker; Tailwind Play CDN for structural flex/spacing utilities only, BEM classes in `style.css`

## SECTIONS
- header: sticky; Press Start 2P text logo; nav links (Features, How It Works, Pricing, FAQ); retro "DAY/NIGHT" toggle (`aria-pressed`, dynamic `aria-label` "Activate dark mode"/"Activate light mode"); compact CTA; 4px bottom border; `--bg-primary`; mobile `menu`/`close` dropdown at `--z-dropdown`
- hero: `#hero`; "INSERT COIN" style eyebrow tag; `h1` Press Start 2P with one palette accent; VT323 subheadline; `.btn--primary` "PRESS START" (`steps(1)` blink on accent prompt) + `.btn--secondary` "VIEW FEATURES"; decorative CSS `box-shadow` pixel sprite on a single element (no image files); centered flex column
- features: `#features`; heading + 3 `.card`s; Material Symbol in blocky 4px square container, Press Start 2P title, VT323 body
- how_it_works: `#how-it-works`; 3 game-level steps ("LEVEL 1/2/3" badges in `--secondary` with dark text, step title, description) connected by 4px dashed border line; column mobile, row desktop
- testimonials: `#testimonials`; 3 RPG-dialogue-style cards (double 4px border effect via border + offset `box-shadow`); large VT323 quote; blocky initial-tile avatar (letter in colored square, no images); author handle; 5-star Material Symbol `star` in `--secondary` + sr-only "Rated 5 out of 5"
- pricing: `#pricing`; 3 tiers (e.g. STARTER / ARCADE / LEGEND) in Press Start 2P; price; `check` green / `close` muted gray icons with accessible text; middle tier highlighted with 4px `--secondary` border, `--shadow-md`, "MOST POPULAR" text badge, `.btn--primary` (outer tiers `.btn--secondary`)
- faq: `#faq`; full-width flex `<button>` (`aria-expanded`, `aria-controls`) + `role="region"` panel; Material Symbol `expand_more` rotating in `steps()`; `steps()` open/close
- cta: `#cta`; full-width banner on `--primary` with `#FCFCFC` text, 4px border, "READY PLAYER ONE?"-style heading, short copy, large blinking "PRESS START" `.btn--secondary` (yellow bg, black text)
- footer: brand + tagline; 2-3 secondary link groups with Press Start 2P titles (4px blocky underline hover/focus); Material Symbol social icon buttons; optional newsletter input; bottom bar `"© 2025 PIXELFORGE. ALL RIGHTS RESERVED."` + "BACK TO TOP" link

## DO / DONT
- do: apply `image-rendering: pixelated` to any `img`/`canvas`; draw decorative pixel sprites via CSS `box-shadow` step technique; enforce strict 4px grid and `steps()` timing everywhere
- dont: use `#ffffff` (use `#FCFCFC`), `border-radius` (must be 0), soft gradients (except hard-stop 2px CRT scanlines), smooth easing/fades, inline SVGs, emoji icons, or image files
