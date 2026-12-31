# THEME: CYBERDECK // NIGHT CITY
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Dark Tech & Cyber; Cyberpunk, 2020s Contemporary; keywords: cyberdeck, terminal, cyberpunk, animated, gradient; Tailwind CSS CDN for layout + `style.css` for tokens/components/animations; BEM naming exclusively
- brand: `CYBERDECK // NIGHT CITY`; polished English cyberpunk copy

## TOKENS
- light: default presentation per source spec (full contrast required); pale green-tinted off-white `--bg-primary` (`#fefefe` only where near-white needed, never `#ffffff`); `--primary: #33ff66` (borders, glows, graphics ONLY on light surfaces); `--secondary: #2b8f4b`; green text on light uses `#1d5c33` / `#2b8f4b`; dark text `#050607`; define WCAG-safe neon red/magenta `--text-error` & `--border-error`
- dark: first-class experience via `.dark` + `prefers-color-scheme: dark` + `localStorage`; `--bg-primary: #050607`; `--bg-secondary: #1d3a24` (deep panel green); light text `#aaffcc` / near-white; `--primary: #33ff66` (glow, borders, accents); `--secondary: #2b8f4b`; `--gradient-primary`: linear `#33ff66` -> `#2b8f4b`; `--glow-primary` (green box-shadow); `--glow-text` (green text-shadow)
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`; neumorphic dual shadows per theme (dark mode deep shadows + faint green rim light)
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; CSS keyframes: terminal typing + blinking cursor, slow animated hero gradient shift, pulsing primary CTA glow, subtle hero scanline overlay, animated gradient step connector, `IntersectionObserver` scroll-reveal; gate all animations/transforms under `prefers-reduced-motion: reduce`

## TYPOGRAPHY & ICONS
- fonts: `--font-display` (`Chakra Petch` or `Orbitron`); `--font-mono` (`Share Tech Mono` or `JetBrains Mono`) for terminal/code/labels/stats/step numbers; `--font-base` (`Inter`) for body
- scale: fluid sizing with responsive breakpoints
- icons: Google Material Symbols (`terminal`, `bolt`, `shield`, `memory`, `rocket_launch`, `keyboard_arrow_down`); testimonial avatars as CSS-styled initials circles

## COMPONENT OVERRIDES
- btn: `.btn--primary` (gradient `#33ff66` -> `#2b8f4b` + green glow), `.btn--secondary` (neon outline), `.btn--ghost`, `.btn-danger`; hover brightness/glow shift; active `scale(0.97)`
- card: `--bg-secondary`, `--radius-md`, neumorphic dual shadow (+ faint green rim light in dark); hover `translateY(-2px)` + intensified green glow; `:focus-within` border highlight; shimmer skeleton + empty state classes
- other: `.input-group` "jack-in" email capture in Final CTA; `.accordion` FAQ `<button>` triggers with rotating chevron

## SECTIONS
- header: sticky; wordmark `CYBERDECK // NIGHT CITY`; anchor links to all sections; theme toggle; compact primary CTA; backdrop blur + green border-glow on scroll
- hero: full-viewport terminal-window motif (title bar with status dots, `--font-mono`); typing-animated headline (e.g. "JACK INTO NIGHT CITY"); subheadline; dual CTAs ("Initialize Deck" primary, "View Pricing" secondary); animated gradient bg + scanline overlay; flex row of terminal-readout stats
- features: 3 cards (e.g. Neural Firewall, Quantum Throughput, Ghost Protocol) with Material Symbols, hover lift + glow, `:focus-within` highlight
- how_it_works: 3 numbered steps (`01` / `02` / `03` in `--font-mono`) with icons + animated gradient connector line; row desktop, column mobile
- testimonials: 3 cards with CSS initials circles, quotes, names, cyberpunk handles
- pricing: 3 tiers (e.g. Street Rat free, Netrunner featured, Corpo enterprise); featured tier gets glowing gradient border, `MOST POPULAR` badge, elevated scale/shadow
- faq: 5-6 cyberpunk questions in ARIA accordion
- cta: full-width glowing gradient panel, bold headline, supporting copy, "jack-in" email form with `aria-live` success/error feedback
- footer: flex columns (Product, Company, Legal), Material Symbol social icons, copyright, short `--font-mono` tagline

## DO / DONT
- do: use `#1d5c33` / `#2b8f4b` for green text on light surfaces; define WCAG-safe neon red/magenta error tokens; gate scanlines, typing, glow pulses, and scroll-reveal under `prefers-reduced-motion`
- dont: never use `#33ff66` as text on light backgrounds; no inline SVGs, no local icon files, no avatar images; no pure `#ffffff` background
