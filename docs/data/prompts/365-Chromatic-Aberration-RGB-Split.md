# THEME: Chromatic Aberration / RGB Split
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Glitchy, retro-tech, VHS/analog-error (2020s Retro-Tech, Dark Tech & Cyber); RGB channel separation (red/cyan and red/green/blue fringing), scanlines, noise flicker, lens distortion; **Dark mode is primary/default**, full light mode ("daylight broadcast") mandatory.
- brand: Analog-signal/broadcast/retro-tech platform; English copy using retro-tech/broadcast/analog-signal metaphors (e.g. "Your signal, in three channels").

## TOKENS
- light: daylight broadcast palette derived from same token names; phosphor-washed off-white `--bg-primary: #f2f2ec` (never `#ffffff`; near-white `#fefefe`); darkened functional text tokens (e.g. `--text-error: #c40000`) for AA contrast; reduced noise opacity / adjusted blend mode; defines `--primary`, `--secondary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`.
- dark: primary presentation; `--bg-primary: #000000`; lifted `--bg-secondary: #0d0d12`; channel tokens: `--rgb-red: #FF0000`, `--rgb-green: #00FF00`, `--rgb-blue: #0000FF`, `--rgb-cyan: #00FFFF`; effect tokens: `--scanline-color`, `--noise-opacity`, `--glitch-duration`, `--glitch-interval`, `--scanline-speed`, `--glow-rgb` (e.g. `0 0 12px rgba(0,255,0,.35)`); `#FF0000`/`#00FF00`/`#0000FF` decorative ONLY (never `#0000FF` text on black); `.dark` + `@media (prefers-color-scheme: dark)` + `localStorage` key `"theme"`.
- shape: `--radius-sm: 2px` (sharp tech feel); `--radius-md: 4px`; `--radius-lg: 8px`; `--shadow-sm`, `--shadow-md`, `--glow-rgb`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`, `--z-overlay` (fixed scanline/noise); max-width ~1200px container.
- motion: `--transition-fast: ~120ms`; `--transition-normal: ~250ms`; `--ease-standard: cubic-bezier(0.2, 0, 0.2, 1)`; CSS `steps()` glitch `@keyframes` (e.g. 6s loop with ~400ms burst of channel offsets, `clip-path` slices, 1-3px translations); animated scanline `background-position`; noise opacity flicker; `prefers-reduced-motion: reduce` disables ALL glitch, scanline, noise, flicker, hover transforms, and smooth scrolling (at most static subtle RGB text-shadow).

## TYPOGRAPHY & ICONS
- fonts: retro-tech display face (**Chakra Petch** or **Orbitron**) on `--font-display`; monospace body (**Space Mono** or **IBM Plex Mono**) on `--font-base` / `--font-mono`.
- scale: fluid `clamp()` typography.
- icons: Google Material Symbols (Outlined); glyphs: `dark_mode`, `light_mode`, `check`, `error`, `close`, `expand_more`; no inline SVG markup (CSS data-URI SVG allowed ONLY as `background-image` noise texture in `style.css`).

## COMPONENT OVERRIDES
- btn: `.btn--primary` (neon `--rgb-green` bg + black text, AA-safe both themes), `.btn--ghost` (transparent + `--border-default`), `.btn--danger` (distinct both themes); focus `outline: 2px solid var(--rgb-cyan); outline-offset: 2px`; hover intensifies RGB fringe.
- card: `.card` (`--bg-secondary`, `--border-default`, `--radius-md`, `--shadow-sm`); hover `translateY(-2px)` + `--glow-rgb` + distortion burst (intensified drop-shadows, optional `clip-path` slice or `skewX(+-1deg)` keeping copy legible).
- other: Tailwind CSS utilities for layout/spacing/type + BEM classes (`.rgb-split`, `.glitch-hover`, `.scanlines`, `.noise-overlay`); `.rgb-split` (`--text-primary` + `text-shadow: -2px 0 var(--rgb-red), 2px 0 var(--rgb-cyan)`); element split `filter: drop-shadow(2px 0 0 var(--rgb-red)) drop-shadow(-2px 0 0 var(--rgb-cyan))` on hero visual, feature icons, featured pricing card; fixed `pointer-events: none; aria-hidden="true"` `body::before` scanlines (`repeating-linear-gradient`, opacity 0.04-0.08) + noise texture overlay (`mix-blend-mode: screen` in dark); `.input-group` focus uses cyan outline ring; FAQ `<button>` accordion (`aria-expanded`, `role="region"`, rotating `expand_more`).

## SECTIONS
- header: sticky translucent backdrop-blur; `.rgb-split` text wordmark; anchor links; theme toggle; mobile menu panel (`--z-dropdown`).
- hero: full-viewport flex col; `h1` with `.rgb-split` + periodic glitch burst; `--text-secondary` subcopy; `.btn--primary` "Get Started" + `.btn--ghost` "See How It Works"; CSS-built hero visual (distorted signal panel or oversized typographic artifact with channel drop-shadows, no external images).
- features: 3 cards flex row -> col; Material Symbol icons with channel drop-shadow, `h3`, copy.
- how_it_works: 3 steps with monospace `01 / 02 / 03` markers, title + copy, flex connector rule (rotates vertical on mobile).
- testimonials: 3 cards with styled monogram initials-badge avatar (no external images), quote, name, role.
- pricing: 3 tiers; middle `.pricing-card--featured` (`--glow-rgb` border, "MOST SIGNAL" badge, slight scale, primary CTA); side tiers ghost CTAs; `check` icon feature lists.
- faq: accessible button accordion with rotating `expand_more`.
- cta: centered flex col, `.rgb-split` headline, email capture + primary submit (loading -> success/error in `aria-live`).
- footer: multi-col flex -> stacked; About, Contact, Privacy, Terms, Social links with hover glitch-underline effect (reduced-motion aware), copyright, small print.

## DO / DONT
- do: craft dark mode first then derive daylight broadcast light mode; disable all glitch/scanline/noise/flicker under `prefers-reduced-motion`; keep scanlines at 0.04-0.08 opacity.
- dont: apply animated glitching to body copy; use pure `#0000FF` as text on black; use `#ffffff`; place inline SVG markup in HTML.
