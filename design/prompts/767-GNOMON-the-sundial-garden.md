# THEME: GNOMON - the sundial garden
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Minimal/zen 2020s-contemporary walled morning garden; warm earth tones, frosted-glass panels, quiet serif typography, calm light-driven CSS motifs (gnomon blade, cast shadow, hour arcs); deliberate, never busy
- brand: GNOMON - the sundial garden; conceptual sundial garden; quiet, precise light-imagery English voice (e.g. "Time, told in light."); real English copy only

## TOKENS
- light: hero/default theme (`localStorage("gnomon-theme")` -> `prefers-color-scheme` -> light); `--primary: #4a3a28` (deep umber); `--secondary: #5a4a32` (warm bronze); `--accent: #a08c6a`; `--accent-deep: #8a6e44` (focus rings, active accents); `--sand: #c9b896`; `--bg-primary: #f6eee0` (warm cream); `--bg-secondary: #fefefe` (never `#ffffff`); `--text-primary: #4a3a28`; `--text-secondary: #5a4a32`; `--text-success`: muted sage green `#3f6d50`; `--text-error`: terracotta `#a8462e`; `--border-default`: low-opacity umber/sand + `--border-error`/`--border-success`; `--glass-bg: rgba(254,254,254,0.55)`; `--glass-border: rgba(255,255,255,0.6)`
- dark: night-garden palette under `.dark` + `@media (prefers-color-scheme: dark)` derived from umber (never cold gray, navy, or pure black): `--bg-primary: #201a13`; `--bg-secondary: #2b241b`; `--text-primary: #f6eee0`; `--text-secondary: #c9b896`; borders `rgba(160,140,106,0.28)`; `--glass-bg: rgba(43,36,27,0.55)`; `--glass-border: rgba(201,184,150,0.18)`; `--text-success: #a3c293`; `--text-error: #e8917a`; focus ring `--sand` in dark mode; primary btn inverts (Light: `#4a3a28` bg / `#f6eee0` text; Dark: `#f6eee0` bg / `#4a3a28` text)
- shape: `--radius-sm: 6px`; `--radius-md: 14px`; `--radius-lg: 26px`; `--shadow-sm`, `--shadow-md` (warm-tinted, e.g. `0 12px 32px rgba(74,58,40,0.14)`); `--spacing-gap: 1.5rem`; `--glass-blur`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`
- motion: `--transition-fast: 150ms`; `--transition-normal: 320ms`; `--ease-standard: cubic-bezier(0.22, 1, 0.36, 1)`; gentle hover `translateY(-2px)` + `brightness(1.03)` + icon drift toward `--accent-deep`; 24s ambient "shadow drift" across hero gnomon motif; subtle IntersectionObserver reveal (fade/translate 16px); disabled/instant under `prefers-reduced-motion: reduce`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-display`: Cormorant Garamond (500/600 + italic); `--font-base`: Inter (400/500)
- scale: fluid `clamp()` sizing; `#a08c6a`, `#c9b896`, `#8a6e44` restricted to `>=24px` display text, icons, borders, gradients, decorative accents
- icons: Google Material Symbols (Rounded) exclusively: `light_mode`, `dark_mode`, `expand_more` (scroll cue & FAQ chevron), `wb_sunny`, `spa`, `self_improvement`, `format_quote`, `person`, `check`

## COMPONENT OVERRIDES
- btn: `.btn-primary` (inverts Light/Dark), `.btn-secondary` (glass/outline), `.btn-ghost`, `.btn-danger` (distinct in both themes); `:focus-visible` 2px `--accent-deep` ring with 2px offset (`--sand` in dark); active `scale(0.97)`; CSS spinner/animated Material Symbol loading with fixed dimensions
- card: `.card`, `.glass-panel`, `.pricing-card`; `background: var(--glass-bg); backdrop-filter: blur(var(--glass-blur)) saturate(1.15); -webkit-backdrop-filter: ...; border: 1px solid var(--glass-border); border-radius: var(--radius-lg)`; `@supports not (backdrop-filter: blur(1px))` fallback to ~0.9 opacity, no blur; focus-within highlights `--accent-deep`
- other: Tailwind CDN optional for layout/spacing + fixed component classes (`.input-group`, `.accordion-item`); modal optional; pure-CSS decorative motifs (gradients, borders, `clip-path`, pseudo-elements, transforms)

## SECTIONS
- header: sticky glass nav (`--z-dropdown`), hairline bottom border on scroll, serif "GNOMON" wordmark, anchor links (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, small primary CTA; <768px collapses to keyboard-operable menu button (`aria-expanded`, `aria-controls`)
- hero: 100vh desktop; CSS background layers: top-right warm radial sun glow, faint concentric 1px low-opacity sand "hour arc" circles, translucent `clip-path` gnomon blade casting skewed gradient shadow (24s shadow drift); centered glass panel with eyebrow ("A garden that keeps time"), single `<h1>` ("Time, told in light."), 1-line subcopy, primary "Enter the garden" + secondary anchor "See how it works", quiet `expand_more` scroll cue
- features: 3 glass cards (flex row -> column <768px, `var(--spacing-gap)` gutters): Material Symbol in soft circle (`wb_sunny`, `spa`, `self_improvement`), serif title, 2-line copy (honest solar time, design for stillness, hours you can watch pass)
- how_it_works: 3 steps with oversized serif numerals (`01` / `02` / `03`), titles ("The blade stands" / "The sun writes" / "You simply notice"), short copy, joined by thin `--border-default` connector line on desktop (stacked on mobile); subtle hover highlight
- testimonials: 3 quote cards: `format_quote` icon, italic serif quote, name + role, circular avatar with Material Symbol `person` (no external images)
- pricing: 3 tiers: Dawn (free), Meridian (recommended), Dusk (premium); monthly prices, `check` feature lists, CTA per tier; Meridian elevated: 1px `--accent` border, "Recommended" text badge, desktop `translateY(-8px)`, stronger shadow, `.btn-primary`; others `.btn-secondary`
- faq: 5-6 questions (gnomon, cloudy days, night visits, accessibility, cancellation); `<button aria-expanded aria-controls>` + `role="region"` panel animated via `grid-template-rows: 0fr -> 1fr`, `expand_more` rotating 180deg
- cta: full-bleed glass panel over warm gradient sun-glow band: serif `<h2>`, 1-line copy, primary "Begin your visit" + secondary text link
- footer: wordmark + 1-line tagline; 3 muted columns (Garden: Visit / Hours / Journal / Contact; Explore: Features / How it works / Pricing / FAQ; Legal: Privacy / Terms / Accessibility); Material Symbols social links (`aria-label`); copyright; back-to-top link (smooth scroll guarded by `prefers-reduced-motion`)

## DO / DONT
- do: restrict `#a08c6a`, `#c9b896`, `#8a6e44` to `>=24px` display text, icons, borders, gradients, decorative accents; invert primary button colors per theme; render all sun/shadow/arc motifs in pure CSS
- dont: never use `#ffffff` (use `#fefefe`); never use cold gray, navy, or pure black in dark mode; never use `#a08c6a`/`#c9b896`/`#8a6e44` for small body text; no inline SVGs, local icons, or emoji icons
