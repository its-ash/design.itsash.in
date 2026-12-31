# THEME: Autonomous Future Style
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2026+ Autonomous Mobility (Dark Tech & Cyber); sleek, futuristic, minimalist; deep black canvas, electric red energy, HUD-like precision, generous negative space, thin red dividers, restrained glowing accents
- brand: invent a concise, futuristic autonomous EV brand name used consistently in header, hero, footer; all user-facing copy, labels, and ARIA text in polished English; no lorem ipsum

## TOKENS
- dark: canonical default in `:root`; `--primary: #CC0000` (Electric Red: CTAs, accent lines, glow source); `--secondary: #00BFFF` (Electric Blue: sensor/data visualizations, HUD readouts, links); `--bg-primary: #000000`; `--bg-secondary: #222222` (Carbon Fiber Black); elevated surface `#333333` (Dark Gray); `--text-primary: #FFFFFF`; `--text-secondary: #C0C0C0` (Silver); muted `#CCCCCC`; `--border-default: #333333`; `--text-success`, `--text-error`, `--border-error`, `--border-success`; `--glow-red: 0 0 8px rgba(204,0,0,0.5)`; `--glow-blue`; `--inset-depth: inset 0 0 15px rgba(0,0,0,0.7)`
- light: `.light` class + header toggle (`localStorage`, `prefers-color-scheme` fallback) mandatory despite full-dark spec; near-white surfaces `#fefefe` (never `#ffffff`); dark text `#111111` / `#222222`; keep `#CC0000` primary; darken blue accent (e.g. `#0077B6`) for >= 4.5:1 contrast
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`; `border-bottom: 2px solid #CC0000` accent lines under header, section titles, feature cards; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `@keyframes autonomous-scan` (`10s linear infinite`) sweeping beam across hero vehicle; radar-pulse rings on sensor dots; CSS 3D pointer-tilt + scroll animation; `IntersectionObserver` step-line & reveal; animated HUD counters; all disabled/reduced under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` `Inter` (`--font-base`, body) + `Space Grotesk` (`--font-display`, headings) substituting source "Helvetica Neue"; no system-only stacks
- scale: fluid `clamp()` sizing; single `<h1>` with logical heading order; `#CC0000` on black restricted to large text (>= 24px, or >= 18.66px bold) and non-text UI (~3.5:1); `text-shadow: 0 0 8px rgba(204,0,0,0.5)` on display headings/key accents only
- icons: Google Material Symbols only (`directions_car`, `sensors`, `memory`, `bolt`, `battery_charging_full`, `hub`, `radar`, `check_circle`, `arrow_forward`, `person`, `menu`, `close`, `expand_more`, `dark_mode`, `light_mode`); no external images or inline SVGs

## COMPONENT OVERRIDES
- btn: `.btn--primary` (electric red, white text, hover subtle red glow); `.btn--secondary` (outline, silver border); active `scale(0.97)`; `.btn-danger` distinct in both themes
- card: `--bg-secondary`, `--inset-depth` (`inset 0 0 15px rgba(0,0,0,0.7)`), feature cards carry `border-bottom: 2px solid #CC0000`; hover `-2px` + shadow/glow shift
- other: Tailwind CSS or clean custom CSS with `@layer`/`@apply` mapped to variables; BEM throughout; CSS-only 3D low-poly vehicle scene (`perspective: 1000px`, `transform-style: preserve-3d`) reacting to pointer tilt via CSS custom properties + scroll

## SECTIONS
- header: sticky; brand wordmark; anchor nav (Features, How It Works, Testimonials, Pricing, FAQ); Material theme toggle; compact CTA; red `border-bottom` accent; mobile hamburger (`menu`)
- hero: full viewport; eyebrow chip ("AUTONOMOUS · 2026"), `<h1>` with red glow, subheadline, primary CTA ("Reserve Now") + secondary outline CTA ("Explore the Tech"); CSS 3D vehicle scene with `autonomous-scan` beam, pulsing sensor dots, 3 animated HUD readouts (LIDAR points/s, AI compute TOPS, battery % / range) as counters + thin progress bars; scroll cue
- features: 3 cards: Full Autonomy (AI driving), Electric Performance, Connected & Sustainable; Material icon, English title, 1-2 sentence copy, `2px solid #CC0000` bottom accent, hover lift + glow
- how_it_works: 3 numbered steps `01`/`02`/`03` (Perceive: 360 sensor fusion; Decide: onboard neural core; Move: fully autonomous drive); connecting progress line animating on viewport entry; scroll reveal
- testimonials: 3 cards; avatar circle with Material `person` icon (no external images), name, role, English quote, silver borders, hover elevation
- pricing: 3 tiers (e.g. Core / Prime / Fleet) with realistic USD figures; middle tier featured ("Most Popular" badge, red glow border, visually elevated); `check_circle` feature lists + CTA buttons
- faq: accessible accordion (`expand_more`), 5-6 English Q&As (autonomy level, safety, charging, data privacy, availability)
- cta: full-width glowing panel; headline, validated email-capture form, submit button loading -> `--text-success` inline confirmation with `aria-live`
- footer: secondary link groups (Product, Company, Support, Legal), Material Symbols social icons, brand + copyright

## DO / DONT
- do: default `:root` to dark mode while shipping `.light` (`#fefefe` surfaces) + header toggle; keep all visuals CSS-built (zero external images or 3D libs)
- dont: set body paragraphs in `#CC0000` red; apply red `text-shadow` to body text; skip `prefers-reduced-motion` guards on scan/tilt/counters
