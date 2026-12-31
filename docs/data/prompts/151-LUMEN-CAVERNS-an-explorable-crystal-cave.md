# THEME: LUMEN CAVERNS
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Glassmorphism, 2020s Digital; frosted translucent panels floating over layered cave-light gradient washes and blurred cyan/violet/mint orbs; light mode (default) = misty cave entrance at dawn; dark mode (mandatory) = deep near-black cavern with glowing crystals
- brand: LUMEN CAVERNS, a fictional guided explorable crystal-cave experience (bioluminescent chambers, expert-led expeditions, real-time 3D EchoMap cave mapping); all expedition, safety, and pricing copy realistic in English; fictional testimonials only

## TOKENS
- light: (`:root`, `.light`, default) `--bg-primary: #edf2f8`; `--bg-secondary: #e3eaf3`; `--bg-surface: #f6f9fc`; `--text-primary: #07090e`; `--text-secondary: #46505f`; `--primary: #151b26`; `--secondary: #6d43d8`; `--text-success: #0e7a52`; `--text-error: #b3261e`; `--border-default: rgba(21, 27, 38, 0.14)`; `--border-error: #b3261e`; `--border-success: #0e7a52`; `--glass-bg: rgba(254, 254, 254, 0.55)`; `--glass-border: rgba(21, 27, 38, 0.12)`; `--glass-highlight: rgba(255, 255, 255, 0.65)`; `--accent-cyan-text: #0b7c8c`; `--accent-violet-text: #6d43d8`; `--accent-mint-text: #0d7d59`; soft diffuse `--shadow-sm`/`--shadow-md`; never pure `#ffffff` (use `#fefefe` near-white)
- dark: (`.dark`, `@media (prefers-color-scheme: dark) { :root:not(.light) }`) `--bg-primary: #07090e`; `--bg-secondary: #0d1119`; `--bg-surface: #151b26`; `--text-primary: #edf2f8`; `--text-secondary: #9aa8ba`; `--primary: #3fd8e8`; `--secondary: #9a6cf0`; `--text-success: #57e6b0`; `--text-error: #ff8a80`; `--border-default: rgba(237, 242, 248, 0.14)`; `--border-error: #ff8a80`; `--border-success: #57e6b0`; `--glass-bg: rgba(21, 27, 38, 0.55)`; `--glass-border: rgba(237, 242, 248, 0.14)`; `--glass-highlight: rgba(255, 255, 255, 0.06)`; `--accent-cyan-text: #3fd8e8`; `--accent-violet-text: #9a6cf0`; `--accent-mint-text: #57e6b0`; deeper `--shadow-sm`/`--shadow-md` + tinted crystal glows e.g. `--glow-cyan: 0 0 24px rgba(63,216,232,0.35)`
- shape: shared `--accent-cyan: #3fd8e8`; `--accent-violet: #9a6cf0`; `--accent-mint: #57e6b0`; `--gradient-crystal: linear-gradient(135deg, #3fd8e8, #9a6cf0 55%, #57e6b0)`; `--text-on-gradient: #07090e`; `--radius-sm: 10px`; `--radius-md: 18px`; `--radius-lg: 28px`; `--spacing-gap: 1.5rem`; `--glass-blur: 18px`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `prefers-reduced-motion: reduce` disables transforms, float animations, blur motion, and smooth scroll

## TYPOGRAPHY & ICONS
- fonts: `--font-display: "Space Grotesk", sans-serif` (headings); `--font-base: "Inter", sans-serif` (body) via Google Fonts
- scale: fluid `clamp()` headings and body; subtle `text-shadow` glow on display headings in dark mode only (keep legible)
- icons: Google Material Symbols Rounded only (`diamond`, `auto_awesome`, `explore`, `map`, `alt_route`, `tour`, `edit_map`, `format_quote`, `star`, `check`, sun/moon toggle, chevron, `sync` spinner)

