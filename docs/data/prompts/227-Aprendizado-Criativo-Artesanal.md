# THEME: Artisanal Creative Learning
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: beloved sketchbook aesthetic; warm, playful, hand-crafted, expressive, educational; Era: 2026+ Digital Inspiration; Category: Art & Illustration; keywords: art courses, creativity, learning, hand-drawn, engaging, educational, artistic, inspiring, community, expressive
- brand: online art and creativity course platform (source concept: Aprendizado Criativo Artesanal); translate all Portuguese concepts to English user-facing copy and ASCII identifiers; no real trademarks

## TOKENS
- light: `--bg-primary: #fefefe` (near-white exception over `#FFFFFF`); `--bg-secondary`: pastel-yellow wash (`#FFFACD`) for alternating sections; `--bg-card`; `--primary: #98FB98` (Mint Green); `--secondary: #E6E6FA` (Lavender); `--accent-sky: #87CEEB`; `--accent-peach: #FFDAB9`; `--accent-brown: #D2B48C`; `--accent-yellow: #FFFACD`; `--text-primary: #333333`; `--text-secondary`: darkened >= 4.5:1 (never `#A9A9A9`); `#A9A9A9` (Pencil Gray) decorative-only for sketch lines/dividers; `--text-success`, `--text-error`; `--border-default: #E0E0E0`, `--border-success`, `--border-error`; pastel-filled buttons/badges always pair with `#333`-range text
- dark: "Midnight Atelier" via `@media (prefers-color-scheme: dark)` and `.dark`; deep warm charcoal grounds (`#23252c` range, never pure black); light warm paper text (`#faf7ef` range); retained pastel accents (mint & lavender pop on dark, dark text on pastel fills); deepened borders; watercolor/canvas textures at ~40-50% opacity
- shape: irregular hand-drawn radii `--radius-sm`, `--radius-md`, `--radius-lg: 255px 15px 225px 15px / 15px 225px 15px 255px`; soft warm-tinted `--shadow-sm`, `--shadow-md`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`; verbatim non-BEM utilities: `.art-element-illustration`, `.brushstroke-border` (irregular radii + slightly uneven border colors/widths), `.canvas-texture-bg` (subtle `repeating-linear-gradient` crosshatch weave + overlapping blurred low-opacity `radial-gradient` watercolor blobs)
- motion: `--transition-fast: ~0.25s` (interactive feedback); `--transition-normal: 0.7s ease-in-out` (section reveals, large surfaces, theme swaps); `--ease-standard`; sketch hover micro-interactions (border-radius jitter keyframe, gradient `background-size` self-drawing underline, slight rotation wobble); blank-canvas IntersectionObserver section reveals (primer wash fade-in, ink-in opacity + translateY + blur-to-sharp, staggered children); `prefers-reduced-motion` degrades to opacity-only or none

## TYPOGRAPHY & ICONS
- fonts: Google Fonts mandatory: `--font-display: 'Gochi Hand'` (dominant across headings, CTAs, numerals, short expressive accents); `--font-base: 'Nunito'` (a11y body pairing overriding single-font source)
- scale: fluid sizing (`clamp()` where sensible); body >= 16px, line-height >= 1.6; single `<h1>`
- icons: Google Material Symbols (Rounded variant): `brush`, `palette`, `draw`, `water_drop`, `format_quote`, `check`, `close`, `menu`, `dark_mode`, `light_mode`, `school`, `groups`, `auto_stories`, `star`, `send`, `expand_more`, `arrow_downward`, social glyphs; pure-CSS illustrations only (no inline SVGs, local icons, or emoji)

## COMPONENT OVERRIDES
- btn: `.btn--primary` (mint fill, dark text), `.btn--secondary` (lavender fill, dark text), `.btn--ghost` (transparent, brushstroke border), `.btn--danger`; display-font label; hover plays sketch-wiggle micro-interaction; pricing CTAs demo loading -> success flow on click
- card: `--bg-card`, `.brushstroke-border`, `--shadow-sm`, `--spacing-gap`; `:focus-within` highlights border in lavender; `.card--skeleton` shimmer; empty state with Material Symbol + guidance
- other: Tailwind CSS (`@layer`/`@apply`) or custom CSS mapped to tokens; BEM everywhere except `.art-element-illustration`, `.brushstroke-border`, `.canvas-texture-bg`; `.input-group` email capture ("You're on the list!" success state); plan-details modal ("View full details") with ink-draw-in opening animation and skeleton loading state

## SECTIONS
- header: sticky flex row; translucent `.canvas-texture-bg` + backdrop blur; `brush` icon + display-font wordmark; anchors (Features, How It Works, Testimonials, Pricing, FAQ); sun/moon theme toggle; primary CTA "Start Creating"; mobile hamburger slide-down panel
- hero: 2-col flex (stacks on mobile); `.canvas-texture-bg` + soft mint/lavender/sky-blue watercolor blobs; blank-canvas reveal; left: eyebrow badge with `brush` ("Hand-crafted online art courses"), `<h1>` ("Learn art the hand-made way" direction), subheadline, primary "Start Creating" + ghost "See How It Works" (smooth-scroll), short social-proof line; right: pure-CSS `.art-element-illustration` (brush, paint palette, paint tubes, watercolor blobs)
- features: heading + intro; 3 `.card` items (Material Symbol in pastel blob, display title, body copy, focusable "Explore" link): (1) `draw` "Learn by Making" (project-based courses), (2) `groups` "Creative Community" (share work, feedback, challenges), (3) `school` "Mentor Artists" (step-by-step artist guidance)
- how_it_works: 3 steps with large hand-drawn display numerals: (1) "Pick Your Path" (`palette`), (2) "Create with Guidance" (`brush`), (3) "Share & Grow" (`auto_stories`); dashed hand-drawn connector (CSS dashed border or rotated `arrow_downward`), stacks vertically on mobile
- testimonials: 3 `.card` items; `format_quote`, 5 `star` icons (`aria-label="Rated 5 out of 5"`), quote, pure-CSS pastel circle initials avatar in display font, name + role (e.g., "Hobbyist Illustrator", "Elementary Art Teacher", "First-time Painter")
- pricing: 3 tiers with display-font names: "Sketch" (Free, ghost CTA), "Canvas" (mid price, "Most Popular" hand-drawn ribbon, visually elevated lavender wash + stronger shadow + slight scale, primary CTA), "Atelier" (premium, secondary CTA); `check` lists, realistic prices + billing microcopy, "View full details" modal trigger
- faq: 4-6 Q&As (skill levels, art supplies, cancellation, community rules, certificates); styled `<details>`/`<summary>` or ARIA accordion with rotating `expand_more` + animated height transition
- cta: full-width band with `.canvas-texture-bg` + watercolor blobs; display headline ("Your blank canvas is waiting" direction); email form + primary "Join the Workshop" + privacy microcopy
- footer: hand-drawn brushstroke top divider; brand + 1-line tagline; 3 link columns: Explore (in-page anchors), Company (About, Contact, Blog), Legal (Privacy, Terms); Material Symbol social icons; copyright

## DO / DONT
- do: preserve `.art-element-illustration`, `.brushstroke-border`, `.canvas-texture-bg` verbatim; keep Gochi Hand dominant on headings/CTAs/numerals/accents; pair `#333`-range dark text on mint/lavender fills
- dont: use `#A9A9A9` Pencil Gray for body text; use `#FFFFFF` pure white or pure black; use inline SVGs or image files for illustrations/textures/avatars; emit Portuguese copy or lorem ipsum
