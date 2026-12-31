# THEME: Nordic Aurora Borealis
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Ethereal, cold, majestic Arctic wilderness with Dark Tech & Cyber precision; glowing aurora accents, frosted glass panels, crisp geometry, Scandinavian minimalism; pure CSS effects (gradients, shadows, keyframes), no image assets or SVG files
- brand: Invented coherent Arctic-tech product (e.g. real-time aurora forecasting / Arctic data platform); all copy, variable/class/file names in English/ASCII

## TOKENS
- light: "Polar Day" frost variant (`html.light`, `localStorage` + `prefers-color-scheme` fallback); Snow `#FAFBFC` / Frost `#E8F4F8` backgrounds (never `#ffffff`; `#fefefe` if near-white needed); Arctic Blue / Deep Midnight text; `--glass-bg: rgba(250,251,252,0.65)`; darkened accent text for >=4.5:1 contrast (aurora green text `#007A4D`, cyan text `#0077B8`)
- dark: "Aurora Night" default (`:root` and `.dark`); `--primary: #00FF87` (Aurora Green); `--secondary: #7B2FBE` (Violet Sky); `--bg-primary: #050B1A` (Deep Midnight); `--bg-secondary: #0A1628` (Arctic Blue); `--text-primary: #E8F4F8` (Frost White); `--text-secondary: rgba(232,244,248,0.72)`; `--text-success: #00FF87`; `--text-error: #FF4D6D` (cold frostbite signal red; Glacier Pink `#FF6EC7` is decorative only); `--border-default: rgba(0,255,135,0.3)`; `--border-error: rgba(255,77,109,0.6)`; `--border-success: rgba(0,255,135,0.6)`; `--accent-cyan: #00D4FF`; `--accent-pink: #FF6EC7`; `--surface-snow: #FAFBFC`; `--glass-bg: rgba(10,22,40,0.55)`; `--glow-primary: 0 0 30px rgba(0,255,135,0.1)`; `--aurora-gradient: linear-gradient(180deg, #050B1A 0%, #0A1628 40%, #1A0A3E 70%, #0A1628 100%)`; `--aurora-sweep: linear-gradient(90deg, #00FF87, #00D4FF, #FF6EC7, #7B2FBE)`
- shape: `--radius-sm: 8px`; `--radius-md: 14px`; `--radius-lg: 24px`; `--shadow-sm`, `--shadow-md` (cold deep shadows); `--spacing-gap: 1.5rem`; `--z-header: 900`; `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4,0,0.2,1)`; `@keyframes aurora-wave` (`background-size: 100% 200%`, `background-position: 50% 0%->50% 100%->50% 0%`, `8s ease-in-out infinite`); star twinkle, drifting mist, shimmer text, skeleton sweeps, and entrance reveals disabled under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` + `preconnect`; `--font-base: 'Montserrat', sans-serif` (weights 300, 400, 600, 800); base body color `#E8F4F8` via `--text-primary`
- scale: fluid `clamp()` sizing; hero headline shimmer via `background-clip: text` over `--aurora-sweep` with animated `background-position`
- icons: Material Symbols only: `ac_unit`, `dark_mode`, `light_mode`, `auto_awesome`, `insights`, `travel_explore`, `rocket_launch`, `workspace_premium`, `check_circle`, `expand_more`, `close`, `menu`, `star`, `mail`, `arrow_upward`

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`#00FF87` fill, `#050B1A` text, glow), `.btn--ghost` (frosted glass, aurora border), `.btn--danger` (`#FF4D6D`, distinct in both themes); hover brightness/glow shift
- card: frosted glass (`background: var(--glass-bg)`, `backdrop-filter: blur(10px)`, `border: 1px solid var(--border-default)`, `box-shadow: var(--glow-primary)`), `--radius-md`/`--radius-lg`; hover `translateY(-2px)` + intensified glow; focus-within border brightens; `.skeleton` shimmer-sweep demo on Testimonials during brief simulated initial load; `.card--empty` CSS fallback defined
- other: pure CSS effects: star field (pseudo-element multi-dot `box-shadow` + twinkle keyframes), cold breath mist (blurred radial-gradient blobs drifting), glacier reflections (bottom sheen gradients), ice crystal texture (low-opacity repeating/conic-gradient overlays); toast (`role="status"`, `aria-live="polite"`, bottom-positioned, `--z-toast`, auto-dismiss ~4s, slide-in)

## SECTIONS
- header: sticky glass bar, aurora bottom border, wordmark, anchor nav, theme toggle (`dark_mode`/`light_mode`, `aria-pressed`, dynamic `aria-label`); mobile hamburger (`--z-dropdown`)
- hero: full-viewport flex column; layered `--aurora-gradient` wave, star field, drifting mist, glacier sheen, ice crystal texture; shimmer headline; eyebrow tag; subcopy; primary + ghost CTAs
- features: 3 equal-height glass cards, glowing icon chips, hover lift
- how_it_works: 3 numbered steps (`01`/`02`/`03`) with aurora-glow badges and gradient connector line (horizontal desktop, vertical mobile)
- testimonials: 3 glass cards; CSS initial-circle avatars (aurora/cyan/pink gradients, no images); `star` icons in `--primary`; brief initial `.skeleton` demo
- pricing: 3 tiers; monthly/annual toggle (`aria-pressed`, animated price update, `aria-live`); middle tier `.card--featured` with elevated glow, gradient border, "Most Popular" badge; `check_circle` lists; tier CTAs smooth-scroll to Final CTA
- faq: 5-6 items; `grid-template-rows: 0fr -> 1fr` animated answers, rotating `expand_more`, one-open-at-a-time
- cta: centered glass panel; email `.input-group` + `.btn--primary`; invalid -> `aria-live` error; valid -> ~1s loading -> opens confirmation modal (`--z-modal`) + toast -> form resets
- footer: brand blurb, secondary link columns, Material icon links, dynamic copyright year, smooth-scroll back-to-top button (`44px` targets, hover/focus glow)

## DO / DONT
- do: keep Aurora Night (`:root`/`.dark`) default and Polar Day (`.light`) with darkened accent text (`#007A4D`, `#0077B8`); author all atmospheric effects in CSS; use BEM (`.hero__title`, `.card--featured`, `.faq__item`, `.btn--primary`; Tailwind utilities for layout only)
- dont: never use `#FF6EC7` for errors (use `#FF4D6D`); never use `#ffffff` (`#FAFBFC` / `#E8F4F8` / `#fefefe`); no image assets, inline SVGs, emoji icons, or non-ASCII identifiers
