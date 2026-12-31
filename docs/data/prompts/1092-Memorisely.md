# THEME: Memorisely
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: zero-chromatic editorial minimalism, Warm Parchment canvas, shared near-black primary text/fill, negative display tracking, flat grayscale weight hierarchy
- brand: fictional brand; invent brand name, product name, English copy; forbid "Memorisely" or any real trademark

## TOKENS
- light: `--color-warm-parchment:#faf9f6` (canvas, never `#ffffff`); `--color-paper-white:#ffffff` (cards, floating nav; `#fefefe` where near-white needed for contrast safety); `--color-soft-linen:#f2f0e9` (borders/dividers); `--color-ink-black:#171717` (primary text + primary action fills); `--color-jet-black:#000000`; `--color-carbon:#212121`; `--color-graphite:#414141`; `--color-stone:#6e6e6e` (muted text); `--color-ash:#878787` (tertiary text + grayscale logo range); semantic `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` on `<html>`; contrast-paired inverted light/dark tokens
- shape: strictly 3 radii only: 8px (cards/buttons), 100px (badges/pills/floating nav), 16px (product image cards); `--radius-sm`, `--radius-md`, `--radius-lg`; no radius <8px on interactive elements; `--shadow-sm`, `--shadow-md` flat by default (only nav ring, button ring, product image glow allowed); max-w 1200px centered; section gap 80px; card pad 16px; element gap 10px (`--spacing-gap`); hero dual-CTA gap 12-16px
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter'` (Google Fonts, 400/500/600; 600 semibold ceiling; fallback `system-ui, -apple-system, 'Segoe UI', sans-serif`)
- scale: negative tracking required on display/headings (never `0px`): `-3.36px` at 56px display (600), `-1.28px` at 32px headings, `-0.88px` at 22px, `-0.72px` at 18px (body/subtext 18px/400/`#6e6e6e`); normal tracking at body sizes
- icons: Google Material Symbols/Icons only (no inline SVGs/local files)

## COMPONENT OVERRIDES
- btn: 8px radius (or 100px pills), `#171717` primary fill, ghost text link variant, button ring shadow permitted
- card: `#ffffff` fill, 8px radius (16px for borderless product image cards), `#f2f0e9` hairline borders
- other: floating pill nav (`#ffffff`, 100px radius, nav ring shadow, 24-32px from top); left-aligned section heading pair (eyebrow + 32px heading + optional subtext)

## SECTIONS
- header: floating pill nav (brand mark left, centered links, no CTAs; `#ffffff`, 100px radius, nav ring shadow, 24-32px top offset)
- hero: announcement pill ("New" + copy), 56px/600/`-3.36px` headline (max-w 800px centered), 18px/400/`#6e6e6e` subtext (max-w 560px), dual CTA row (`#171717` filled button + ghost text link, 12-16px gap), social proof cluster (avatar stack + 5 stars + rating line + "Trusted by..." caption), grayscale logo strip (`#878787` range)
- features: section heading pair + 3-col grid (16px radius cards, no visible border, dark product screenshot, `● LIVE` badge top-left on white pill)
- how_it_works: section heading pair + 3 numbered steps (Inter 500, tight tracking)
- testimonials: section heading pair + cards with inline avatar stack and star rating
- pricing: section heading pair + 3 tiers (`#ffffff` surface, hairline border; featured tier elevated via cream-to-white jump or subtle ring)
- faq: section heading pair + keyboard-operable accordion
- cta: centered text stack with display-style heading + primary `#171717` dark button
- footer: secondary links, grayscale logo, hairline top border

## DO / DONT
- do: zero-chromatic grayscale hierarchy via weight shifts; `#faf9f6` parchment canvas; Inter 400-600 with negative display/heading tracking; grayscale logos/secondary imagery (`#878787`); 3 radii only (8px, 16px, 100px)
- dont: no chromatic colors anywhere (no blue, green, or accent hues); no font weight >600; no `0px` letter-spacing on display/headings; no drop shadows beyond nav ring, button ring, product image glow; no radius <8px on interactive elements; no pure white page canvas
