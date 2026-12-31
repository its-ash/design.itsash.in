# THEME: Bold Portfolio Hero
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 creative portfolio; vibrant red-orange gradient (`#fd2601` -> `#f37e1c`), oversized uppercase Anton display type, CSS brush-masked central portrait overlapping headline, blurred screen-blended orange glow blobs, faint blurred SVG background text
- brand: realistic English creative portfolio/agency copy (no lorem ipsum); placeholders only where genuinely unspecified (portrait image, brand wordmarks)

## TOKENS
- light: `--primary:#fd2601`; `--secondary:#f37e1c`; `--white:#fefefe`; `--white-opaque:rgba(255,255,255,0.08)`; `--white-border:rgba(255,255,255,0.9)`; `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; `::selection{background:#fefefe;color:#fd2601}`; never pure `#ffffff` (use `#fefefe`)
- dark: `.dark` and/or `@media (prefers-color-scheme:dark)`; deepen red-orange gradient toward darker reds/oranges and swap text/surface tokens for AA contrast; visible toggle with `localStorage` persistence
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `prefers-reduced-motion` disables blob animations, transforms, and shimmer

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`/`@import` for `--font-display:'Anton'` (display) and `--font-base:'Inter'` (body)
- scale: hero H1 `clamp(4rem,12vw,180px)` Anton uppercase white; Tailwind CSS or clean `@layer`/`@apply` custom CSS mapped to tokens using one consistent naming convention (BEM or fixed utility set)
- icons: Google Material Symbols only; no raw inline SVGs or local icon files (sole exception: giant faint decorative hero `<svg><text>` at `opacity:0.08; filter:blur(4px)`)

## COMPONENT OVERRIDES
- btn: circular "HIRE ME" CTA with white border and transparent fill, filling white (`#fefefe`) with `#fd2601` text on hover (min 44x44px); global `.btn-danger` distinct in both themes
- card: `--bg-secondary` / `--white-opaque` surface with `--white-border` subtle border and `--shadow-sm`, adapting across Features, Pricing, Testimonials
- other: central portrait styled via CSS `-webkit-mask-image`/`mask-image` brush-stroke gradient/radial composite overlapping headline (no external mask assets required); glowing blobs 2-3 absolute elements (300-600px, `filter:blur(80px)`, `mix-blend-mode:screen`, `opacity:0.6`, `#F4791B`/`#f37e1c`) behind portrait

## SECTIONS
- header: nav with visible theme toggle (`aria-pressed`/`aria-label`)
- hero: pure CSS `linear-gradient(to bottom,#fd2601,#f37e1c)` background (no video); faint repeating brand-name SVG `<text>` (`opacity:0.08`, `blur(4px)`) behind hero content; Anton white uppercase H1; blurred orange glow blobs behind brush-masked portrait overlapping headline; circular "HIRE ME" button; bottom flex-aligned, mobile scroll-safe styled-text client/brand wordmark strip (no logo images)
- features: 3 cards matching bold gradient language
- how_it_works: 3 steps
- testimonials: testimonial cards on `--bg-secondary`/`--white-opaque`
- pricing: 3 tiers (optional modal for plan details if needed)
- faq: `<details>`/`<summary>` or ARIA accordion with rotating Material chevron
- cta: Final CTA with form/email capture and feedback
- footer: secondary links + optional newsletter

## DO / DONT
- do: enforce `align-items:center` flex default and `::selection` brand colors
- dont: use a background video in hero, raw SVG icons, pure `#ffffff`, or mixed naming conventions
