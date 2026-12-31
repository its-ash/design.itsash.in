# THEME: Ghibli-Inspired Narrative Map
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: nostalgic, whimsical, soft, anime-fantasy era; hand-painted story map with digital watercolor washes, 1-2px low-opacity outlines, character vignettes, organic connecting paths, diffuse natural light, warm ambient glow, nature-inspired
- brand: StoryTrail (turns journeys and ideas into hand-painted narrative maps); polished on-theme English copy

## TOKENS
- light: `--bg-primary: #FAF8F2` (warm paper cream, never `#ffffff`; `#fefefe` if near-white needed); `--bg-secondary: #F4EFE4`; `--primary: #212635` (deep indigo); `--secondary: #7CB342` (grass green); `--accent-sky: #4FC3F7` (decorative-only); `--accent-pink: #F48FB1` (decorative-only); `--text-primary: #2B2B2B`; `--text-secondary: #6E675C`; `--text-success: #558B2F`; `--text-error: #C62828`; `#0277BD` for text-level blue; `--border-default: rgba(43,43,43,0.14)`; `--border-success`; `--border-error`
- dark: "Moonlit Forest" gentle variant (light cream default; source spec omits dark mode): `--bg-primary: #1B2130` (derived from `#212635`, never harsh black); `--bg-secondary: #252C3F`; `--text-primary: #F5F0E4`; `--text-secondary: #BDB7A9`; `--border-default: rgba(245,240,228,0.14)`; softened watercolor washes, cool moonlit glow
- shape: `--radius-sm: 8px`; `--radius-md: 15px`; `--radius-lg: 26px`; asymmetric organic blob `border-radius` for decorative shapes; `--shadow-sm: 0 2px 8px rgba(43,43,43,0.08)`; `--shadow-md: 0 4px 15px rgba(0,0,0,0.1)`; `--spacing-gap`; `--z-dropdown`; `--z-modal`; `--z-toast`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: `Quicksand` (400-700, sans-serif) as `--font-base`; optional `Caveat` strictly for small hand-lettered map labels and signatures
- scale: fluid `clamp()` typography
- icons: Google Material Symbols Rounded only (`map`, `explore`, `forest`, `eco`, `auto_awesome`, `cloud`, `edit_note`, `favorite`, `check_circle`, `chevron_right`, sun/moon)

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`#212635` bg, cream text); `.btn--secondary` (soft outlined); `.btn--danger` distinct in light/dark; hover adds soft warm glow shadow
- card: `--bg-secondary`, `--border-default`, `--shadow-sm`, `--radius-md`; hover lifts `translateY(-2px)` with elevation shift
- other: pure-CSS watercolor artwork (`position: relative` anchors, layered translucent `radial-gradient` washes in green/sky/pink, `filter: blur()` pseudo-element blobs with asymmetric `border-radius` at low opacity, warm sun-like radial glow in hero and CTA); organic dashed narrative trail via dashed borders on curved pseudo-elements connecting Hero -> How It Works -> Final CTA

## SECTIONS
- header: sticky translucent cream with backdrop blur; "StoryTrail" wordmark + `map` icon; links (Features, How It Works, Testimonials, Pricing, FAQ); sun/moon toggle; mobile drawer (`--z-dropdown`)
- hero: full-bleed watercolor wash (sky-blue upper, grass-green meadow lower, warm sun glow, blurred pink blobs); `h1` + subheadline; `.btn--primary` "Begin Your Story" + `.btn--secondary` "See How It Works"; `Caveat` map-label accent; dashed trail start; subtle scroll cue
- features: 3 cards (wrapping flex row -> column); unique watercolor wash per card (green, blue, pink), Material icon badge (`edit_note`, `map`, `auto_awesome`), title, 2-3 lines copy, text link
- how_it_works: 3 map waypoints with numbered circles (`01`/`02`/`03`) + Material icons connected by curved dashed trail (vertical on mobile); cards offset and rotated `<=2deg` (chart your world -> paint your path -> share your story)
- testimonials: 3 "traveler's notes" cards with slight rotation; circular initial avatars framed by watercolor gradient rings; quote, name, role, optional `Caveat` signature
- pricing: 3 tiers ("Wanderer" free, "Explorer" featured, "Storyteller"); featured tier elevated with deeper shadow, pink-wash "Most Loved" badge, subtle scale; tier name, price + period, `check_circle` feature list, CTA button
- faq: 5-6 items; button + panel accordion with rotating chevron and `grid-template-rows: 0fr -> 1fr` animation
- cta: sunset watercolor wash (warm glow, pink/amber gradients); headline + supporting line; email capture with inline validation, loading state, success button state + `--z-toast` toast "Your map awaits!"
- footer: deeper cream / indigo-tinted band; wordmark + tagline; link groups (Product, Company, Support); Material-icon social buttons; copyright

## DO / DONT
- do: draw all watercolor washes, blobs, glow, and dashed trails in pure CSS with `position: relative` on decorated hosts; keep `#FAF8F2` cream light mode as default; use `scroll-margin-top` on anchor sections
- dont: use `#ffffff` pure white, hard black outlines, harsh black dark mode, `#4FC3F7`/`#F48FB1` for body text, inline SVGs, local icon files, emoji icons, or lorem ipsum
