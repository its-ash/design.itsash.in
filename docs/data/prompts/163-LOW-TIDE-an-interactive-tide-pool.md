# THEME: LOW TIDE - an interactive tide pool
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s contemporary glassmorphism weather/nature landing page; translucent glass panels over layered seafoam gradients; wet-sand-to-water color transitions; soft light refraction and calm, organic, rounded motion; never corporate or sharp; keywords: tidepool, lowtide, weather, nature, glass, translucent, gradient, blur
- brand: LOW TIDE; English user-facing copy; realistic coastal personas for social proof (marine biologist, surfer, coastal photographer); light-first default ("Day Tide") with toggleable/persisted dark theme ("Midnight Tide")

## TOKENS
- light: `--primary: #20323a; --on-primary: #d8e8e4; --secondary: #9ab8b4; --on-secondary: #16303a; --bg-primary: #d8e8e4; --bg-secondary: #cfe8e0; --text-primary: #20323a; --text-secondary: #4f6d67; --text-success: #23684f; --text-error: #a63d33; --border-default: rgba(32,50,58,0.15); --border-success: rgba(35,104,79,0.55); --border-error: rgba(166,61,51,0.55); --glass-bg: rgba(254,254,254,0.42); --glass-border: rgba(255,255,255,0.55); --accent-sea: #7a9a94; --accent-sage: #a8c4be`; near-white surfaces use `#fefefe`, never `#ffffff`
- dark: "Midnight Tide" under `@media (prefers-color-scheme: dark)` and `.dark`: `--bg-primary: #0e1c21; --bg-secondary: #14282e; --text-primary: #d8e8e4; --text-secondary: #a8c4be; --primary: #d8e8e4; --on-primary: #14282e; --secondary: #9ab8b4; --on-secondary: #0e1c21; --text-success: #7fd4b0; --text-error: #ff9a8c; --border-default: rgba(216,232,228,0.16); --glass-bg: rgba(20,40,46,0.5); --glass-border: rgba(154,184,180,0.28)` + deeper shadows
- shape: `--radius-sm: 10px; --radius-md: 18px; --radius-lg: 28px; --blur-sm: 8px; --blur-md: 16px; --blur-lg: 24px; --shadow-sm: 0 2px 10px rgba(32,50,58,0.08); --shadow-md: 0 14px 36px rgba(32,50,58,0.16); --spacing-gap: 1.5rem; --spacing-section: clamp(4rem,9vw,6.5rem); --z-dropdown: 40; --z-modal: 60; --z-toast: 80`; max-width ~72rem
- motion: `--transition-fast: 150ms; --transition-normal: 300ms; --ease-standard: cubic-bezier(0.4,0,0.2,1)`; animate `transform`/`opacity` only (never `backdrop-filter`); `prefers-reduced-motion` disables orb drift, cursor ripple, parallax, and bounce (keep opacity-only fades)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-display: "Fraunces", Georgia, serif`; `--font-base: "Inter", system-ui, sans-serif`
- scale: fluid `clamp()` display/body scale; `h1` in Fraunces with subtle seafoam `text-shadow` glow; consistent section heading pattern (eyebrow chip, `h2`, short intro)
- icons: Google Material Symbols (Rounded) via `<span class="material-symbols-rounded">`; signature glyphs: `waves` (brand logo), `star` (ratings), `check` (pricing features), rotating chevron (FAQ), sun/moon (theme toggle); zero inline SVG

## COMPONENT OVERRIDES
- btn: `.btn--primary`, `.btn--glass`, `.btn--danger`; `scale(0.97)` active press; `.btn--danger` visually distinct in both themes
- card: `.card` glass panel (`--glass-bg`, `backdrop-filter: blur(var(--blur-md))` + `-webkit-`, `--glass-border`, `--radius-lg`, `--shadow-sm`), hover `translateY(-2px)` + elevation shift; never nest glass inside glass
- other: fixed `aria-hidden` ambient backdrop (`#d8e8e4 -> #cfe8e0 -> #9ab8b4` + 3-5 drifting blurred gradient orbs) behind all glass panels; soft gradient "tide line" dividers between sections; all decorative waves/orbs/ripples/lines pure CSS (`border-radius`, gradients, pseudo-elements, CSS filters); `@layer` (`reset -> base -> components -> utilities`) BEM CSS

## SECTIONS
- header: sticky glass bar; `waves` icon + `LOW TIDE` Fraunces wordmark; anchor links (`Features`, `How It Works`, `Testimonials`, `Pricing`, `FAQ`) with gradient-underline hover (hidden or `--z-dropdown` disclosure on mobile); sun/moon theme toggle; small primary CTA
- hero: `min-height: 88vh` centered column; glass eyebrow chip with pulsing dot + `"Live tide data"`; Fraunces `h1` (`"Read the water like a local."`), subcopy, primary + glass secondary CTAs; Live Tide Meter glass card (`role="progressbar"` with `aria-valuenow/min/max` + visible `%` label, simulated data in `script.js` with load, populated, and empty/error fallback states); `aria-hidden` pointer ripple tracking `--mx`/`--my` radial-gradient
- features: 3 glass cards (flex-wrap row -> column); gradient icon chip + Material symbol, `h3`, 2-3 line copy (hyperlocal tide charts, layered glass-style forecasts, ecosystem/pool alerts), optional `"Learn more"` arrow link
- how_it_works: 3 steps (`01`/`02`/`03` badges, Material icon, `h3`, short copy: set shore -> watch water -> get pool-side alerts) linked by an animated gradient "tide line" (horizontal on desktop, vertical on mobile)
- testimonials: 3 glass quote cards in flex-wrap grid (no carousel); 5 `star` icons + `"Rated 5 out of 5"` text, CSS-generated quote mark, gradient circular initial avatar + name + role
- pricing: 3 tiers (`Shoreline` free, `Tide Pool` featured, `Open Ocean`); featured middle card elevated (larger padding/scale, CSS-only gradient border, `"Most Popular"` text badge); price/period, blurb, `check` feature list, CTA, billing footnote
- faq: 5-6 on-theme questions (data sources, coverage, offline use, cancellation, units); `h3 > button[aria-expanded][aria-controls]` + `role="region"` panel, rotating Material chevron, CSS height/grid transition
- cta: full-width glass panel over organic `border-radius` CSS "wave" gradient band; `h2` (`"Meet me at low tide."`), subcopy, horizontal-wrapping `.input-group` email capture form
- footer: brand block (logo, tagline, labeled social icon buttons) + 3 link columns (`Product`, `Company`, `Legal`) with gradient-underline hover; bottom bar (dynamic copyright year, microcopy, back-to-top link)

## DO / DONT
- do: keep `backdrop-filter` paired with `-webkit-backdrop-filter` over the drifting orb backdrop; pair light backgrounds with dark text and dark backgrounds with light text across both themes; pair every color state with text or an icon
- dont: no inline `<svg>` or local icon files; no pure `#ffffff`; no nested glass-in-glass panels; no using `--accent-sea` (`#7a9a94`) or `--accent-sage` (`#a8c4be`) for body text; no animating `backdrop-filter`; no placeholder/lorem text
