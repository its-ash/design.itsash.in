# THEME: Flat Design Musical Intuitivo
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Minimalism & Swiss + Flat Design; 2026+ Sound Experience; intuitive, modern, engaging, vibrant, personalized, seamless, dynamic; solid color blocks, zero gradients, zero skeuomorphism, crisp edges, strict underlying grid, typography-led hierarchy, generous whitespace, ~10% accent viewport coverage; music-reactive color accents, flat album art, fluid play/pause micro-interactions, fast seamless transitions
- brand: music streaming service (suggested name "Sonora"); original English brand copy, feature names, testimonial personas, pricing, FAQ answers; zero lorem ipsum or unrequested placeholders

## TOKENS
- dark: DEFAULT theme; `--primary: #6A0DAD` (Deep Purple; FILL with white text only, never text on dark); `--secondary: #00BFFF` (Sky Blue; accent text on dark OK; fill pairs with `#1A1A1A` text, never white); `--accent-lime: #32CD32` (fill pairs with `#1A1A1A` text, never white); `--accent-orange: #FF8C00` (sparingly); `--accent-pink: #FF00CC` (sparingly); `--bg-primary: #1A1A1A`; `--bg-secondary: #333333`; `--bg-surface: #242424`; `--text-primary: #FFFFFF`; `--text-secondary: #B3B3B3`; `--text-success: #32CD32`; `--text-error: #FF4D4D` (derived accessible error red); `--border-default: #333333`; `--border-error: #FF4D4D`; `--border-success: #32CD32`
- light: `.light` + `@media (prefers-color-scheme: light)`; `--bg-primary: #F7F5FB` (lavender-tinted, never `#ffffff`); `--bg-secondary: #EDE9F5`; `--bg-surface: #FEFEFE`; `--text-primary: #1A1A1A`; `--text-secondary: #333333`; `--border-default: #DDD6E8`
- shape: `--radius-sm: 0px` (Swiss crisp edges); `--radius-md: 4px`; `--radius-lg: 8px`; `--shadow-sm: none`; `--shadow-md: none` (explicit flat exception: elevation via solid color blocks and 1px flat separators only); `border: none` on default surfaces (borders only for focus rings, error/success states, ghost buttons, 1px separators); `--spacing-gap: 1.5rem`; `--container-max: 1200px`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`
- motion: `--transition-fast: 0.15s ease-in-out`; `--transition-normal: 0.2s ease-in-out`; `--ease-standard: ease-in-out`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: "Montserrat", sans-serif` (Google Fonts weights 400-900)
- scale: display headlines `clamp(2.5rem, 6vw, 4.5rem)` weight 800 tracking `-0.02em`; uppercase kickers `0.75rem` weight 700 tracking `0.15em` in accent color; body `1rem-1.125rem` line-height `1.6`
- icons: Google Material Symbols exclusively (`graphic_eq`, `play_arrow`, `pause`, `check`, `expand_more`, `dark_mode`, `light_mode`, `menu`); zero raw inline SVGs, local icon files, or emoji

## COMPONENT OVERRIDES
- btn: `.btn` BEM (`--primary` #6A0DAD/#FFFFFF, `--secondary` #00BFFF/#1A1A1A, `--ghost` transparent + 1px `--border-default` shifting to `--secondary` on hover, `--danger` `--text-error`/#FFFFFF); hover `filter: brightness(1.1)` or solid color swap (zero shadows); focus `outline: 2px solid var(--secondary); outline-offset: 2px`; active `scale(0.97)`; `.is-loading` CSS spinner or rotating Material Symbol
- card: `.feature-card`, `.step-card`, `.testimonial-card`, `.pricing-card` (`--featured`); `--bg-secondary` or `--bg-surface`, 1px `--border-default` separator, `--radius-md`, zero shadow; hover `translateY(-2px)` and/or border-color shift to `--secondary`; shimmer skeleton keyframe utility; empty state fallback
- other: custom CSS in `@layer` (`tokens -> base -> layout -> components -> utilities`) + BEM; reserved source-spec BEM blocks `.music-player-flat`, `.album-art-flat`, `.control-icon-simple`; FAQ animated via `grid-template-rows: 0fr -> 1fr` + 180deg `expand_more` rotation

## SECTIONS
- header: sticky; "Sonora" (Montserrat 800 + `graphic_eq`), anchors (Features, How It Works, Pricing, Testimonials, FAQ -> Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, "Get Started" CTA; mobile `menu` hamburger -> slide-down panel
- hero: two-column flex; left: uppercase kicker, oversized H1, subheadline, primary "Start Free" + ghost "Explore Features", 1-line trust statement; right: `.music-player-flat` mockup with `.album-art-flat` (CSS-composed geometric flat shapes only, zero photos), track title/artist, progress bar, transport controls (prev / `.control-icon-simple` toggling `play_arrow` <-> `pause` with `aria-pressed` and scale/opacity crossfade / next), and CSS-only 4-5 bar animated equalizer (`scaleY` keyframes cycling `--accent-pink`, `--accent-lime`, `--accent-orange`, `--secondary`, paused when track paused)
- features: 3 `.feature-card` cards (Adaptive Discovery, Music-Reactive Interface, Seamless Everywhere) with flat colored icon tile, H3, concise copy
- how_it_works: 3 `.step-card` steps with oversized Swiss numerals (`01`/`02`/`03` in `--secondary`, weight 900), title, copy
- testimonials: 3 `.testimonial-card` cards with quotes, flat colored initial avatars (zero photos), name, role
- pricing: 3 `.pricing-card` tiers: Free ($0), Premium ($9.99/mo, `--featured`: solid `--primary` fill, white text, "Most Popular" badge in `--accent-pink` or `--accent-lime` with `#1A1A1A` text, CTA in white or `#00BFFF` with dark text), Family ($14.99/mo); Material `check` lists, 1 CTA per tier
- faq: 5-6 single-open-at-a-time accordion items (free tier limits, offline mode, cancellation, devices, student plans)
- cta: full-bleed flat Deep Purple (`#6A0DAD`) block; H2, supporting copy, email-capture `.input-group` or prominent CTA button
- footer: brand + one-liner, 3-4 secondary link columns (Product, Company, Support, Legal), Material Symbol social links, dynamic copyright year

## DO / DONT
- do: default to Dark theme (`#1A1A1A`); keep accent coverage restrained (~10% viewport); include `.music-player-flat`, `.album-art-flat`, `.control-icon-simple`; disable equalizer, transforms, and color pulses under `prefers-reduced-motion`
- dont: use `#6A0DAD` as text on dark backgrounds, white text on `#00BFFF` or `#32CD32` fills, `#ffffff` as light-mode page background, photos in album art or avatars, blurred drop shadows, gradients, or emoji
