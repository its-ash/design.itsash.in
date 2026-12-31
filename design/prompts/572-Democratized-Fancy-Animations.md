# THEME: Democratized Fancy Animations
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Dark Cosmic, Shader-Driven Motion; lightweight ~29 KB animation engine delivering fluid distortion, volumetric light, blob tracking, particle physics, and 3D cursor parallax at 120 fps with zero shader math
- brand: Invented English-only cosmic/developer-friendly product; pure CSS + SVG `<filter>` + minimal vanilla JS only (zero WebGL libs, zero animation frameworks, zero Tailwind/preprocessors/build step); custom CSS organized with `@layer tokens, base, layout, components, effects, utilities`

## TOKENS
- light: None (DARK-ONLY EXCEPTION: `.dark` class still exists on `<html>` as canonical hook; no light palette, no theme toggle, no `localStorage` toggle; any light fill like Luminous White button/badge pairs with `#050510` text; restrict accents failing small-text AA to large text, icons, borders, glows)
- dark: `--primary: #7B2FBE` (Shader Purple); `--secondary: #00E5FF` (Glow Cyan); `--bg-primary: #050510` (Deep Black); `--bg-secondary: #1a1a4e` (Cosmic Blue); `--text-primary: #F0F0FF` (Luminous White; only white allowed, `#ffffff` forbidden); `--text-secondary: rgba(240, 240, 255, 0.72)`; `--text-success: #00E5FF` & `--border-success: rgba(0, 229, 255, 0.6)` (Glow Cyan = success); `--text-error: #FF4081` & `--border-error: rgba(255, 64, 129, 0.6)` (Plasma Pink = error); `--border-default: rgba(240, 240, 255, 0.14)`; `--accent-pink: #FF4081` (Plasma Pink); `--accent-gold: #FFD54F` (Particle Gold); `--mx` & `--my` on `:root` updated by JS
- shape: `--radius-sm: 10px`; `--radius-md: 18px`; `--radius-lg: 28px`; `--shadow-sm: 0 4px 24px rgba(0,0,0,0.4)`; `--shadow-md: 0 8px 40px rgba(0,0,0,0.5)`; `--glow-cyan`, `--glow-purple`, `--glow-pink`; `--spacing-gap: 1.5rem`; `--z-nav: 900`; `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`
- motion: `--transition-fast: 180ms ease-out`; `--transition-normal: 600ms cubic-bezier(0.23, 1, 0.32, 1)`; `--ease-standard: cubic-bezier(0.23, 1, 0.32, 1)`; GPU-only (`transform`, `opacity`, `translate3d`, `will-change: transform` on persistent blob/parallax/particle layers only); `IntersectionObserver` `.is-visible` choreographed reveals (`transition-delay`); `prefers-reduced-motion: reduce` disables parallax, blob, particles, turbulence animation, chromatic aberration, and morphing (keep simple opacity fades); disable blob/parallax on `(pointer: coarse)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Space Grotesk` (`--font-display`) + `Inter` (`--font-base`)
- scale: Fluid `clamp()` sizing, breakpoints ~480/768/1024px; chromatic aberration hover (`text-shadow: -2px 0 var(--accent-pink), 2px 0 var(--secondary)`) on Hero H1, section headings, and button labels
- icons: Google Material Symbols Rounded (`menu`, `close`, `expand_more`, `check`, `arrow_forward`, `progress_activity`); one hidden `<svg>` containing ONLY `<filter id="fluid-distortion">` (`feTurbulence` `type="fractalNoise"`, `baseFrequency` ~0.008-0.012, `numOctaves` 2-3 + animated `<animate>` on `baseFrequency` + `feDisplacementMap` scale ~20-40)

## COMPONENT OVERRIDES
- btn: `--radius-md`; `.btn--primary` (`#F0F0FF` fill, `#050510` text); `.btn--secondary` (transparent, Glow Cyan border + text); `.btn--danger` (Plasma Pink); hover adds `--glow-cyan`/`--glow-pink`, brightness shift, chromatic aberration `text-shadow`
- card: `--bg-secondary` tones, 1px `--border-default`, `--radius-lg`, `--shadow-sm`; hover glow shift + brighter border; `.card--featured` on middle pricing tier
- other: 7 signature effects: (a) `filter: url(#fluid-distortion)` on dedicated bg layer only (never text); (b) volumetric light (`radial-gradient` layers + slow drift/rotate + `mix-blend-mode: screen`); (c) chromatic aberration hover; (d) fixed `.particles` layer with 14-18 `.particle` nodes randomized via `:nth-child` CSS rules (Gold, Cyan, Pink; upward float + opacity pulse); (e) fixed blurred radial-gradient blob (`mix-blend-mode: screen`, `pointer-events: none`) tracking `--mx`/`--my` via lerp + `requestAnimationFrame`; (f) morphing `clip-path: polygon()` transitions (equal vertex count, never clip text) + morphing Final CTA panel; (g) 3D cursor parallax layers (`translate3d(calc(var(--mx)*f), calc(var(--my)*f), 0)`, factors 0.1-0.4, max ~30px)

## SECTIONS
- header: Sticky `.nav` (`--z-nav`), Material Symbol + wordmark, anchor links, compact primary CTA, animated hamburger -> dropdown (`--z-dropdown`, `Esc` closes, `aria-expanded`), `.is-scrolled` backdrop blur
- hero: Full viewport; layered fluid-distortion, volumetric lights, particles, blob, parallax depth layers; eyebrow (`The 29 KB animation engine`), chromatic-aberration H1, subheadline, 2 CTAs (`Start building` -> `#pricing`; `See it in motion` -> `#how-it-works`), animated scroll cue
- features: 3 cards: (1) shader-grade effects without shader math, (2) 120fps ~29 KB GPU pipeline, (3) reactive by default (blob, particles, parallax); Material Symbol, title, copy
- how_it_works: 3 steps (`01`/`02`/`03`, e.g., `Drop it in` -> `Pick a preset` -> `Ship it everywhere`), animated gradient connector, staggered reveals
- testimonials: 3 quote cards with CSS gradient initial avatars (no external images), quote, name, role
- pricing: 3 tiers (`Free`, `Pro`, `Studio`); middle `.card--featured` (`Most popular` badge, glow border, slight scale, `.btn--primary`); `check` Material Symbols
- faq: 5-6 items (performance, browser support, a11y/reduced motion, framework compatibility, 29 KB contents, licensing)
- cta: Morphing `clip-path` panel with glow, headline, copy, `.input-group` email capture, loading -> success/error `aria-live` feedback
- footer: Product/Company/Resources columns, Material Symbol social icons, copyright, legal links (`"#"` allowed only for unlinked footer links), subtle glowing top border

## DO / DONT
- do: Smooth `--mx`/`--my` with lerp + `rAF` and passive listeners; guard motion via `matchMedia` (`pointer: coarse`, `prefers-reduced-motion`)
- dont: Invent a light palette or toggle; use `#ffffff`, Tailwind, WebGL/animation libs, or inline `style` for particle randomization
