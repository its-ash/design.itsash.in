# THEME: Micro-Sound UX
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2025-2026 multisensory, audio-visual, tactile-feedback web design; deep glowing aesthetic pairing Web Audio synth feedback with haptic ripples, equalizer bars, and oscillating sine waves
- brand: Real English marketing copy across every section; no lorem ipsum

## TOKENS
- light: fully defined; soft blue-grey `#E8E8F0`-family backgrounds (never pure `#FFFFFF`; `#fefefe` max if near-white needed), `#1A1A3E` text, WCAG-sufficient contrast pairs
- dark: primary/default theme; `--primary:#0D0D1A` (Deep Dark); `--secondary:#1A1A3E` (Night Blue); `--bg-primary:#0D0D1A`; `--bg-secondary:#1A1A3E`; `--text-primary:#E8E8F0` (Soft White); `--text-secondary` muted contrast; `--text-success:#00E676`; `--text-error:#FF5252`; `--text-attention:#FFD740`; `--accent-interaction:#4A7CFF` (Interaction Blue); `--accent-hover:#9C6AFF` (Hover Purple); `--border-default`, `--border-error`, `--border-success`
- shape: `--radius-sm`, `--radius-md:12px`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--glow-*` set for pulse-glow; `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast` (floating mute toggle at `--z-toast`)
- motion: `--transition-fast:200ms`, `--transition-normal`, `--ease-standard`; `@keyframes ripple` (`scale(0) opacity:0.6` -> `scale(4) opacity:0`), `pulse-glow`, `@keyframes shake` (`translateX(-4px)` <-> `4px`); wrap motion-heavy keyframes in `@media (prefers-reduced-motion: no-preference)` (disables shake/ripple/glow visuals while audio remains mute-gated)

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter', sans-serif` (Google Fonts)
- scale: fluid sizing across mobile-first breakpoints; zero horizontal overflow
- icons: Google Material Symbols (`volume_up`, `graphic_eq`, `check_circle`, `error`, `bolt`, `touch_app`, `waves`, `dark_mode`, `light_mode`); no inline SVG icons (exception: decorative oscillating sine-wave SVG `<path>` graphic in Hero)

## COMPONENT OVERRIDES
- btn: `.btn-primary` uses `--accent-interaction` + soft glow; hover shifts to `--accent-hover` glow + `pulse-glow`; click spawns `.ripple` concentric ring; `.btn-danger` uses `--text-error` in both themes; success/error flashes `--text-success`/`--text-error` synced with audio chime
- card: `--bg-secondary` (`#1A1A3E` dark), `--radius-md` (12px), `--shadow-sm`; hover `translateY(-2px)` + `--accent-hover` glow; `.card--skeleton` CSS shimmer; pricing "Popular" tier has elevated `--accent-interaction` border + `--text-attention` (`#FFD740`) badge
- other: floating fixed mute toggle with `pulse-glow` when active, `--z-toast`, `aria-pressed` + `aria-label` ("Mute interface sounds"/"Unmute interface sounds"), `localStorage` persistence; theme toggle with sun/moon Material Symbol, `aria-pressed`, `localStorage` + `prefers-color-scheme` fallback (default dark); `.input-group` invalid triggers `shake` + `error` icon + `--text-error`, success triggers expanding green concentric sound-wave rings + ascending tone; Web Audio API engine in `script.js` (lazy-init on first user gesture, silent fail if unavailable, gated by mute): click sine ~200Hz 80ms, throttled hover sine ~150Hz 50ms fade on primary interactives, success chime (440->660->880Hz), error beep (300->150Hz); plain CSS (`style.css`), BEM naming (`.card__title`, `.card--featured`)

## SECTIONS
- header: nav + visible theme toggle; floating mute toggle at `--z-toast`
- hero: headline, CTAs, equalizer bar animation (Hero or Features bg), concentric ripple motif, decorative oscillating sine-wave SVG `<path>`
- features: 3 cards with Material Symbols and sound/equalizer visual motifs
- how_it_works: 3 steps
- testimonials: 3 cards with names and roles
- pricing: 3 tiers with real feature lists; middle/popular tier elevated `--accent-interaction` border + `#FFD740` badge
- faq: 6+ Q&As in `<details>`/`<summary>` or ARIA button/region accordion with smooth height/opacity transition and rotating chevron
- cta: Final CTA + newsletter form with shake/wave-ring/audio feedback
- footer: secondary links (About, Privacy, Terms, Contact, Social)

## DO / DONT
- do: lazy-init Web Audio on first user gesture; pair every sound with an equivalent visual state change; default to dark `#0D0D1A` while supporting full light mode
- dont: autoplay audio before user gesture; use inline SVG icons (only Hero sine-wave `<path>` graphic allowed); use pure `#FFFFFF` in light mode; rely on audio or color alone