## COMPONENT OVERRIDES
- btn: `.btn--primary` uses `--gradient-crystal` bg + `--text-on-gradient` text; `.btn--secondary` glass (`--glass-bg`, `backdrop-filter`, `--glass-border`); `.btn--ghost` transparent bordered; `.btn--danger` visually distinct in both themes; hover shifts brightness/shadow + `--glow-*`; active `scale(0.97)`; `.is-loading` spins Material `sync` icon (or CSS border spinner); `.is-success` ~2.5s feedback e.g. check + "Confirmed"
- card: frosted glass (`--glass-bg`, `backdrop-filter: blur(var(--glass-blur))` + `-webkit-`, `--glass-border`, `--radius-lg`, `--shadow-sm`, inner top-edge `--glass-highlight`); hover `translateY(-2px)` + glow shift + `filter: saturate(1.05)`; `:focus-within` brightens border with crystal accent; variants `.card--feature`, `.card--step`, `.card--testimonial`, `.card--pricing`, `.card--pricing--featured`
- other: fixed pure-CSS ambient bg (`aria-hidden="true"`) with layered gradient wash + 3-4 blurred color orbs (`filter: blur(70px+)`) in cyan/violet/mint; theme toggle persists under `localStorage` key `"lumen-theme"` (runs first in `script.js`); FAQ accordion animates via `grid-template-rows: 0fr` to `1fr` + 180deg chevron rotation

## SECTIONS
- header: sticky glass bar; Material `diamond` + "LUMEN CAVERNS" wordmark; anchor nav (Features, How It Works, Testimonials, Pricing, FAQ); sun/moon theme toggle (`aria-pressed`, dynamic `aria-label`); mobile menu opens glass dropdown at `--z-dropdown` (closes via `Esc`, outside click, link tap)
- hero: eyebrow glass pill (`auto_awesome` + "Now booking · 2025 expedition season"); H1 with gradient-clipped accent words (using darkened `--accent-*-text` stops in light mode for AA); subheadline; dual CTAs (`.btn--primary` "Begin the Descent" -> `#pricing`, `.btn--secondary` "Explore the Caverns" -> `#features`); pure-CSS crystal visual of layered rotated gradient shards with glow; 3 mini glass stats ("12 mapped chambers", "480 m deepest gallery", "4.9 / 5 explorer rating"); animated chevron scroll cue
- features: 3 `.card--feature` with gradient glass icon tile, title, copy, "Learn more" link: "Bioluminescent Chambers" (`auto_awesome`, living crystal responding to presence), "Guided Expeditions" (`explore`, certified guides, first-timer to deep-gallery routes, max 8/group), "EchoMap Navigation" (`map`, real-time 3D cave mapping on expedition band)
- how_it_works: 3 `.card--step` with `01`/`02`/`03` badges + icons (`alt_route`, `tour`, `edit_map`): "Choose Your Route" -> "Descend with a Guide" -> "Chart Your Findings"; connecting gradient line (horizontal desktop, vertical mobile)
- testimonials: 3 `.card--testimonial` with `format_quote` icon, quote, 5 `star` icons (`aria-label="Rated 5 out of 5"`), CSS initials avatar with crystal gradient, fictional name + role
- pricing: 3 `.card--pricing` per expedition: "Wanderer" $29, "Explorer" $59 (`.card--pricing--featured`, "Most Popular" badge, gradient border + glow, `.btn--primary`), "Cartographer" $99; non-featured CTAs use `.btn--secondary`; feature lists with `check` icons; reassurance microcopy beneath grid
- faq: 5-6 interactive accordion items covering difficulty/fitness, safety measures, what to bring, accessibility, photography policy, rescheduling/refunds
- cta: full-width glass panel over intensified glow; H2 "The caverns are waiting.", supporting line, email `.input-group` + `.btn--primary` "Reserve Your Descent" (~1.2s simulated async -> `.is-success` + `aria-live` confirmation or error); microcopy "We'll email your expedition guide. No spam, just crystals."
- footer: brand block (logo + tagline), 3 link groups (Explore / Company / Support), Material social icon links with `aria-label`, dynamic copyright year, back-to-top link; `--text-secondary` links with AA hover/focus states

## DO / DONT
- do: verify WCAG AA contrast with translucent `--glass-bg` composited over actual background (raise alpha if needed); use `--accent-*-text` for colored text; craft all crystal visuals and ambient orbs in pure CSS
- dont: never use pure `#ffffff` in light mode; never use raw `--accent-*` for text; no images, inline SVGs, local icon files, emoji icons, lorem ipsum, or dead `#` links
