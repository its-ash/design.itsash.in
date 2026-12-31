# THEME: Capsule
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: modular, Y2K, pastel-pop, pill-shaped; Playful & Youth category; playful, youthful, confident English copy.
- brand: Capsule (fictional modular Y2K brand); no photographs or external images; all visuals are CSS-drawn flat capsule shapes, pastel blocks, Material Symbols, and pastel circle initial avatars.

## TOKENS
- light: `--primary: #E85D4E` (coral); `--secondary: #C4D94E` (lime); `--accent-lavender: #C5B5E0`; `--accent-sky: #8BB4F7`; `--accent-violet: #A06CE8`; `--bg-primary: #F5F5F0` (warm bone); `--bg-secondary: #fefefe` (cards, never `#ffffff`); `--text-primary: #1A1A1A`; `--text-secondary: #57574E`; `--text-on-fill: #1A1A1A`; `--text-success: #3F6E21`; `--text-error: #B3261E`; `--border-default: rgba(26,26,26,0.12)`; `--border-error: #E85D4E`; `--border-success: #C4D94E`; contrast: every pastel fill (coral, lime, lavender, sky, violet) pairs with `--text-on-fill` (`#1A1A1A`); pastel hues for text only at large display sizes, never small body text on light backgrounds.
- dark: "Pastel Night" (mandatory despite source spec saying None; mirror under `@media (prefers-color-scheme: dark)` and `.dark` on `<html>`, class takes precedence; `localStorage` persistence + pill nav toggle): `--bg-primary: #16161A`; `--bg-secondary: #22222A`; `--text-primary: #F5F5F0`; `--text-secondary: #B8B8B0`; `--text-on-fill: #1A1A1A`; brightened accents: coral `#F07A6C`, lime `#D4E86A`, lavender `#D4C6EC`, sky `#A3C4F9`, violet `#B48CF0`.
- shape: `--radius-sm: 12px`; `--radius-md: 24px`; `--radius-lg: 32px`; `--radius-pill: 999px` (signature Capsule radius for badges, buttons, chips); `--shadow-sm: 0 2px 8px rgba(26,26,26,0.06)`; `--shadow-md: 0 8px 24px rgba(26,26,26,0.12)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`.
- motion: `--transition-fast: 200ms`; `--transition-normal: 250ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; all hover transitions run 200-250ms; `prefers-reduced-motion: reduce` disables transforms and shimmer.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`: `--font-display: 'Bodoni Moda', serif` (400, 700, italic 400; hero headlines, section titles, prices, wordmark); `--font-base: 'Space Grotesk', sans-serif` (400, 500, 700; body, labels, buttons); Tailwind CSS CDN or custom CSS mapping to `:root` + BEM classes.
- scale: fluid `clamp()`; tight leading on Bodoni Moda H1 with 1 italic word for Y2K flair.
- icons: Google Material Symbols only (plus icon rotating 45deg in FAQ, check, star, social icons, theme toggle icon); no inline SVGs or local icon files.

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary` (coral fill, `--text-on-fill`), `.btn--secondary` (lime fill), `.btn--ghost` (transparent, 2px `--border-default`), `.btn--danger` (distinct in both themes); `border-radius: var(--radius-pill)`, `padding: 0.5rem 1.5rem`, `font-family: var(--font-base)`; hover brightness/shadow 200-250ms; active `scale(0.97)`.
- card: `.card` with `--bg-secondary`, 1px `--border-default`, `border-radius: var(--radius-lg)`, `--spacing-gap` padding, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md` (200-250ms); focus-within border shifts to `--primary`; every card carries >=1 `.pill-badge` (`border-radius: 999px; padding: 0.5rem 1.5rem`, pastel fill + `--text-on-fill`).
- other:
  - faq: pill-shaped `<button>` with `aria-expanded` + `aria-controls`; plus Material Symbol rotates 45deg on open; CSS-animated height.
  - modal: optional (e.g., plan details), centered flex overlay, Material Symbol close button.

## SECTIONS
- header: sticky nav; capsule wordmark in Bodoni Moda, pill nav links (smooth-scroll), pill theme toggle (`aria-pressed`, `aria-label`, Material Symbol), coral `.btn--primary` CTA; collapses to column menu <768px.
- hero: full-width on `--bg-primary` with decorative (`aria-hidden`) flat CSS capsule shapes floating in all 5 pastel hues; eyebrow `.pill-badge`; large tight-leading Bodoni Moda H1 with 1 italic word; Space Grotesk subheadline; 2 CTAs (primary + ghost).
- features: 3 cards, one per pastel accent (lime, lavender, sky); Material Symbol inside pastel circle chip, `.pill-badge` label, H3, 2-3 lines copy.
- how_it_works: 3 numbered capsule chips (01/02/03) in coral, violet, sky, connected by dashed CSS line desktop / stacked mobile; H3 + description.
- testimonials: 3 capsule cards with quote Material Symbol, quote copy, Material Symbol star rating, author row (pastel circle with initials, name, role).
- pricing: 3 tiers: Starter (lime), Pro (coral, highlighted with "Most Popular" `.pill-badge`, elevated shadow, slight scale desktop), Studio (sky); Bodoni Moda prices; check Material Symbol feature lists; ghost CTAs outer tiers, primary CTA on Pro.
- faq: 5-6 playful/youthful questions; pill button accordion with 45deg rotating plus icon.
- cta: full-bleed violet block (`#A06CE8` light / `#B48CF0` dark) with `--text-on-fill` text, Bodoni Moda headline, `.input-group` email capture + bone-white pill submit button.
- footer: wordmark + 1-line tagline, 3 secondary link columns (Product, Company, Support), Material Symbol social row, copyright line.

## DO / DONT
- do: enforce 200-250ms hover transitions; pair every pastel fill with `#1A1A1A` (`--text-on-fill`); include `.pill-badge` on every card; implement full Pastel Night dark mode + toggle.
- dont: never use photographs, external images, `#ffffff` (use `#fefefe`), inline styles, inline SVGs, or mixed naming conventions (BEM only).
