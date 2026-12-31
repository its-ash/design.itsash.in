# THEME: Isometric
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Art & Illustration (claude-artisan/texture, 2015-present); parallel projection only, 30deg axonometric grid backdrops, cutaway rooms/tiny cities, tiny detailed scenes, layered facet gradients, hard zero-blur extruded block shadows across nav, cards, buttons
- brand: invent 1 coherent fictional product (name, tagline, tone); original English marketing copy across all sections; no lorem ipsum or stub placeholders

## TOKENS
- light: `--color-bg: #eef1fb` (`--bg-primary`); `--color-surface: #fefefe` (`--bg-secondary`, near-white exception over `#ffffff`); `--color-surface-strong: #e2e7f9`; `--color-border: #c7d0f0` (`--border-default`); `--color-text: #1c2340` (`--text-primary`); `--color-text-muted: #5b6486` (`--text-secondary`); `--color-primary: #6d5ef5` (`--primary`); `--color-accent: #14b8a6` (`--secondary`); `--color-iso-shadow-a: #4c46c9`; `--color-iso-shadow-b: #8f89ff`; `--color-text-success: #166534`; `--color-text-error: #b91c1c`; `--color-border-success` & `--color-border-error` match text hues; `--iso-grid`: two `repeating-linear-gradient`s at 30deg & 150deg (`rgba(109,94,245,.07)` purple, `rgba(20,184,166,.07)` teal, 2px lines every 26px); `--iso-facet: linear-gradient(155deg, var(--color-surface) 0%, var(--color-surface-strong) 100%)`
- dark: mandatory (`@media (prefers-color-scheme: dark)` + `.dark` on `<html>`, class wins, applied first in `script.js`); `--color-bg: #141a33`; `--color-surface: #1c2340`; `--color-surface-strong: #26305a`; `--color-border: #3a4680`; `--color-text: #eef1fb`; `--color-text-muted: #9aa3c7`; `--color-accent: #2dd4bf`; `--color-text-success: #4ade80`; `--color-text-error: #f87171`; keep `--color-primary: #6d5ef5` on filled buttons (white label AA); use `--color-iso-shadow-b` for primary-tinted text/borders on dark; raise `--iso-grid` alphas to ~.10/.08; dark `--iso-facet` gradient; retune extrusion shadows for visibility
- shape: `--radius-sm: 6px`; `--radius-md: 10px`; `--radius-lg: 16px`; `--radius-pill: 999px`; hard zero-blur offset extrusion shadows `--shadow-sm: 0 3px 0 var(--color-iso-shadow-a)`, `--shadow-md: 6px 6px 0 ...`, `--shadow-lg: 10px 10px 0 ...`; `--space-1: 4px` to `--space-24: 96px`; `--spacing-gap: 24px`; `--z-dropdown: 1000`, `--z-modal: 1100`, `--z-toast: 1200`
- motion: `--ease-standard: cubic-bezier(0.2, 0, 0, 1)`; `--transition-fast: 150ms`; `--transition-normal: 300ms`; gentle floating animation on hero diorama; `prefers-reduced-motion: reduce` disables all transforms, floats, shimmer

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Poppins','Inter',system-ui,sans-serif`; `--font-display: 'Poppins'`; load Poppins + Inter via Google Fonts `<link>` + `preconnect`
- scale: `--text-xs: 0.75rem` to `--text-5xl: 4rem`; fluid `clamp()` headings
- icons: Google Material Symbols only (1 consistent variant: Rounded or Outlined); raw inline SVGs and local icon files forbidden everywhere including inside illustrations

## COMPONENT OVERRIDES
- btn: `--iso-facet` bg, 1px border, `--shadow-md` extrusion; hover `translate(-2px,-2px)` + `--shadow-lg`; active `translate(0,0)` + `--shadow-sm`; `.btn--primary` primary fill + white AA label; `.btn--secondary`; `.btn--danger` visually distinct in both themes; loading swaps CSS spinner or animated Material `progress` icon without resizing; success/error border + label via `--color-text-success`/`--color-text-error` + icon swap
- card: flex, `--iso-facet` fill, 1px `--color-border`, `--radius-lg`, `--shadow-md`, `--space-6` padding; hover `translateY(-2px)` + `--shadow-lg`; `:focus-within` border shifts to `--color-primary`; define `.card--skeleton` shimmer + empty state (Material icon + guidance text)
- other: custom CSS only in `style.css` using `@layer` (`tokens -> base -> components -> utilities`, no Tailwind Play CDN); `.input-group` focus ring via `color-mix`; FAQ accordion animates in pure CSS (`grid-template-rows: 0fr -> 1fr`) with 180deg chevron rotation; `scroll-margin-top` on anchored sections

## SECTIONS
- header: sticky; CSS mini iso-cube logo + wordmark; anchors (Features, How It Works, Pricing, FAQ); sun/moon Material Symbols theme toggle (`aria-pressed`, `aria-label` "Switch to dark/light mode"); primary CTA; collapses to accessible hamburger panel
- hero: on `--iso-grid`; `.badge` chip, `--font-display` `h1`, supporting copy, "Get started" primary CTA + secondary CTA to How It Works; beside it: CSS-built isometric diorama (`role="img"`, descriptive `aria-label`, cutaway city/room with extruded blocks, tiny windows/doors/details, facet gradients, gentle float)
- features: 3 `.card--feature` cards; Material Symbols icon on rotated diamond "iso top face" tile; section headers may use decorative iso-diamond markers (`aria-hidden="true"`)
- how_it_works: 3 step cards with numbered `01`-`03` diamond badges and decorative dashed 30deg connector lines
- testimonials: 3 cards; CSS circle initials avatars (no images); Material Symbols stars + `sr-only` "Rated 5 of 5"; quote, name, role
- pricing: 3 tiers; middle tier highlighted with "Most popular" `.badge` + deeper extrusion; monthly/yearly segmented toggle (`aria-pressed` buttons) updating prices with `aria-live="polite"` announcement
- faq: 5-6 accordion items (`<button aria-expanded aria-controls>` + `role="region"` panels)
- cta: full-width panel on `--iso-grid`; headline; `.input-group` email capture validating on submit with live-region errors and loading -> success button feedback
- footer: grouped columns (Product / Company / Resources); 44px `aria-label`ed social icon-only buttons; copyright line

## DO / DONT
- do: build all isometric illustrations/diorama with styled HTML elements, CSS 2D `skew`/`rotate` transforms, and gradients; use BEM (`block__element--modifier`); ship single `<script src="script.js" defer></script>`
- dont: use `perspective` or 3D-camera transforms (parallel projection only); use inline SVG, image/icon files, Tailwind CDN, `#ffffff`, inline `style="..."`, or inline `<script>`
