# THEME: SOUNDS OF EARTH - The Golden Record
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Neumorphism, 2020s Digital era; Voyager Golden Record tribute; gold-plated copper disc, concentric grooves, warm cosmic ambience; museum artifact meets interstellar invitation
- brand: Original English copy anchored in Voyager facts (115 images, greetings in 55 languages, ~90 min music, sounds of Earth, launched 1977, interstellar space); fictional homage quotes in testimonials; light mode default on first visit with dark mode toggleable

## TOKENS
- light: `--bg-primary: #e0d4bc` (page + neumorphic base); `--bg-secondary`: lighter warm cream (max `#fefefe`, never `#ffffff`); `--text-primary: #16120c`; `--text-secondary: #8a7a5e` (darken e.g. `#6f6049` where 4.5:1 requires); `--primary: #d4b46a`; `--secondary: #1a1408`; `--neu-raised`: warm dark bottom-right shadow + light top-left highlight; `--neu-pressed`: inset dual shadow; `--border-default` (1px visible border); `--text-success`, `--text-error`, `--border-success`, `--border-error`
- dark: `--bg-primary: #0a0806`; `--bg-secondary: #16120c`; `--text-primary: #e0d4bc`; `--text-secondary`: lightened warm tone (e.g. `#a89778`, >=4.5:1); `#d4b46a` accents retained; `--neu-raised` / `--neu-pressed`: deep shadow + subtle gold-tinted highlight
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`; neumorphic interactive elements pair shadow with `1px` `--border-default`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; hover lift `translateY(-2px)`; active `scale(0.97)`; `@keyframes` for record spin (`24s linear infinite`), orbit pulse (scale + opacity), hero gradient drift/shimmer, icon hover micro-rotation; static fallback under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-heading`: `Space Grotesk` (600, 700); `--font-base`: `Inter` (400, 500, 600); Google Fonts `<link>` + preconnect
- scale: fluid `clamp()` headings and hero disc diameter
- icons: Google Material Symbols Outlined (icon font only; no inline SVGs or local icon files)

## COMPONENT OVERRIDES
- btn: primary CTAs use `linear-gradient(135deg, #d4b46a, #8a7a5e)`; neumorphic secondary buttons carry `--neu-raised` + `1px` `--border-default`; hover shifts shadow + `translateY(-2px)`; active `scale(0.97)`; `.btn--danger` distinct in both themes
- card: `--bg-secondary`, `1px` `--border-default`, `--neu-raised`; hover lifts `translateY(-2px)` + shadow shift; featured pricing card uses gold gradient border, elevated shadow, and gradient badge
- other: neumorphic inset inputs retain `1px` `--border-default` and focus ring; FAQ uses accordion panels with rotating Material Symbol chevron (no modals required)

## SECTIONS
- header: sticky; wordmark "SOUNDS OF EARTH"; nav (Features, How It Works, Testimonials, Pricing, FAQ); Material Symbol theme toggle; "Get Access" CTA; mobile hamburger menu
- hero: eyebrow "A message from Earth, launched 1977"; `<h1>`, subcopy, primary + secondary CTAs; pure-CSS Spinning Record (`border-radius: 50%`, `aspect-ratio: 1/1`, `clamp()` size, `repeating-radial-gradient` grooves, layered `radial-gradient`/`conic-gradient` `#d4b46a -> #8a7a5e -> #1a1408`, center label "SOUNDS OF EARTH", 24s spin + pulsing orbit rings, zero images/SVGs); neumorphic stats row ("115 images · 55 languages · 90 min of music · interstellar space")
- features: 3 cards ("90 Minutes of Music", "Greetings in 55 Languages", "115 Images of Earth") with Material Symbol icons and short copy
- how_it_works: 3 numbered neumorphic tiles ("01 Capture: curate the sounds of Earth", "02 Etch: press them into gold-plated copper", "03 Voyage: carry them beyond the heliosphere") linked by a gold gradient line (row -> column on mobile)
- testimonials: 3 cards with fictional homage quotes (radio astronomer, sound engineer, science educator), gold-gradient circular avatars with initials only (no images/SVGs), name, role
- pricing: 3 tiers ("Echo" free listener, "Voyager" featured with "MOST POPULAR" badge + gold gradient border, "Golden Record" premium); Material Symbol check lists; Monthly/Yearly toggle with pressed state
- faq: 4-5 accordion items (What is the Golden Record? Why gold? How long will it last? Can I listen? How far has it traveled?)
- cta: full-width neumorphic panel with gold gradient accents, `<h2>`, supporting copy, email capture form with visible confirmation state
- footer: brand + tagline; link groups (Explore: Features, Pricing, FAQ; About: Story, Contact; Legal: Privacy, Terms); Material Symbol social icons; copyright; back-to-top link

## DO / DONT
- do: default first visit to light mode (`#e0d4bc`) while keeping dark mode (`#0a0806`) toggleable; pair every neumorphic control with a `1px` border; render hero record, grooves, orbit rings, and avatars purely with CSS gradients and text
- dont: use `#ffffff` pure white (max `#fefefe`); put `#d4b46a` gold body text on light cream `#e0d4bc`; use images, inline SVGs, local icon files, or lorem ipsum
