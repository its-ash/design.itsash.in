# THEME: Glitch Art
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2010s-present Glitch Art / Dark Tech & Cyber; datamosh, databending, RGB channel split, pixel sorting, block corruption, tearing, scan glitches, jitter, noise, broken-signal energy; sharp 0px corners, neon-on-black, stepped motion.
- brand: "DATAMOSH" browser-based glitch-art studio (datamoshing, pixel sorting, chromatic aberration tools for video/photo creators); terminal/error-log English register (`SIGNAL_ACQUIRED`, `ERR//`, `//SYS:`), legible and professional; zero lorem ipsum.

## TOKENS
- light: `[data-theme="light"]` pre-validated >=4.5:1 contrast; `--bg-primary: #e9e9e9` (never pure white); `--bg-secondary: #fefefe`; `--text-primary: #0a0a0a`; `--text-secondary: #4a4a4a`; `--primary: #c10030`; `--secondary: #006670`; `--text-success: #006b30`; `--text-error: #c10030`; `--border-default: #c10030`; `--border-error: #c10030`; `--border-success: #006b30`; `--accent: #006670`; `--on-primary: #fefefe`; `--border-muted: #cfcfcf`; `--shadow-sm: 2px 0 #ff003c, -2px 0 #00f0ff`; `--shadow-md: 4px 0 #ff003c, -4px 0 #00f0ff` (neon split shadows decorative only, never for text); `--noise: repeating-linear-gradient(0deg, rgba(0,0,0,0.05) 0 1px, transparent 1px 2px)`.
- dark: `:root, [data-theme="dark"]` default on `<html data-theme="dark">`; `--bg-primary: #050505`; `--bg-secondary: #0d0d0d`; `--text-primary: #f2f2f2`; `--text-secondary: #8a8a8a`; `--primary: #ff003c`; `--secondary: #00f0ff`; `--text-success: #00ff5f`; `--text-error: #ff003c`; `--border-default: #ff003c`; `--border-error: #ff003c`; `--border-success: #00ff5f`; `--accent: #00f0ff`; `--on-primary: #050505` (>=5:1 on red, never `#111`); `--border-muted: #262626`; `--shadow-sm: 2px 0 var(--primary), -2px 0 var(--secondary)`; `--shadow-md: 4px 0 var(--primary), -4px 0 var(--secondary)`; `--shadow-rgb-split: 2px 0 #ff003c, -2px 0 #00f0ff`; `--noise: repeating-linear-gradient(0deg, rgba(255,255,255,0.04) 0 1px, transparent 1px 2px)`.
- shape: sharp 0px corners everywhere (`--radius-sm: 0px; --radius-md: 0px; --radius-lg: 0px; --radius-pill: 0px`); `--spacing-gap: 24px`; `--space-1`..`--space-24` (4/8/12/16/24/32/48/64/96px); `--chromatic: drop-shadow(2px 0 #ff003c) drop-shadow(-2px 0 #00f0ff)`; `--z-scanlines: 50; --z-header: 90; --z-dropdown: 100; --z-modal: 200; --z-toast: 300`.
- motion: `--transition-fast: 120ms`; `--transition-normal: 250ms`; `--ease-standard: steps(2, jump-none)` (stepped glitch); `--ease-smooth: cubic-bezier(0.4, 0, 0.2, 1)`; burst-based corruption rule (short ~0.5s bursts inside ~4s rest cycles, never continuous high-intensity distortion); `prefers-reduced-motion: reduce` disables all glitch/jitter/scan/tear/smooth-scroll, keeps static +/-2px chromatic offsets + opacity/color transitions only.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Space Mono` (`--font-base: 'Space Mono', 'Courier New', monospace`) + `Major Mono Display` (`--font-display: 'Major Mono Display', var(--font-base)`).
- scale: `--text-xs: 0.75rem; --text-sm: 0.875rem; --text-base: 1rem; --text-lg: 1.125rem; --text-xl: 1.375rem; --text-2xl: 1.75rem; --text-3xl: 2.25rem; --text-4xl: 3rem; --text-5xl: 4rem`; `clamp()` fluid headings.
- icons: Google Material Symbols Outlined (`<span class="material-symbols-outlined" aria-hidden="true">`); zero inline SVGs, local icon files, or brand SVGs.

## COMPONENT OVERRIDES
- btn: 2px border, `box-shadow: var(--shadow-rgb-split)`, `--transition-fast` + `--ease-standard`; hover brightness + intensified chromatic shadow + brief `steps()` jitter burst; focus `2px solid var(--secondary)` offset 2px; `.btn--primary` (`var(--primary)` bg / `var(--on-primary)` text); `.btn--ghost` (transparent, bordered); `.btn--danger` (distinct in both themes); `.is-loading` (`"TRANSMITTING..."`); `.is-success` (`"SIGNAL RECEIVED"`) / `.is-error` (~3s revert).
- card: `var(--bg-secondary)`, 2px border, `var(--shadow-rgb-split)`, `padding: var(--space-6)`, radius 0; hover `translateY(-2px)` + intensified chromatic shadow + brief jitter burst; `.card--skeleton` shimmer (used in Demo Modal); `.card--empty`; `.card--featured` (pricing middle tier).
- other: hand-written CSS in `style.css` (no framework) using `@layer` order `tokens, base, layout, components, effects, utilities` + BEM only; `::selection` red bg + `--on-primary` text; fixed scanline overlay (`var(--noise)`, low opacity, `pointer-events: none`, `z-index: var(--z-scanlines)`); theme persistence `localStorage` key `datamosh-theme` -> `prefers-color-scheme` -> dark; only permitted data hooks `data-text` (glitch headings) and `data-theme` (`<html>`).

## SECTIONS
- header: sticky `var(--bg-secondary)`, 2px bottom border, `--z-header`; glitch-hover text logo; links (Features, How It Works, Testimonials, Pricing, FAQ) with chromatic text-shadow hover + `scroll-padding-top`; theme toggle (`dark_mode`/`light_mode`); `.btn--primary` "Get Access"; mobile hamburger (`menu`/`close`, `aria-expanded`, Esc/link close).
- hero: eyebrow `//SYS: SIGNAL_ACQUIRED v2.0.4`; `h1.glitch[data-text]` "CORRUPT THE SIGNAL. MAKE IT ART." (`::before`/`::after` `content: attr(data-text)` in `--primary` left / `--secondary` right with `clip-path: inset()` burst keyframes; static +/-2px `text-shadow` at rest); subcopy; `.btn--primary` -> Pricing + `.btn--ghost` "View Demo" -> Demo Modal; CSS-only "corrupted terminal" visual (clipped pseudo-element block slices, stacked-gradient pixel-sort bands, translate tearing keyframes, noise overlay; zero external images).
- features: kicker + `h2` chromatic hover; 3 `.card`s ("Datamosh Engine", "Pixel Sorter", "Chromatic Suite") with Material Symbols (`broken_image`, `graphic_eq`, `blur_on`).
- how_it_works: 3 steps (`01 UPLOAD` -> `02 CORRUPT` -> `03 EXPORT`), glitch numerals + icon + title + copy; desktop flex row connected by animated scanline/tear divider; column mobile.
- testimonials: 3 quote `.card`s with initials-block avatars (no external images), quote, name, muted role; hover chromatic quote shadow.
- pricing: 3 tiers: `GLITCH` ($0, `.btn--ghost`), `DATAMOSH` ($19/mo, `.card--featured`, `.badge` "MOST CORRUPTED" in `--on-primary` on `--primary`, `.btn--primary`), `SINGULARITY` ($49/mo, `.btn--ghost`); `check` icons; glitch-hover prices.
- faq: 5 native `<details>`/`<summary>` items with rotating `expand_more` icon, `:focus-visible` ring, styled open state, real Q&As (zero JS).
- cta: glitch `h2` + copy + newsletter `.input-group` (invalid -> inline icon + `aria-live` error; valid -> ~1.2s loading -> `.is-success` + Toast).
- footer: 3-4 columns (Product, Company, Resources, Legal), social row as text links or generic Material Symbols, copyright, `END_OF_TRANSMISSION //` status line, back-to-top link (`arrow_upward`).
- extra: Demo Modal (opened from Hero "View Demo"; glitch `clip-path` tear-in/tear-out, `.card--skeleton` shimmer briefly -> CSS signal visual of scanlines + chromatic offset blocks, focus trap, Esc/overlay close, focus restore); Toast (`z-index: var(--z-toast)`, `aria-live="polite"`, ~4s auto-dismiss + close button confirming signup).

## DO / DONT
- do: keep base text layer 100% legible behind clipped/offset glitch layers; use `--on-primary: #050505` on `#ff003c` (never `#111`); use semantic `--bg-*` / `--text-*` / `--border-*` token names (no `--color-*`); validate both light and dark modes.
- dont: run high-intensity glitch continuously; use neon `#ff003c` / `#00f0ff` for light-mode text; use `border-radius > 0`; include external images or brand SVGs.
