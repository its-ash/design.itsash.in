# THEME: SIGNAL & SILENCE - a quiet field
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Space/Cosmic, Dark Tech & Cyber, 2020s Contemporary; calm "quiet field" energy, glassmorphic translucency, slow cosmic drift, subtle twinkle.
- brand: Original English copy built around cosmic, quiet, signal/transmission metaphors; zero lorem ipsum.

## TOKENS
- light: Alternate mode via `.light` / theme toggle; use `#fefefe` (never `#ffffff`) for near-white surfaces paired with dark text tokens; preserve AA contrast across `--primary`, `--secondary`, `#DCEBFF`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`.
- dark: Default primary theme (`:root`, `.dark`, `@media (prefers-color-scheme: dark)`); deep space base `#070B1A` (`--bg-primary`); translucent glass `--bg-secondary` (`rgba(...)` + `backdrop-filter: blur(...)`); `--primary:#7FE3FF` (signal cyan); `--secondary:#FFD9A8` (warm amber); soft field tone `#DCEBFF`; cosmic radial/linear blends of `#070B1A -> #DCEBFF -> #7FE3FF`; light text tokens (`--text-primary`, `--text-secondary`).
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; calm keyframe animations (slow-drifting constellation/starfield, subtle twinkle), CSS filters, transforms, text-shadows; pause/disable motion under `prefers-reduced-motion`.

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter',sans-serif` (or `'Poppins',sans-serif`) via Google Fonts `<link>`/`@import`.
- scale: Responsive hierarchy via CSS tokens and standard breakpoints.
- icons: Google Material Symbols/Icons only.

## COMPONENT OVERRIDES
- btn: Brightness/shadow shift on hover; `.btn-danger` distinct in both themes.
- card: Signature glass/translucent surface (`background: rgba(...)` + `backdrop-filter: blur(...)`), subtle border, `--shadow-*`; hover `translateY(-2px)`/shadow shift; middle pricing tier highlighted.
- other: Cosmic radial/linear gradients (`#070B1A`, `#DCEBFF`, `#7FE3FF`), subtle text-shadows; consistent single naming convention (BEM or fixed utility set mapped to CSS vars); `.input-group` in Final CTA, FAQ contact, and footer newsletter.

## SECTIONS
- header: Brand mark, anchor nav, visible theme toggle (`aria-pressed`, `aria-label`, `localStorage`).
- hero: Headline, signal/quiet-field subcopy, dual CTAs, subtle drifting starfield/constellation backdrop.
- features: 3 glass cards with Google Material Icons and signal/field copy.
- how_it_works: 3 numbered steps; flex row collapsing to single column on mobile.
- testimonials: 3 cards with realistic English quotes.
- pricing: 3 tiers with highlighted middle tier.
- faq: Accessible expand/collapse Q&As + optional FAQ contact form.
- cta: Final CTA banner with email/contact `.input-group` and `aria-live` feedback.
- footer: Secondary links (About, Privacy, Terms, Contact), newsletter form, theme toggle.

## DO / DONT
- do: Keep dark mode as default presentation while supporting full light alternate; keep animations subtle, calm, and paused under `prefers-reduced-motion`.
- dont: Never use `#ffffff` in light mode; never use inline SVGs, local icon files, inline CSS, mixed naming conventions, or lorem ipsum.
