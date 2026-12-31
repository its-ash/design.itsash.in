# THEME: Mixed Reality / VR-AR
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Infographic-style Mixed Reality / VR-AR; 2025+ Spatial Computing era; dark mode is showcase default aesthetic; clean custom CSS only (no CSS framework); BEM naming
- brand: One coherent invented spatial collaboration/visualization platform across all English copy

## TOKENS
- light: `--bg-primary:#F1F1F9` (pale indigo tint, never pure `#ffffff`); `--bg-secondary`/`--bg-elevated:#fefefe`; darkened WCAG AA accents keeping hue family (`--primary` cyan->`#0088B8`, `--secondary` magenta->`#C400C4`, `--accent-hot-pink`->`#D4006E`); softened `--glow-*` so light surfaces do not wash out; indigo-tinted spatial grid lines (opacity <= 0.15)
- dark: Default showcase aesthetic (`.dark` + `prefers-color-scheme:dark`, `localStorage` key `mr-theme`); `--bg-primary:#1F1F2E` (Dark Indigo); `--bg-secondary:#262638`; `--bg-elevated:#2A2A40`; `--text-primary:#FFFFFF`; `--text-secondary`: muted lavender-indigo; `--primary:#00FFFF` (Cyan); `--secondary:#FF00FF` (Magenta); `--accent-green:#00FF00`; `--accent-yellow:#FFFF00`; `--accent-hot-pink:#FF0080`; `--accent-sky:#00CCFF`; `--glow-cyan`/`--glow-magenta`/`--glow-pink`: tight+wide layered rgba box-shadows; plus `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`; `--z-dropdown` (mobile nav), `--z-modal`, `--z-toast`; breakpoints ~1024px/768px/480px
- motion: `--transition-fast` (~150ms), `--transition-normal` (~300ms), `--ease-standard`; `.holo-text` animated gradient shimmer; `IntersectionObserver` scroll reveals adding `.is-visible` (opacity + `translateY` + optional slight `rotateX`, hidden only when `<html>` has `.js-enabled`); JS writes `--tilt-x`/`--tilt-y` for card tilt (disabled on touch + reduced motion); optional non-blocking WebGL/canvas particle field in `script.js` (pauses on hidden tab & reduced motion)

## TYPOGRAPHY & ICONS
- fonts: `--font-display`: `'Space Grotesk'` (headings); `--font-base`: `'Inter'` (body); optional `'Orbitron'` strictly for logo wordmark and eyebrow labels
- scale: Raw neon (`#00FFFF`, `#FF00FF`, `#00FF00`, `#FFFF00`) permitted ONLY on large display text (>= 24px or 18.66px bold), glows, borders, and icons; never small body text
- icons: Google Material Symbols (Rounded) via `<link>`; glyphs: `view_in_ar` (logo), `3d_rotation`, `layers`, `sensors`, `star` (`font-variation-settings:'FILL' 1`), `person` (optional avatar), `check`, chevron (FAQ)

## COMPONENT OVERRIDES
- btn: `.btn--primary`: cyan fill + layered neon glow; `.btn--secondary`: magenta/indigo outline; `.btn--ghost`; hover intensifies neon glow + brightness; `.btn--danger` distinct in both themes if present
- card: `.card--feature`, `.card--testimonial`, `.card--pricing`, `.card--featured`; `--bg-secondary`, 1px `--border-default`, `--radius-lg`, `--shadow-sm`; top-aligned card bodies allowed as documented flex exception; hover `translateY(-2px)` + 3D tilt (`rotateX`/`rotateY` <= 6deg inside `perspective` parent via `--tilt-x`/`--tilt-y`) + neon glow; `:focus-within` border shifts to `--primary` + glow
- other: `.holo-text` (`background-clip:text` animated cyan->magenta->sky shimmer); `.holo-border` (gradient border pseudo-element); `.holo-panel` (HUD panel with shimmer sweep + optional low-opacity `repeating-linear-gradient` scanlines); `<details class="faq__item">` with Material chevron rotating on `[open]`; `.input-group`: cyan `:focus` outline ring; optional modal (e.g., demo player)

## SECTIONS
- header: Sticky; `view_in_ar` + wordmark; anchor nav (Features, How It Works, Testimonials, Pricing, FAQ) with smooth scroll; 44x44px Material Symbols toggle (`aria-pressed`, dynamic `aria-label`: "Switch to light theme"/"Switch to dark theme"); primary CTA; mobile hamburger (`--z-dropdown`) closes on link click + `Esc`
- hero: Near-full viewport centered flex column; `perspective:1000px`; `.holo-border` eyebrow ("2025+ Spatial Computing" style); perspective `.holo-text` headline (subtle tilt only, flattened on mobile/reduced motion); subheadline; dual CTAs (primary -> `#pricing`, secondary -> `#how-it-works`); pure-CSS `.holo-panel` HUD graphic with spatial grid + floating `rotateX`/`rotateY`/`translateZ` neon data chips; optional perspective floor grid (`rotateX(60deg)` pseudo-element, masked fade); optional 3-metric stats row
- features: 3 `.card--feature` (3-col -> 1-col mobile); neon-glow icon tiles (`3d_rotation`, `layers`, `sensors`), title, 2-3 line description; 3D tilt + glow
- how_it_works: 3 steps numbered `01`/`02`/`03` with rotating neon accents (cyan / magenta / sky), title + description, connected by animated gradient beam on desktop (vertical/hidden on mobile)
- testimonials: 3 `.card--testimonial`; quote, 5 filled `star` icons, initials circle or `person` icon avatar, name + role
- pricing: 3 tiers (e.g., Explorer Free, Creator featured, Studio); featured tier has "Most Popular" badge, gradient border, neon glow, desktop `scale(1.03)`, `.btn--primary` CTA (others `.btn--secondary`), distinct in both themes; `check` icon feature lists
- faq: 4-6 `<details class="faq__item">` with MR Q&A (hardware requirements, spatial-data privacy, collaboration, billing, support)
- cta: Full-width subtle holographic gradient bg, headline, supporting line, email `.input-group` driving loading -> success ("You're on the list" + check icon) or error via simulated timeout & `aria-live`
- footer: Subtle gradient top border; small logo; 4 columns (Product, Company, Resources, Legal); `aria-label` social icon buttons; dynamic copyright year

## DO / DONT
- do: Apply CSS spatial grid overlay (`linear-gradient` 1px, ~48px spacing both axes, opacity <= 0.15) on `#1F1F2E`; clip glows/3D edges via `overflow-x:clip` on `body`; check `matchMedia('(prefers-reduced-motion:reduce)')` in JS before tilt/parallax and flatten 3D transforms in CSS
- dont: Use raw neon hexes (`#00FFFF`, `#FF00FF`, `#00FF00`, `#FFFF00`) on small body text; use pure `#ffffff` as light `--bg-primary`; load CSS frameworks, inline SVGs, local icon files, or emojis as icons
