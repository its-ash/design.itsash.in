# THEME: GLYPH RAIN - composed cascade
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s contemporary cyberpunk; matrix-like cascade of falling neon-green glyphs streaming behind frosted-glass panels; glassmorphism, CSS filters, neon glow text shadows; Light mode primary, Dark mode fully supported
- brand: realistic fictional product matching concept (e.g. "GlyphRain", real-time generative typography engine turning live data streams into composed cascades of type); original English copy

## TOKENS
- light: default on first visit (explicit spec exception: start Light rather than `prefers-color-scheme`); `--primary: #7dffb0` (neon green; light fill so always pair with `#040705` dark text); `--primary-strong`: darkened green (e.g. `#0c7a44`) for light-mode interactive text/links/borders (never `#7dffb0` text on light bg); `--secondary: #fff`; `--bg-primary`: desaturated pale green tinted near-white (e.g. `#e9f2ec`, never pure white; `#fefefe` only if near-white surface required); `--bg-secondary`, `--text-primary`, `--text-secondary` in deep dark green (`#0a0f0c` family); `--glass-bg`, `--glass-border`, `--blur-strength`, `--glow`, `--rain-color`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; `color-scheme: light`
- dark: `.dark` on `<html>` (`localStorage` persisted); `--bg-primary: #040705`; `--bg-secondary: #0a0f0c`; light text tokens; `--primary: #7dffb0`; neon text-shadow glow on dark headlines; `@supports not (backdrop-filter: blur(1px))` solid fallback; `color-scheme: dark`
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`; Tailwind CSS with `@layer`/`@apply` mapped to CSS variables (zero hardcoded hex in utilities)
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; glyph rain animated purely with CSS `translateY` keyframes; `prefers-reduced-motion` pauses rain, disables lifts/parallax/transitions, and displays reveal sections immediately; `IntersectionObserver` scroll reveal class

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` cyber display font (Chakra Petch or Space Grotesk) to `--font-display`, Inter to `--font-base`, JetBrains Mono to `--font-mono` (glyph rain, code accents, step numerals)
- scale: fluid sizing; hero H1 has neon text-shadow glow in dark mode, restrained glow in light mode
- icons: Google Material Symbols (`light_mode`, `dark_mode`, `close`, hamburger, feature/step/empty-state icons); glyph-rain katakana/digits/code symbols are text content (no SVG/local icons)

## COMPONENT OVERRIDES
- btn: primary = `#7dffb0` neon-green fill + `#040705` dark text, green glow hover; ghost = `--glass-bg` + `--glass-border`; neon focus ring via CSS vars; `.btn-danger` distinct in both themes
- card: Flexbox using `--bg-secondary`/`--glass-bg`, `--glass-border`, `--blur-strength`, `--shadow-sm`; hover `translateY(-2px)` + green glow-shadow shift; shimmer skeleton (`aria-busy="true"`) + empty-state layout
- other: `.input-group` (neon focus outline, read-only "Selected plan" field inside modal); plan-selection Modal (`--z-modal`, backdrop blur-in, opacity+scale states, form with loading -> success -> auto-close); Toast (`--z-toast`, `role="status"`, auto-dismiss + close button for newsletter/form feedback); consistent BEM naming (`block__element--modifier`)

## SECTIONS
- header: fixed strong-glass header; text logo, section anchors (`scroll-margin-top`), theme toggle (`light_mode`/`dark_mode`), compact CTA scrolling to Pricing; mobile Material hamburger drawer (`--z-dropdown`, focus moved into drawer, `Esc` closes)
- hero: full-viewport; `aria-hidden="true"` glyph-rain backdrop of staggered vertical `--font-mono` columns (katakana, digits, code symbols) animated via `translateY` keyframes in low-opacity `--rain-color`, faded top/bottom via linear-gradient mask; foreground frosted-glass panel (eyebrow badge, glowing H1, subheadline, primary + glass/ghost CTAs), small stats row, scroll-cue icon
- features: 3 glass cards with Material Symbol icon, title, copy; hover lift + green glow-shadow shift
- how_it_works: 3 steps (01/02/03 in `--font-mono` glass badges) in flex row (column mobile) with Material icons and CSS-drawn horizontal/vertical guide line
- testimonials: 3 quote cards with glass-circle monogram avatars (no external images), fictional names/roles; first load renders shimmer skeletons (`aria-busy="true"`, ~600ms) then transitions to real quotes; empty-state CSS pattern defined
- pricing: 3 glass tiers (e.g. Signal / Cascade / Deluge); middle tier elevated with "Most popular" badge + primary CTA; side tiers ghost/glass CTA; CTAs open plan-selection modal
- faq: 5-6 items (`<button aria-expanded aria-controls>` + panel); CSS-only height transition (`grid-template-rows: 0fr` to `1fr`), no JS height measuring
- cta: large glass panel with headline, supporting copy, email-capture form (inline validation, `aria-live`, loading -> success + confirmation toast)
- footer: multi-column (Product / Company / Resources / Legal) with secondary links, Material Symbols social icons, copyright; legible in both modes

## DO / DONT
- do: default first visit to Light mode; pair `#7dffb0` fills with `#040705` dark text; use `--primary-strong` for light-mode green text/borders; use BEM consistently; include `@supports not (backdrop-filter)` fallback
- dont: use `#7dffb0` as text on light backgrounds, SVGs for glyph rain, JS height measuring for FAQ, `overflow-x: hidden` band-aids, or hardcoded hex in Tailwind utilities
