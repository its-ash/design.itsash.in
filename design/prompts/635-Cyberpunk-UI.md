# THEME: Cyberpunk UI
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Cyberpunk; dark-only, neon, terminal, HUD, sci-fi, glitch, dystopian, futuristic, matrix, tech noir
- brand: fictional dystopian net-tech product (e.g., encrypted netrunner toolkit); consistent product name and English copy across all sections; no lorem ipsum

## TOKENS
- light: none; explicit dark-only exception (no light palette, no theme toggle, no persistence; dark tokens render unconditionally even under `prefers-color-scheme: light`)
- dark: `:root` mirrored under `.dark` and `@media (prefers-color-scheme: dark)`; `--primary: #00FF00` (Matrix Green); `--secondary: #FF00FF` (Magenta); `--accent: #00FFFF` (Cyan); `--bg-primary: #0D0D0D`; `--bg-secondary: #141414` (cards); `--text-primary: #EAEAEA` (near-white must be `#fefefe`, never `#ffffff`); `--text-secondary: #A0A0A0`; `--text-success: #00FF00`; `--text-error: #FF3333`; `--border-default: #2E2E2E`; `--border-error: #FF3333`; `--border-success: #00FF00`; `--gradient-neon: linear-gradient(90deg, #00FF00, #00FFFF, #FF00FF)`
- shape: angular radii (`--radius-sm: 0`, `--radius-md: 2px`, `--radius-lg: 4px`, notches via `clip-path: polygon(...)`); `--shadow-sm: 0 0 8px rgba(0,255,0,.15)`; `--shadow-md: 0 0 24px rgba(0,255,0,.25), 0 0 48px rgba(0,255,0,.10)`; `--glow-primary: 0 0 10px rgba(0,255,0,.8), 0 0 32px rgba(0,255,0,.35)`; `--glow-secondary: 0 0 10px rgba(255,0,255,.8), 0 0 32px rgba(255,0,255,.35)`; `--glow-accent: 0 0 10px rgba(0,255,255,.8), 0 0 32px rgba(0,255,255,.35)`; `--spacing-gap: 1.5rem`; `--z-scanline: 900`; `--z-dropdown: 1000`; `--z-modal: 1100`; `--z-toast: 1200`
- motion: `--transition-fast: 150ms`; `--transition-normal: 250ms`; `--ease-standard: cubic-bezier(.4, 0, .2, 1)`; glitch skew/offset chromatic RGB-split via `::before`/`::after` (`content: attr(data-text)` + `clip-path` slices); blinking block cursor; scanline flicker; static fallback under `prefers-reduced-motion: reduce`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` with `preconnect`; `--font-base: 'Share Tech Mono', 'Courier New', monospace`; `--font-display: 'Orbitron', var(--font-base)`
- scale: fluid `clamp()` sizing; all body text in monospace base stack; `text-shadow: 0 0 10px` (layered glows allowed) on headings and accents
- icons: Google Material Symbols via `<link>` for features, steps, pricing checks, testimonial avatars, accordion chevrons, social links, drawer close; no inline `<svg>`, local icon fonts, or emoji UI icons

## COMPONENT OVERRIDES
- btn: `.btn--primary` (Matrix Green fill/border + glow), `.btn--ghost` (transparent, cyan outline), `.btn--danger` (magenta/red, distinct in dark); Final CTA submit transitions loading -> success ("ACCESS GRANTED") / error ("INVALID INPUT") via `aria-live`
- card: `--bg-secondary`, `--border-default`, angular `clip-path` notch, HUD corner brackets, `--shadow-sm`; `.card--featured`, `.card--skeleton`, `.card--empty`
- other: clean custom CSS (no Tailwind/frameworks), strict BEM + fixed utility set (`.flex-center`, `.text-glow`); fixed full-viewport scanline `::before` (`repeating-linear-gradient`, `pointer-events: none`, `--z-scanline: 900`, preserves AA contrast); `.input-group` label styled as terminal prompt; mobile off-canvas drawer with focus trap

## SECTIONS
- header: sticky; text logo (glitch-on-hover); anchor links to all sections; hamburger -> off-canvas mobile drawer
- hero: CSS-only grid backdrop (no image files); glitch headline (`data-text` chromatic split); tagline; primary + ghost CTAs; terminal window mock with typed lines, blinking cursor, prompt chars (`>`, `$`, `//`); HUD stat readouts; "SYSTEM ONLINE" status line
- features: 3 cards
- how_it_works: 3 steps numbered `01 / 02 / 03`, terminal-prompt styling, desktop connector line
- testimonials: 3+ quote cards with handles and angular avatar frames (initials or Material icon, no photos)
- pricing: 3 tiers; middle tier visually featured with badge (e.g., "MOST DEPLOYED")
- faq: semantic `<details>/<summary>` accordion, 5+ thematic Q&As
- cta: centered glitch heading + email-capture `.input-group` + primary submit button
- footer: secondary links (About, Docs, Privacy, Terms, Contact, social icons), system/build readout line, copyright

## DO / DONT
- do: permit `data-text` markup attribute for glitch pseudo-elements; include skip-to-content link and `scroll-margin-top`; ensure scanlines, glitch, and glows never drop AA contrast or block pointer/focus states
- dont: build a light palette or theme toggle; use `#ffffff` (use `#fefefe` when near-white is required); use CSS Grid for primary layout; use raw `<svg>`, local fonts, or image files for hero grid/avatars
