# THEME: Apple España (Editorial Period-Headline)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: crisp light-canvas hardware editorial on `#f5f5f7` with `#ffffff` `28px` rounded cards, ~`85vh` cinematic hero, `44px` frosted glass nav, decorative activity-ring hues, and left-aligned headlines ending with a period
- brand: fictional brand, product name, and English copy only; never use "Apple", Apple trademarks, logos, or product names

## TOKENS
- light: `--bg-primary` `#f5f5f7` (never pure white canvas; use `#fefefe` where near-white needed); `--bg-secondary` `#ffffff` (card surface); `--text-primary` `#1d1d1f` (never `#000000` body text); `--text-secondary` `#707070`; `--primary` `#0071e3` (filled primary action); `--secondary` `#0066cc` (links only, never button fill); `--text-success`/`--border-success` `#03aa49`; `--text-error`/`--border-error` `#ed6300`; `--border-default` `#d6d6d6`; `--color-iris-violet` `#8668ff`; `--color-deep-teal` `#00a1b3`; `--color-concrete` `#e2e2e5`; `--color-smoke` `#777779`; `--color-slate` `#333336`; `--color-absolute` `#000000`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` class; maintain contrast pairing; visible toggle with `aria-pressed`/`aria-label`
- shape: `--radius-sm` `10px` (links), `--radius-md` `28px` (cards, accordions, chips; container max), `--radius-lg` `980px` (pill buttons only); `--shadow-sm`/`--shadow-md` `none` (tonal contrast only); `--spacing-gap` `10px`, scale `--spacing-4`..`--spacing-160`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: Google Font `Inter` (`400, 600, 700`) bound to `--font-base` (SF Pro Text) and `--font-display` (SF Pro Display)
- scale: `--text-caption`..`--text-display` with tight tracking & line-heights; section headlines `48-56px/600` `#1d1d1f`, ls `-0.005em`, left-aligned, ending with a period; hero headline `40-56px/600` white, tight tracking, ending with a period; body `17px/400` `#1d1d1f`, lh `1.47` (single sentence per line); secondary `14px`
- icons: Google Material Symbols/Icons only

## COMPONENT OVERRIDES
- btn: `980px` pill buttons only; primary `#0071e3` filled; never `#0066cc` button fill
- card: `#ffffff` on `#f5f5f7`, `28px` radius, zero shadow, tonal contrast only
- other: accordion rows `28px` radius pills with dark fill active state; links `10px` radius, `#0066cc`

## SECTIONS
- header: Promo Banner (thin centered single-line dismissible strip above nav) + Global Nav Bar (sticky `44px`, backdrop blur `60%` white, hairline `#d6d6d6` bottom border, logo + links + search/bag icons + theme toggle)
- hero: full-bleed cinematic ~`85vh`; bottom-left editorial cluster: eyebrow (icon + ALL-CAPS `12px/600`, `3px` gap), `40-56px/600` white headline ending with period, CTA cluster (primary pill button + pricing chip)
- features: 3 product feature cards on `#f5f5f7`, `#ffffff` surface, `28px` radius, zero shadow
- how_it_works: 3 steps in vertical stack of icon-pills or split layout
- testimonials: cards on `#f5f5f7`
- pricing: 3 tiers
- faq: accordion rows (`28px` radius pills, dark fill active state)
- cta: section with headline ending in period + primary button
- footer: minimal, single column, centered, secondary links

## DO / DONT
- do: end every headline with a period; keep body paragraphs to one `17px` sentence per line; restrict JS to minimal theme toggle + accordion/FAQ open/close (ask before adding form validation, modals, or new HTML elements)
- dont: no drop shadows; no `#000000` body text (use `#1d1d1f`); no activity-ring accents (`#03aa49`, `#ed6300`, `#8668ff`, `#00a1b3`) on CTAs (decorative only); no headlines without a period; no question marks anywhere; no `#0066cc` as button fill; no container radius <`10px` or >`28px` (`980px` pill buttons only)
