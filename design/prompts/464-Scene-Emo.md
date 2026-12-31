# THEME: Scene / Emo (2004-2012 Nostalgia)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: mid-2000s Myspace scene subculture and emo band art; loud, angsty, DIY; neon + black, hot pink, leopard print, checkerboard, glittery graphics, hearts/skulls, Comic-Sans-adjacent chaos, sparkles
- brand: English 2000s scene slang ("totally not a phase", "keep it loud", "xXx", "Top 8", "rawr"); playful angst only (no slurs or self-harm references); no lorem ipsum

## TOKENS
- light: derived "glitter-paper" variant (never `#ffffff`): `--bg-primary:#fdf0f8`; `--bg-secondary:#fbe4f3`; `--surface-strong:#f6d8ec`; `--border-default:#ff2fb0`; `--text-primary:#1c0515`; `--text-secondary:#7a5580`; `--primary:#ff2fb0` (hot pink); `--secondary:#ccff00` (acid green); `--electric:#7a2fff`; `--text-success:#557a00`; `--border-success:#557a00`; `--text-error:#c40033`; `--border-error:#c40033`; `--checkerboard:repeating-conic-gradient(...) 0 0 / 16px 16px` (`#f6d8ec`/`#fdf0f8`)
- dark: default theme aesthetic (applied via `.dark` and `@media (prefers-color-scheme: dark)` on `:root:not(.light)`): `--bg-primary:#0a0a0c`; `--bg-secondary:#17151c`; `--surface-strong:#211c29`; `--border-default:#ff2fb0`; `--text-primary:#f5f2fa`; `--text-secondary:#b9aecb`; `--primary:#ff2fb0`; `--secondary:#ccff00`; `--electric:#7a2fff`; `--text-success:#ccff00`; `--border-success:#ccff00`; `--text-error:#ff5d5d`; `--border-error:#ff5d5d`; `--checkerboard` (`#1c1822`/`#0a0a0c`); pairing (both modes): `#ff2fb0` fill -> `#1a0212` text, `#ccff00` fill -> `#111a00` text
- shape: intentionally scattered radii across components for DIY look: `--radius-sm:2px`; `--radius-md:10px`; `--radius-lg:18px`; `--radius-pill:999px`; neon `box-shadow` elevation (never `filter:blur`): `--shadow-sm:0 0 6px rgba(255,47,176,0.45)`; `--shadow-md:0 0 18px rgba(255,47,176,0.5), 0 4px 14px rgba(0,0,0,0.6)`; `--shadow-lg:0 0 32px rgba(255,47,176,0.55), 0 10px 26px rgba(0,0,0,0.7)`; `--neon-text-glow:0 0 8px rgba(255,47,176,0.8), 0 0 18px rgba(255,47,176,0.4)`; `--spacing-gap:16px`; scale `--space-1:4px`..`--space-24:96px`; `--z-dropdown:1000`; `--z-modal:2000`; `--z-toast:3000`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.34,1.56,0.64,1)` (bouncy); CSS twinkle keyframe on pseudo-elements; subtle DIY hover tilt `rotate(-1deg)`..`rotate(1deg)` (max 2deg); disable tilts, sparkles, shimmer under `prefers-reduced-motion: reduce`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-base:'Comic Neue', 'Comic Sans MS', 'Chalkboard SE', 'Trebuchet MS'` (bold on buttons); `--font-display:'Permanent Marker', 'Jokerman', 'Impact'` (trailing local fallbacks explicitly allowed)
- scale: reserve `--neon-text-glow` strictly for display headings; keep body copy clean at >=4.5:1 contrast
- icons: Google Material Symbols (Rounded) only (`favorite`, `skull`, `sparkle`, `bolt`, `music_note`, `star`, `check`, `send`, `dark_mode`, `light_mode`, `auto_awesome`, `progress`, `error`); zero inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: bold Comic Neue, 2px hot-pink border, `--shadow-sm`; `.btn--primary`: `#ff2fb0` fill + `#1a0212` text + `#ccff00` border + `--shadow-md`; `.btn--secondary`; `.btn--danger` neon red; hover `rotate(-1deg) scale(1.04)` + `--shadow-md`; focus-visible `2px solid var(--secondary)` offset 3px (use `--electric` in light mode if acid-green fails contrast)
- card: `--bg-secondary`, 2px `--border-default` border, `--radius-lg`, `--shadow-md`, `--space-6` padding, `--checkerboard` top-edge strip via layered background; hover `translateY(-2px)` + glow shift + <=2deg tilt
- other: clean custom CSS + strict BEM (`.nav`, `.btn`, `.card`, `.input`, `.badge`); `.input`: 2px dashed `--electric` border, `--radius-sm`, `--surface-strong` bg, focus acid-green border + `--shadow-sm` ring; leopard print built from layered CSS `radial-gradient`s only (no image assets); FAQ via `<details>`/`<summary>` or ARIA button+region with rotating chevron/sparkle

## SECTIONS
- header: sticky `.nav`, `--font-display` wordmark + `--neon-text-glow`, anchor links (Features, How It Works, Testimonials, Pricing, FAQ), `dark_mode`/`light_mode` toggle, `.btn--primary` "Join the Scene", `--checkerboard` strip below
- hero: `.badge` pill ("est. 2006 ★ totally not a phase"); giant `--font-display` headline with `--neon-text-glow`; angsty subhead; `.btn--primary` + `.btn--secondary` CTAs; decorative `favorite`/`skull`/`sparkle` icons; `--checkerboard` strip; social-proof line
- features: 3 `.card`s per card override with Material icons (`music_note` "Profile Songs That Slap", `favorite` "Top 8 Forever", `sparkle` "Glitter Everywhere")
- how_it_works: 3 steps with `01`/`02`/`03` chips in CSS leopard-print or `--checkerboard` styling, connected by dashed `--electric` line
- testimonials: 3 quote `.card`s with `xXx` scene-kid handles, filled `star` ratings, CSS-only circular avatars (initial letter on pink with glow, no external images)
- pricing: 3 tiers: "Scene Kid" (free), "Top 8" (`.card--featured` with `--shadow-lg` + "Most Tragic" badge, distinct in both themes), "Full Emo" (premium); `check` icon feature lists + 1 `.btn` per tier
- faq: 5-6 questions with rotating chevron/sparkle icon
- cta: large neon banner card with headline, copy, newsletter `.input` form, success state ("You're in the club ★ check your inbox")
- footer: `--checkerboard` top strip; secondary link columns (Product, Community, Legal); Material Symbol social links; copyright ("made with ★ and angst")

## DO / DONT
- do: scatter radii across components; use `box-shadow` for crisp neon glow; pair `#ff2fb0` with `#1a0212` and `#ccff00` with `#111a00`; build checkerboard/leopard via CSS gradients
- dont: use `filter: blur` for neon glow; apply `--neon-text-glow` to body text; unify all component radii; use `#ffffff`, inline SVGs, local icons, slurs, or self-harm references
