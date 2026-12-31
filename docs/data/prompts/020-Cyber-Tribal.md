# THEME: Cyber-Tribal
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: futuristic, primal, visionary; Future-Primitivism; Dark Tech & Cyber; psychedelic, geometric patterns, neon, organic tech, glowing, immersive, tribal masks, neon light trails, holographic elements, pulsating rhythms
- brand: "AETHERTRIBE", fictional platform merging ancient tribal ritual and machine intelligence (audio-reactive generative visuals, shared holographic ritual spaces, sound-pulsing pattern-art tools); short ceremonial English manifesto copy

## TOKENS
- light: none (dark-only build; no light palette or theme toggle; `<meta name="color-scheme" content="dark">` and `color-scheme: dark`)
- dark: `:root` canonical defaults: `--bg-primary: #000000`, `--bg-secondary: #0e0221`, `--bg-tertiary: #1a0a3e`; brand `--primary: #00FFFF`, `--secondary: #29AB87`, `--accent-magenta: #FF00FF`, `--accent-orange: #FF4500`, `--accent-purple: #BF00FF`, `--accent-indigo: #4B0082` (surface/accent ONLY, never text on black); text `--text-primary: #00FFFF`, `--text-secondary: #d5fff5`, `--text-success: #29AB87`, `--text-error: #FF4500`; borders `--border-default: rgba(0, 255, 255, 0.45)`, `--border-glow: #00FFFF`, `--border-error: #FF4500`, `--border-success: #29AB87`; black text allowed on cyan/orange fills; no `#ffffff` bgs (`#fefefe` if ever needed)
- shape: `--radius-sm: 4px`, `--radius-md: 10px`, `--radius-lg: 18px`; `--shadow-sm: 0 0 10px rgba(0, 255, 255, 0.25)`, `--shadow-md: 0 0 24px rgba(0, 255, 255, 0.45)`, `--glow-magenta: 0 0 20px rgba(255, 0, 255, 0.55)`, `--glow-green: 0 0 16px rgba(41, 171, 135, 0.5)`; `--spacing-gap: clamp(1rem, 3vw, 1.5rem)`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`
- motion: `--transition-fast: 150ms`, `--transition-normal: 300ms`, `--ease-standard: cubic-bezier(0.22, 1, 0.36, 1)`; `@keyframes pulse-glow` (`2s infinite alternate`, staggered `animation-delay`); floating `translateZ`/`rotateX` inside `perspective: 800px`; iridescent `conic-gradient` borders with slow `hue-rotate`; `IntersectionObserver` `.is-visible` scroll reveal (visible without JS); reduced-motion freezes loops, strips transforms/parallax, <=200ms opacity fades; <=3 flashes/sec

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Orbitron', sans-serif` (500, 700, 900; substitutes unavailable 'Azonix'); `--font-base: 'Exo 2', sans-serif` (400, 600)
- scale: fluid `clamp()` sizing; uppercase letter-spaced Orbitron headings/labels
- icons: Google Material Symbols (Rounded) only (`theater_comedy`/`skull`, `graphic_eq`, `blur_on`, `auto_awesome`, `view_in_ar`, `sensors`, `tune`, `diversity_3`, `flare`, `waves`, `format_quote`, `check`, `check_circle`, `error`, `expand_more`, `menu`, `close`, `arrow_upward`, `keyboard_arrow_down`, `progress_activity`)

## COMPONENT OVERRIDES
- btn: `.btn` uppercase Orbitron; `.btn--primary` (`--primary` bg, `#000` text, `--shadow-md` hover glow); `.btn--ghost` (transparent, `1px solid --border-glow`, cyan text, 10% cyan tint hover); `.btn--danger` (Solar Orange `#FF4500`, defined even if unrendered); 2px offset cyan outline + glow ring focus; `.is-loading` rotates `progress_activity`
- card: `.card` on `--bg-secondary`, `1px solid --border-default`, `--radius-lg`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md` + `--border-glow`; `:focus-within` cyan glow
- other: clean vanilla CSS only (no Tailwind/CDN); strict BEM; pure-CSS tribal patterns (`repeating-linear-gradient` zigzag/diamond lattices, `repeating-conic-gradient` tribal suns, `radial-gradient` bead/dot fields with `background-blend-mode: overlay` over `--bg-primary`); `.field` email form (`~900ms` `.is-loading` -> `.is-success` "You're initiated. Watch the void.")

## SECTIONS
- header: fixed, `rgba(0,0,0,0.7)` + `backdrop-filter: blur()`, `--border-default` bottom border; left "AETHERTRIBE" + `theater_comedy`; anchor nav; `.btn--primary` CTA; mobile hamburger (`menu`/`close`) panel at `--z-dropdown` (`aria-expanded`/`aria-controls`, closes on link/Esc)
- hero: `min-height: 100vh`/`100svh`, centered flex col, CSS tribal geometry + radial magenta/indigo glows; center cyber mask (clip-path diamond frame, pulsing `theater_comedy`, 2 slow-rotating conic-gradient neon trails, `perspective: 800px` gentle 3D tilt); Orbitron 900 uppercase cyan H1 with `text-shadow: 0 0 10px var(--accent-magenta)`; eyebrow badge, `--text-secondary` subcopy, "Begin the Ritual" (`#pricing`) + ghost "See the Vision" (`#features`), bouncing `keyboard_arrow_down` (`aria-hidden`)
- features: 3 `.card`s with glowing cyan-ringed icon medallion (`graphic_eq`, `blur_on`, `view_in_ar`), Orbitron title, audio-reactive visuals, generative pattern engine, and shared holographic ritual spaces copy
- how_it_works: 3 steps joined by animated neon light trail (pulsing `background-position` gradient line; horizontal >=768px, vertical <768px); glowing diamond step numbers; `sensors`, `tune`, `diversity_3`; connect sound -> shape ritual -> merge with tribe
- testimonials: 3 `.card`s with `format_quote`, `--text-secondary` quote, CSS-gradient initials avatar circle, name + role (Visual Shaman, Generative Artist, Sound Alchemist)
- pricing: 3 tiers: Initiate `$0` (ghost), Shaman `$19` (featured: "Most Chosen" badge, magenta-green glow border, `translateY(-4px)` >=1024px, primary `.btn`), Elder `$49` (ghost); `check` lists
- faq: 5 `<details class="faq__item">`/`<summary>` items with 180deg rotating `expand_more`
- cta: full-bleed strongest glow, pulsing headline, `.field` email capture + microcopy
- footer: brand blurb, Product / Community / Legal columns, text/glyph social row (`alternate_email`, `forum`, `public`), "© 2025 AETHERTRIBE", smooth-scroll back-to-top (`arrow_upward`)

## DO / DONT
- do: recreate all tribal/geometric patterns in pure CSS gradients; mark decorative DOM layers `aria-hidden="true"`
- dont: build light mode or theme toggle; use `#4B0082` as text on black; reference `tribal-pattern.svg`, local/external images, inline SVGs, emoji icons, or `alert()`
