# THEME: Vintage Lithograph / Victorian
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1800s Victorian Revival lithograph; hand-drawn ornament, ribbon banners, vignette borders, parchment grain, watercolor washes, ink stipple, scrollwork; antiquated, scholarly, art nouveau, soft diffuse daylight
- brand: single invented fictional Victorian printing atelier or artisan studio; all English copy in its voice; no lorem ipsum

## TOKENS
- light: `:root` default; `--primary: #E85D35` (Vermillion: CTA fills, ribbons, accents); `--secondary: #223A70` (Navy: links, featured pricing, focus rings); `--bg-primary: #F0E3CE` (Aged Parchment); `--bg-secondary: #E9DABF` (Deeper Parchment: cards, panels, header); `--text-primary: #0D0D15` (Ink Black); `--text-secondary: #4A4A4A` (Charcoal); `--text-success: #4F6B45` (Botanical Green); `--text-error: #8E2B2B` (Oxblood, distinct from Vermillion); `--border-default: #8B7355` (Warm Brown); `--border-success: #4F6B45`; `--border-error: #8E2B2B`; supplementary: `--accent-tan: #D4A574`, `--accent-brown: #8B7355` (washes, highlights, stipple); near-white `#fefefe` max if needed, never `#ffffff`; Vermillion fills require Ink Black text; Vermillion as text only at large display sizes (darken to `#C7481F` for small accents)
- dark: `.dark` + `@media (prefers-color-scheme: dark)` fallback; `--bg-primary: #14110B` (deep sepia ink, never pure black); `--bg-secondary: #1F1A12`; `--text-primary: #F0E3CE`; `--text-secondary: #C9B694`; `--primary: #F0703F`; `--secondary: #8FA6D9`; `--text-success: #8FB573`; `--text-error: #E08A76`; `--border-default: #9A8464`; `--border-success`/`--border-error` match text tokens; retune textures: reduce grain opacity, soften washes, deepen vignette, lighten stipple flecks
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px` (sharp Victorian corners; radii for pills/badges only); `--shadow-sm: 0 1px 4px rgba(13,13,21,0.10)`; `--shadow-md: 0 8px 24px rgba(13,13,21,0.16)`; `--spacing-gap: 1.5rem`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.25, 0.8, 0.25, 1)`; scroll reveals via IntersectionObserver (fade/rise + ribbon unfurl; visible by default without JS); disable scroll reveals, scroll-cue bob, spinner rotation, parallax under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` + preconnect; `--font-display: 'Playfair Display'` (headings, prices); `--font-base: 'Cormorant Garamond'` (all body text); `--font-script: 'Great Vibes'` (eyebrows, signatures, drop caps)
- scale: fluid `clamp()` sizing; display font letter-spaced small caps on buttons
- icons: Google Material Symbols (Rounded), ink-colored; glyphs: `history_edu`, `auto_stories`, `draw`, `workspace_premium`, `mail`, `check`, `expand_more`, `close`, `south`, `light_mode`, `dark_mode`; SVG exception: ornamental scrollwork/flourish decorations allowed ONLY as data-URI SVGs inside `style.css` (`background-image`/`border-image`), never inline `<svg>` in HTML

## COMPONENT OVERRIDES
- btn: display font, letter-spaced small caps; double `box-shadow` focus ring in `--secondary`; `.btn--primary`, `.btn--secondary`, `.btn--outline`, `.btn--danger` (Oxblood, distinct in both themes)
- card: `--bg-secondary`, ornamental Warm Brown (`--border-default`) border doubled via `box-shadow`, `--shadow-sm`; `.card--featured` for elevated middle pricing tier
- other: Tailwind CSS via CDN for structural utilities only (flex, grid, gaps, responsive prefixes); all theming via CSS vars + BEM classes in `style.css`; CSS-only effects (no image assets): parchment grain (layered radial/repeating gradients or data-URI noise in `style.css`), ink stipple (tiny radial-gradient dot fields on edges/medallions/dividers), watercolor washes (large blurred radial-gradients with `mix-blend-mode: multiply`), fixed full-viewport `radial-gradient` vignette, ribbon banners (`clip-path` + pseudo-elements), scrollwork & fleuron dividers

## SECTIONS
- header: sticky slim bar on `--bg-secondary` with hairline ornamental bottom rule; display-font wordmark, anchor links (hidden below `md`), always-visible theme toggle (`light_mode`/`dark_mode`); JS scroll class deepens shadow and tightens padding
- hero: ~90vh; layered parchment + watercolor washes + vignette; script-font eyebrow on small ribbon; display H1; supporting copy; `.btn--primary` + `.btn--outline`; ornamental scrollwork frame with corner flourishes; animated scroll cue (`south` icon); staggered load-in reveal
- features: ribbon-banner title; 3 `.card`s (3-col -> 1-col): Material Symbol inside double-ring medallion, title, 2-3 lines copy
- how_it_works: 3 steps with Roman numerals (`I`, `II`, `III`) in medallions, joined by ornamental dotted rule (horizontal desktop, vertical mobile); step title + copy
- testimonials: 3 quote cards; oversized ornate quotation glyph via `::before`; italic quote; attribution with script-font name flourish; per-card watercolor accent (Vermillion / Navy / Tan)
- pricing: 3 tiers; middle `.card--featured` elevated, "Most Favored" ribbon badge, primary CTA (`.btn--outline` on outer tiers); name, large Playfair price + billing note, feature list with `check` icons; featured tier distinct in both themes
- faq: 5-6 accessible accordion items (`<button aria-expanded>` + panel `id`/`aria-labelledby`); `expand_more` rotates 180deg; animated height; no modals
- cta: full-bleed band with strongest watercolor wash + vignette; headline, copy, email `.input-group` + `.btn--primary` (Loading -> Success/Error feedback), microcopy beneath
- footer: 4 cols -> stacked mobile: brand + tagline; two English secondary link groups (e.g., "Atelier", "Company"); social/contact row with Material Symbols; ornamental divider; copyright line

## DO / DONT
- do: maintain >=4.5:1 body / >=3:1 large text+UI contrast in both themes; keep Ink Black text on Vermillion fills; embed scrollwork/grain only in `style.css`; use Tailwind strictly for structure + BEM classes for styling
- dont: no image assets; no inline `<svg>` in HTML; no `#ffffff` or pure black; no hardcoded hex in utility classes; no modals in FAQ
