# THEME: Claymates (Claymation 3D Illustration)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: whimsical, approachable, warm, playful, youthful, encouraging; Digital Craft era; Playful & Youth category; stop-motion aesthetic, soft matte plasticine clay, surface imperfections, soft global illumination, button embellishments, speech bubbles
- brand: single coherent fictional product (suggested: "Claymates", friendly app for sculpting and animating little clay stories); playful English copy; no lorem ipsum

## TOKENS
- light: default on first visit (overrides `prefers-color-scheme`; light-first spec); `--primary:#FF8A5B` (clay orange; pairs with `#4A3B32` text, never white-on-orange); `--secondary:#FFE082` (soft yellow, surface/deco only); `--accent-grass:#AED581` (decorative only); `--bg-primary:#AEE2F6` (sky-blue, never pure white); `--bg-secondary:#FEFEFE` (cloud-white surface, never `#FFFFFF`); `--text-primary:#4A3B32` (warm brown); `--text-secondary:#6E5D51`; `--text-success:#4E7B34`; `--text-error:#C24C3C`; `--border-default:rgba(74,59,50,0.15)`; `--border-error`; `--border-success`
- dark: `.dark` + `@media (prefers-color-scheme: dark)` "Moonlit Clay" palette (reachable via toggle, `localStorage` persist); deep plum-brown `--bg-primary:#2E2533`, `--bg-secondary:#3B3040`; warm cream `--text-primary:#F6EBDD`; retained `--primary:#FF8A5B`; >=4.5:1 contrast; no neutral-gray dark mode
- shape: `--radius-sm:12px`, `--radius-md:18px`, `--radius-lg:25px` (plus irregular clay values e.g. `25px 27px 23px 28px`); `--shadow-sm:3px 3px 6px rgba(0,0,0,0.15)`, `--shadow-md:5px 5px 10px rgba(0,0,0,0.2)`; `--spacing-gap:1.5rem`; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`, optional `--z-header`
- motion: `--transition-fast:150ms`, `--transition-normal:300ms`, `--ease-standard:cubic-bezier(0.4,0,0.2,1)`, `--ease-squish:cubic-bezier(0.34,1.56,0.64,1)`; idle/deco motion (mascot bob, drifting clouds, badge wiggle) uses `steps()` for stop-motion charm; active press uses clay-squish `scale(0.94)` with `--ease-squish`; disable all decorative/stepped/squish motion under `prefers-reduced-motion` (opacity fallbacks only)

## TYPOGRAPHY & ICONS
- fonts: `'Fredoka One', cursive` (`--font-display`, headings) and `'Fredoka'` (`--font-base`, weights 400-600, body) via Google Fonts
- icons: Google Material Symbols Rounded exclusively (`star`, sun/moon toggle, check, expand_more, etc.); no inline SVGs, local icon files, or emoji-as-icons

## COMPONENT OVERRIDES
- btn: irregular `--radius-lg` (`25px 27px 23px 28px`), `--shadow-md`, inset top highlight `inset 0 2px 0 rgba(255,255,255,0.35)` for soft global illumination; active `scale(0.94)` with `--ease-squish`; `.btn--primary` (`#FF8A5B` + `#4A3B32` text), `.btn--secondary` (`#FFE082` + `#4A3B32` text), `.btn--ghost` (transparent, brown border), `.btn--danger` (warm red)
- card: `--bg-secondary`, `2px solid var(--border-default)`, `--radius-lg`, `--shadow-md`; hover `translateY(-2px)` + shadow growth; focus-within `--primary` border; `.card--skeleton` shimmer; matte clay visual language (soft radial gradients, thumbprint inset shadows, `repeating-radial-gradient` surface noise, no gloss)
- other: speech-bubble cards with pseudo-element tails; FAQ accordion via CSS `grid-template-rows:0fr -> 1fr`; Final CTA triggers toast (`role="status"`, `--z-toast`)

## SECTIONS
- header: sticky; clay-blob logo + wordmark; anchor nav (Features, How It Works, Testimonials, Pricing, FAQ); sun/moon theme toggle; CTA button; hamburger below 768px (`--z-dropdown`)
- hero: `h1`, subhead, primary + secondary CTA, CSS-only animated clay scene (sun, clouds, mascot, grass hill in `--accent-grass` built from layered CSS shapes and pseudo-elements)
- features: 3 `.card` blocks, each with Material Symbol inside a clay circle badge, title, copy
- how_it_works: 3 steps with numbered clay badges (1/2/3), one Material Symbol per step, dashed connector on desktop, stacked column on mobile
- testimonials: 3 speech-bubble cards (pseudo-element tails), clay avatar blobs with initials, name + role, 5-star Material Symbol `star` rating with `aria-label`
- pricing: 3 tiers; middle tier highlighted with "Most Popular" clay badge, elevated shadow, `--primary` border; optional monthly/yearly `aria-pressed` segmented toggle with `aria-live` price updates
- faq: 5-6 Q&As using `grid-template-rows` CSS transition + rotating chevron
- cta: headline + email form (validate on submit, inline errors, loading state, morph to success + toast)
- footer: Product / Company / Support link groups, Material Symbol social icons with `aria-label`, copyright

## DO / DONT
- do: default to light mode on first visit despite `prefers-color-scheme`; build all clay scenes and matte plasticine textures in pure CSS; use BEM + `.is-*` state classes
- dont: use `#FFFFFF` for backgrounds, white text on `#FF8A5B`, `#FFE082`/`#AED581` for body text, neutral-gray dark mode, raster images, inline SVGs, or emoji-as-icons
