# THEME: CABINET 07 - TILT
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Retro 1990s digital arcade; pixel, cabinet, neon glow, CRT scanlines, neumorphism; arcade English copy ("PRESS START", "INSERT COIN", "READY PLAYER 1", "HIGH SCORE", "CONTINUE?")
- brand: CABINET 07 (`© 199X-2025 CABINET 07`); logo "CABINET 07" in `--font-display` with layered `text-shadow` glow

## TOKENS
- light: DEFAULT (first visit defaults to Light overriding `prefers-color-scheme`; honor `localStorage` once toggled); `--bg-primary:#ece7f4`; `--bg-secondary:#f6f2fb`; `--text-primary:#171226`; `--text-secondary:#3a2b5e`; `--primary:#2a2140`; `--secondary:#3a2b5e`; `--accent-glow:#8b5cf6` (in `#8b5cf6-#9d7bff` range); neumorphic dual shadows (light highlight + deep purple `rgba(11,9,19,0.25)`)
- dark: `.dark` + `@media (prefers-color-scheme: dark)`; `--bg-primary:#0b0913`; `--bg-secondary:#171226`; `--text-primary:#ece7f4`; `--text-secondary:#b3a8d1`; `--primary:#3a2b5e`; `--secondary:#241a40`; `--accent-glow:#8b5cf6` / `#9d7bff`; amplified `box-shadow`/`text-shadow` glows from palette `rgba()`
- shape: `--radius-sm:4px`; `--radius-md:8px`; `--radius-lg:16px`; `--shadow-sm`, `--shadow-md`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`; small pixel radii on controls, larger radii for pills and cabinet screen; uses `mix-blend-mode`, `aspect-ratio`, `text-shadow`, `box-shadow`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; animated gradient position shift, gently animated CRT `repeating-linear-gradient` scanlines, floating CSS pixel particles (`aria-hidden`), cabinet "TILT" wobble keyframe, blinking "READY PLAYER 1", "HIGH SCORES" marquee ticker (pause on hover); disable/reduce keyframes under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-display:"Press Start 2P"`; `--font-accent:"VT323"` (accent labels, tickers, HUD microcopy, step numerals); `--font-base:"Space Grotesk"` (or `"Inter"`)
- scale: fluid `clamp()` sizing; pixel display voice with layered glow `text-shadow`
- icons: Google Material Symbols only; glyphs: `sports_esports`, `bolt`, `palette`, `star`, `check_circle`, `close`, `menu`, `help`, `arrow_forward`, `light_mode`, `dark_mode`

## COMPONENT OVERRIDES
- btn: `.btn--primary`, `.btn--secondary`, `.btn--ghost`, `.btn--danger` (distinct in both themes); chunky arcade bottom shadow `box-shadow:0 4px 0 <darker shade>`, pixel border, `--font-display`/`--font-accent` label; active compresses `translateY(3px)` + bottom shadow `0 1px 0` (or `scale(0.97)`)
- card: `--bg-secondary`, `--border-default`, dual neumorphic shadows; hover `translateY(-2px)` + glow shift; `.card--skeleton` shimmer + empty state with Material Symbol
- other: custom `style.css` preferred (Tailwind allowed only in `@layer components` mapped to tokens/BEM); optional "Watch Demo" modal (`--z-modal`); optional monthly/annual pricing toggle (`aria-pressed`, `aria-live`)

## SECTIONS
- header: sticky; "CABINET 07" glow logo; nav (Features, How It Works, Testimonials, Pricing, FAQ); `light_mode`/`dark_mode` toggle; mobile hamburger (`--z-dropdown`); JS scroll class adds solid/blurred bg
- hero: full-viewport flex over animated purple gradient + `mix-blend-mode` overlay + CRT scanlines + floating CSS pixel particles; glow H1; CTAs "PRESS START" (`.btn--primary`) + "INSERT COIN" (`.btn--ghost`); signature visual: CSS-only tilted arcade cabinet (`aspect-ratio:3/4` cabinet, `4/3` screen, `transform:rotate()` + TILT wobble keyframe, screen gradient + blinking "READY PLAYER 1")
- features: 3 `.card`s; neumorphic surface, glowing Material badge (`sports_esports`, `bolt`, `palette`), title, copy
- how_it_works: 3 steps; oversized pixel numerals `01`/`02`/`03` in `--font-accent`, dashed connector desktop / vertical mobile, 1 Material icon per step, scroll entrance
- testimonials: optional "HIGH SCORES" marquee ticker above 3 cards; quote icon, copy, 5 `star` icons + accessible text rating, CSS initials avatar (`aspect-ratio:1`), name/role
- pricing: 3 `.pricing-card`s; middle tier featured ("TOP SCORE" badge, glow border, elevated scale); `check_circle` feature lists; per-tier `.btn` CTA; optional monthly/annual toggle
- faq: 5-6 arcade-themed accordion items
- cta: full-width palette-purple gradient (`mix-blend-mode` + glow), headline, "PRESS START" button showing loading -> success sequence, email `.input-group` with validation + `aria-live`
- footer: columns (Games, Company, Support, Legal), Material Symbol social icons, "© 199X-2025 CABINET 07" copyright, optional blinking "INSERT COIN" easter egg

## DO / DONT
- do: default first visit to Light overriding `prefers-color-scheme`; enforce BEM (`block__element--modifier`); ensure blinking text never carries sole information
- dont: never use `#ffffff` (use `#fefefe` for near-white elevated surface); no inline SVGs, local icons, or emojis
