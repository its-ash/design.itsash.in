# THEME: Accessible & Ethical
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Inclusive, high-contrast, semantic, keyboard-friendly; WCAG AAA target (7:1+ body text, >=4.5:1 large text in both modes), 3-4px focus rings, >=44x44px touch targets
- brand: Invented coherent product (e.g., accessibility auditing / inclusive design platform); meaningful English copy; zero external images (Material Symbols, initials avatars, CSS shapes only); JS scoped strictly to theme toggle + persistence, FAQ accordion, mobile nav, and smooth anchor handling

## TOKENS
- light: `--bg-primary: #f7f6f2`; `--bg-secondary: #fefefe` (never `#ffffff`); `--text-primary: #1a1a1a`; `--text-secondary: #454545`; `--primary: #1e40af`; `--text-success: #166534`; `--text-error: #991b1b`; plus `--secondary`, `--border-default`, `--border-error`, `--border-success` (verify every pair >=7:1 body, >=4.5:1 large)
- dark: `@media (prefers-color-scheme: dark)` & `.dark`; `--bg-primary: #101216`; `--bg-secondary: #1a1e24`; `--text-primary: #f2f4f7`; `--text-secondary: #c6ccd6`; `--primary: #93c5fd`; `--text-success: #86efac`; `--text-error: #fca5a5`; plus `--secondary`, `--border-default`, `--border-error`, `--border-success` (verify >=7:1 body)
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`; mandatory a11y tokens: `--focus-ring-width: 3px`, `--focus-ring-color` (>=3:1 contrast vs page bg in both modes), `--touch-target: 44px`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `scroll-behavior: smooth` ONLY inside `@media (prefers-reduced-motion: no-preference)` with `scroll-padding-top` for sticky header; `@media (prefers-reduced-motion: reduce)` disables all transforms (including active `scale(0.97)` & hover `translateY(-2px)`), shimmer, accordion animation, and smooth scrolling; zero autoplaying or looping motion

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Atkinson Hyperlegible` (or `Lexend`) bound to `--font-base`
- scale: `--font-size-base` >= `1rem` (`16px`; `17-18px` body encouraged); body `line-height` >= `1.5`; single `<h1>`, strict `h2` -> `h3` order (no skipped levels); every `<section>` labelled with `aria-labelledby`
- icons: Google Material Symbols Outlined or Rounded; decorative icons `aria-hidden="true"`; informative icons require visible text or visually-hidden label

## COMPONENT OVERRIDES
- btn: Min 44x44px (`--touch-target`), `:focus-visible` `outline: var(--focus-ring-width) solid var(--focus-ring-color); outline-offset: 2px`; active `scale(0.97)` disabled under reduced motion; `.btn-danger` distinct in both modes
- card: `--bg-secondary`, subtle border + elevation, hover `translateY(-2px)` disabled under reduced motion
- other: Skip link (`Skip to main content` -> `#main`) first focusable DOM element, visually hidden until focused -> 3px focus ring + 7:1+ contrast; theme toggle with sun/moon Material icons, `aria-pressed`, dynamic `aria-label` (`Switch to dark mode` / `Switch to light mode`), 44x44px, 3px focus ring; inputs link errors via `aria-describedby` + `aria-live="polite"`; FAQ panels `role="region"` + `aria-labelledby` with 44x44px `<button>` triggers; modal close button 44x44px + `role="dialog"` + `aria-modal="true"`

## SECTIONS
- header: Skip link before sticky header; text logo + icon, `<nav aria-label="...">` anchor links (44px touch targets; mobile hamburger `aria-expanded` + `aria-controls`, `Esc` closes), theme toggle, primary CTA
- hero: `<h1>` value proposition, supporting paragraph, primary CTA + secondary link, decorative icon composition, no autoplaying/looping motion
- features: `<h2>` + 3 cards (flex row -> 1 col mobile), Material icon, `<h3>`, description
- how_it_works: Semantic `<ol>` with 3 steps, visible step numbers (not color-only), icon, `<h3>`, description
- testimonials: `<figure>` -> `<blockquote>` -> `<figcaption><cite>`, initials avatars, Material star icons + visually-hidden text (`Rated 5 out of 5 stars`)
- pricing: 3 tier cards; middle tier highlighted via border weight AND visible `Most Popular` badge (never color alone); `aria-hidden` check icons + text; 1 CTA per tier; optional billing toggle uses `role="switch"` + `aria-checked`
- faq: 5-6 Q&A accordion items (`<button aria-expanded aria-controls>` + `role="region" aria-labelledby`), state via `aria-expanded` + icon rotation (never color alone)
- cta: High-contrast band using `--primary` background + paired text token (>=7:1 contrast), `<h2>`, 1 primary CTA button
- footer: Secondary link groups in `<nav>` elements with distinct `aria-label`s (`Product`, `Company`, `Legal`), copyright line, 44px touch targets on all links

## DO / DONT
- do: Enforce >=7:1 body contrast in both modes and >=3:1 focus ring contrast; allow <=5-line `<head>` inline theme-bootstrap snippet solely to prevent flash of wrong theme; include `lang="en"`, meta viewport, meta description
- dont: Use `#ffffff`, external images, inline SVGs, autoplaying/looping animations, color-only state/rank/rating cues, or JS beyond theme toggle/FAQ/mobile nav/smooth anchors
