# THEME: Summer of Love (60s Psychedelic)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1960s Summer of Love counter-culture; trippy, vibrant, free-form, groovy, abstract; Art & Illustration focus where pure CSS art is a core deliverable
- brand: authentic English 60s counter-culture copy ("groovy", "far out", "turn on, tune in"); zero lorem ipsum

## TOKENS
- light: `--primary:#FF5F00` (Electric Orange); `--secondary:#FF1D8E` (Hot Pink); `--accent-lime:#C2F700`; `--accent-blue:#4700A5` (Royal Blue); `--accent-yellow:#FFD700` (Sunshine Yellow); `--accent-purple:#A020F0` (Purple Haze); `--bg-primary:#FFF3D0` (sun-washed cream, never pure white); `--bg-secondary:#fefefe`; `--text-primary:#000000`; `--text-secondary:#4700A5`; `--text-success:#2E7D00`; `--text-error:#C4004F`; `--border-default:#000000`; `--border-success:#2E7D00`; `--border-error:#C4004F`; `--gradient-liquid:linear-gradient(45deg, #FF5F00, #FF1D8E, #C2F700)`; `--groovy-text-shadow:2px 2px 0 #000000`; text over gradients/liquid layers must be `#FFFFFF` with `--groovy-text-shadow` or over a solid semi-opaque dark scrim
- dark: "Midnight Trip" (mandatory override despite source "dark: No"): `--bg-primary:#14002E` (deep purple-black); `--bg-secondary:#22084A`; `--text-primary:#fefefe`; `--text-secondary:#D9B3FF`; `--text-success:#C2F700`; `--text-error:#FF6EC7`; neon accents at full saturation; hard black offset shadows swap to neon glow shadows (e.g. `6px 6px 0 rgba(194, 247, 0, 0.35)`)
- shape: `--radius-sm:8px`; `--radius-md:18px`; `--radius-lg:36px`; organic blob radii (e.g. `58% 42% 55% 45% / 45% 55% 42% 58%`); `--shadow-sm:3px 3px 0 #000000`; `--shadow-md:6px 6px 0 #000000` (hard comic-poster offset shadows, not hairline borders); `--spacing-gap:1.5rem`; `--z-dropdown:1000`; `--z-modal:2000`; `--z-toast:3000`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.68, -0.55, 0.27, 1.55)` (groovy overshoot); `@keyframes liquid-flow` (`background-size:300% 300%`, background-position shift, `10s infinite alternate`); slow rotation keyframes for swirl blobs; `prefers-reduced-motion:reduce` freezes `liquid-flow` and swirls, disables rotation/parallax, keeps static gradient colors

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Lobster', cursive`; `--font-base:'Quicksand', sans-serif` (weights 400/500/700; or Poppins)
- scale: fluid `clamp()` sizing; `skew(3deg)`, wave, and letter-wobble apply ONLY to display headings; body copy, labels, and buttons never use Lobster and remain straight
- icons: Google Material Symbols (Rounded) only (`dark_mode`, `light_mode`, `expand_more`, check icons); all paisley (`repeating-radial-gradient`), swirls (`conic-gradient`), liquid light (`mix-blend-mode`), and blobs (organic `border-radius`) are pure CSS; no SVG or image illustration assets

## COMPONENT OVERRIDES
- btn: `var(--gradient-liquid)` fill, `border:none`, pill/blob radius, `#FFFFFF` label + `var(--groovy-text-shadow)`; hover brightness shift + `--shadow-sm` to `--shadow-md`; focus `outline:3px dashed var(--accent-lime); outline-offset:3px`; `transform:skew(3deg)` allowed on pseudo-element chrome only (hit area and label remain rectangular/unskewed)
- card: `--bg-secondary`, organic blob radius, hard offset shadow and/or `3px solid #000000` outline; hover `translateY(-2px)` + deeper shadow + optional animated gradient rim pseudo-element
- other: `filter:contrast(1.5) saturate(1.5)` restricted strictly to decorative art layers (`aria-hidden="true"`, `pointer-events:none`); optional video lightbox modal if overlay introduced

## SECTIONS
- header: fixed theme toggle (top-right or inside slim sticky header with Lobster wordmark + anchor links) at `var(--z-dropdown)`, `aria-pressed`, `aria-label` ("Switch to dark mode"/"Switch to light mode"), `dark_mode`/`light_mode` icons
- hero: full-viewport liquid light show (`var(--gradient-liquid)`, `background-size:300% 300%`, `liquid-flow` `10s infinite alternate`); 2-3 absolute swirl blobs (`conic-gradient`, `mix-blend-mode:screen`, slow rotation); paisley ring (`repeating-radial-gradient` pseudo-element); distorted Lobster `h1` (`clamp()`, `#FFFFFF` + `--groovy-text-shadow`, `skew(3deg)` or gentle wave); `--font-base` tagline on semi-opaque dark scrim; `.btn--primary` CTA + secondary text link; centered flex column with `--spacing-gap`
- features: 3 cards (3 cols desktop -> 1 col mobile); blob-shaped gradient icon badge (palette rotates orange / pink / lime-on-royal-blue) with Material Symbol; Lobster title + `--font-base` body
- how_it_works: 3 numbered steps; oversized Lobster numerals in gradient text (`background-clip:text`); dashed swirl connector on desktop (hidden mobile); flex row (icon + text) -> column `<768px`
- testimonials: 3 blob cards with alternating tilt (`rotate(-2deg)` / `rotate(2deg)`) easing to `0` on hover; CSS-gradient avatar circles with initials (no external images); italic `--font-base` quote; Lobster attribution
- pricing: 3 tiers; middle tier featured (`scale(1.05)` desktop, unscaled mobile, animated gradient border, skewed "Most Groovy" ribbon in Lobster); Lobster price with gradient text; feature list with Material check icons; `.btn--primary` featured, `.btn--secondary` others
- faq: 5-6 themed Q&As; full-row toggle min 44px; Material `expand_more` rotates 180deg on open; state via icon rotation + height change (never color alone); JS one-open-at-a-time if not native `<details>`
- cta: full-width liquid gradient band reusing `liquid-flow`; centered flex column; large Lobster headline; email capture + `.btn--primary` submit -> loading -> success ("You're on the trip, man!") / error announced via `aria-live`
- footer: deep Royal Blue / Purple Haze band in both themes; flex column: Lobster wordmark, secondary link groups (About, Support, Legal, Social), copyright, optional back-to-top link

## DO / DONT
- do: craft all psychedelic art (paisley, swirls, liquid light, blobs) in pure CSS with `aria-hidden="true"` and `pointer-events:none`; enforce contrast pairing in both themes
- dont: use SVG or raster illustration assets; use `#FFFFFF` for light page background; apply `contrast(1.5) saturate(1.5)` or `skew()` to text containers, inputs, or clickable hit areas; set body copy over animated gradients without a legibility scrim/shadow
