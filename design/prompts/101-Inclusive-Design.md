# THEME: Inclusive Design
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Swiss minimalism; generous whitespace, strict grid alignment, restrained decoration, flat high-contrast surfaces, universal WCAG AAA (7:1+) accessibility
- brand: genuine English inclusive-design copy across every section (no lorem ipsum)

## TOKENS
- light: near-white `#fefefe` off-white canvas paired with near-black text; every `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success` pair must meet >= 7:1 WCAG AAA contrast
- dark: high-contrast dark surfaces paired with light text under `prefers-color-scheme:dark` and `.dark`, meeting >= 7:1 WCAG AAA contrast
- shape: Swiss flat minimalism (`--shadow-sm`, `--shadow-md` minimal); precise spacing driven by `--spacing-gap` multiples; `--radius-sm`, `--radius-md`, `--radius-lg`
- motion: wrap all animations in `@media (prefers-reduced-motion: no-preference)`; expose visible motion toggle in header/footer adding a class that disables non-essential animation; haptic `navigator.vibrate(10)` (feature-detected, silent fallback) on primary button presses and form errors

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter',sans-serif` (Google Fonts)
- scale: minimum 16px body text; single `h1` with large hierarchical `h2`/`h3` sequence for screen readers and voice navigation
- icons: Google Material Symbols/Icons only (no inline SVGs or local files); pair every state/color signal with a Material Symbol, text label, or pattern (stripes/dots/hatch)

## COMPONENT OVERRIDES
- btn: 4px focus-visible ring using CSS vars (never remove); `.btn-danger` distinct in both themes via bold border + icon + label (not hue alone); success/error feedback always pairs color with Material Symbol icon
- card: `.card` / `.pricing-card` on `--bg-secondary` with subtle borders and minimal elevation; recommended pricing tier distinguished by border weight + icon + label (never color alone)
- other: `.input-group` with associated `<label for>`, error container with `aria-live="polite"` + text + icon; `.faq-item` via `<details>/<summary>` or ARIA disclosure (`aria-expanded`, visible focus ring, CSS transitions)

## SECTIONS
- header: skip-to-content link as first focusable element; semantic `<nav>` with theme toggle (`aria-pressed`/`aria-label`) + visible motion-disable toggle; descriptive `aria-label` on all landmarks/sections for voice navigation
- hero: high-contrast Swiss layout with clear headline/subheadline and primary CTA
- features: 3 feature cards (`.card`)
- how_it_works: 3 accessible steps
- testimonials: 3 testimonial cards
- pricing: 3 `.pricing-card` tiers; recommended tier marked by border weight, icon, and label
- faq: 6+ FAQ items in accessible `.faq-item` accordion
- cta: Final CTA with accessible newsletter signup form (`.input-group`)
- footer: secondary links and motion/theme control placement

## DO / DONT
- do: enforce >= 7:1 WCAG AAA contrast in light and dark modes; pair every color cue with a Material Symbol, text label, or pattern; provide skip-to-content link, `aria-label` landmarks for voice interaction, 4px focus-visible ring, motion toggle, and haptic `navigator.vibrate(10)` fallback
- dont: never rely on color alone or red-green-only distinctions; never remove focus rings; never ship unguarded animations outside `prefers-reduced-motion`; no lorem ipsum
