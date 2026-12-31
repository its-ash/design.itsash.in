# THEME: Alpine Bio
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Warm apothecary minimalism; full-bleed left-aligned editorial canvas; flat, unshadowed, pill-rounded controls; zero gradients
- brand: fictional brand name, product, and copy; never use "Alpine Bio", its logo, trademarks, or product names

## TOKENS
- light: `--color-parchment:#f5f5f5` (canvas); `--color-warm-cream:#f8f4e6` (warm sections/footer); `--color-paper-white:#ffffff`; `--color-mist-gray:#e9e9e9`; `--color-ink:#1e1e1f`; `--color-carbon:#000000`; `--color-sky-blue:#8ec7e2` (pill buttons only); `--color-pollen-yellow:#f7ca50` (small typographic accents only); `#fefefe` near-white where needed
- dark: define `.dark` / `@media (prefers-color-scheme: dark)` tokens and toggle for structural compliance, but default render MUST remain light; never invert apothecary warmth
- shape: radius 22px (buttons, labels, cards, pills); 3px (nav bar only); no sharp corners on user-facing controls; zero drop shadows globally; spacing scale `--spacing-4` (4px) through `--spacing-150` (150px); section gap 80px; full-bleed left-aligned body sections (~half viewport content width, no centered max-width wrapper)
- motion: `transition: var(--transition-normal)` respecting `prefers-reduced-motion`; card hover `translateY(-2px)` only (no shadow)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts substitutes bound to tokens: `--font-switzer` (Switzer or Inter/General Sans/DM Sans, weights 400/500, tracking -0.0500em) for 20px+ display/headings; `--font-geist` (Geist or Inter/Sohne) for 13-42px body; `--font-pt-mono` (PT Mono or JetBrains/IBM Plex Mono) 13px uppercase for nav/labels; `--font-system-sans-serif` 12px micro-copy
- scale: `--text-caption:12px`; `--text-body:15px`; `--text-subheading:18px`; `--text-heading-sm:22px`; `--text-heading:32px`; `--text-heading-lg:48px`; `--text-display:76px`
- icons: Google Material Symbols/Icons only; circular arrow icon always paired on right side of every pill button

## COMPONENT OVERRIDES
- btn: 22px pill radius, Sky Blue `#8ec7e2` fill, Carbon `#000000` text 13px Geist 400, 12px vertical / ~16px horizontal padding, no border/shadow, right-side circular arrow icon
- card: 22px radius, flat unshadowed, bg via `--bg-secondary`, hover `translateY(-2px)` only
- other: sticky nav bar 3px radius; photography must be full-bleed high-res product close-ups in natural warm light, no people or non-food props (descriptive alt text)

## SECTIONS
- header: sticky top nav (3px radius): logo left, PT Mono uppercase nav items center-left (fictional equivalents of INGREDIENTS dropdown, APPLICATIONS, COMPANY, INTEL), Sky Blue pill Contact Us right
- hero: full-viewport background photo, centered overlay: 76px Switzer 400 white headline, 18px Geist body, primary pill CTA below, "SCROLL DOWN" cue in Pollen Yellow `#f7ca50` at bottom
- features: 3 Application Showcase cards (full-bleed image, 22px radius, PT Mono 13px white label bottom-left); left-aligned Switzer 32-48px heading + right-aligned carousel arrows + dot indicators below
- how_it_works: 3 steps, left-aligned, editorial layout
- testimonials: cards on warm cream `#f8f4e6` or canvas `#f5f5f5` surface
- pricing: 3 tiers
- faq: accordion-style questions
- cta: left-aligned editorial block with pill button
- footer: warm cream `#f8f4e6` bg, secondary links in PT Mono/Geist, Pollen Yellow `#f7ca50` accents

## DO / DONT
- do: preserve light `#f5f5f5`/`#f8f4e6` default render; pair every pill button with right-side circular arrow; use `#8ec7e2` only on pill buttons and `#f7ca50` only on small typographic accents (breadcrumbs, scroll cues, footer highlights)
- dont: never darken default render or invert apothecary warmth; never use drop shadows or gradients; never use `#f7ca50` for button fills or large bgs; never center-constrain editorial body sections; never use sharp corners on user-facing controls
