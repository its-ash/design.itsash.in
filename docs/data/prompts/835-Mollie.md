# THEME: Mollie
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: warm editorial fintech; white/Paper full-bleed editorial canvas with generous unruled whitespace, warm Oat Surface cards, Ledger Brown pills, Espresso dark demos, natural-color payment photography (`https://placehold.co` URLs)
- brand: fictional payments brand, product, and English copy; NEVER use "Mollie" or its logos, trademarks, or product names

## TOKENS
- light: semantic tokens (`--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`) mapped to `--color-paper`, `--color-ink`, `--color-near-black`, `--color-quiet-graphite`, `--color-soft-gray`, `--color-oat-surface`, `--color-ledger-brown`, `--color-espresso-panel`, `--color-copper-link`, `--color-terracotta-disc` (`#d66733`), `--color-active-green`, `--color-active-green-surface`, `--color-pending-ochre`, `--color-expiry-red`, `--color-harbor-depth-gradient`; no pure `#ffffff` default (`#fefefe` only if near-white needed); fine hairlines `#f5f2f0` / `#f7f4f1`
- dark: `.dark` + `@media (prefers-color-scheme: dark)` overriding background/text/border tokens seamlessly with verified contrast pairings
- shape: base 4px; `--spacing-4` (4px), `--spacing-8` (8px), `--spacing-12` (12px), `--spacing-16` (16px), `--spacing-20` (20px), `--spacing-24` (24px), `--spacing-32` (32px), `--spacing-36` (36px), `--spacing-40` (40px), `--spacing-56` (56px), `--spacing-60` (60px), `--spacing-80` (80px), `--spacing-100` (100px), `--spacing-120` (120px); section gap `32px`; card padding `40px`; element gap `10px`; radii: cards/images `16px`, media `24px`, icon controls `28px`, links `32px`, pills/badges/buttons `9999px`; shadows: subtle `rgb(245, 242, 240) 0px 0px 0px 1px`, subtle-2..subtle-4 inset white highlights (no floating-card drop shadows); `--radius-sm/md/lg`, `--shadow-sm/md`, `--spacing-gap`, `--z-dropdown/modal/toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` (400, 500, 600, 700; OpenType `"cv02", "cv03", "cv04", "cv08", "cv10", "cv12", "cv13", "dlig", "ss03"` on display/variable) -> `--font-base`; `IBM Plex Mono` (400, 500) -> `--font-mono`; `Georgia, serif` substitute for Adamina on testimonial copy
- scale: `--text-media-label` (IBM Plex Mono 400, 11px/1.0, tracking `0.11px`); `--text-body` (Inter 400, 13px/1.3, `-0.325px`); `--text-eyebrow` (IBM Plex Mono 500, 13px/1.3, `0`); `--text-nav` (Inter 500, 14px/1.3, `-0.322px`); `--text-testimonial` (Georgia 400, 16px/1.3, `-0.096px`); `--text-section-heading` (Inter 600, 18px/1.4, `-0.396px`); `--text-display` (Inter 400, 82px/1.0, `-2.378px`)
- icons: Google Material Symbols/Icons (sparse monochrome line icons)

## COMPONENT OVERRIDES
- btn: Ledger Brown Pill (`--color-ledger-brown` bg, Paper label, `9999px` radius, `16px 24px` pad, Inter 16px/500 19.2px `-0.2px` tracking, inset top highlight `rgba(255,255,255,0.08) 0 1px 0`); Oat Surface Pill (`--color-oat-surface` bg, Ink text, `9999px`, `16px 24px` pad, Inter 16px/500); dark buttons use faint inset white highlight rather than cast shadow
- card: Cream Product Feature Card (Oat Surface, `16px` radius, no shadow, `40px` top pad, IBM Plex Mono uppercase label, Ink title, Copper Link inline link, bottom product imagery); Espresso Product Demo Card (Espresso Panel, `16px` radius, no shadow, Paper chrome/data/small controls, IBM Plex Mono 11px/400 uppercase labels, Active Green positive text)
- other: Tailwind CSS (`@layer`/`@apply` or mapped custom CSS) + BEM; Monospace Eyebrow (IBM Plex Mono 13px/500 uppercase, 16.9px lh); Product Category Cell (Paper grid, `#f7f4f1` separator, `22px` pad, monochrome line icon + Ink text, 2x5 cells inside `16px` outer frame); Hero Media Frame (`16px` photo, translucent dark/Paper controls, no outer shadow); Payment Approval Toast (dark espresso overlay over photo, small outlined approval icon, Paper text); Customer Story Carousel Card (`16px` photo, centered brand mark, Georgia 16px/400 20.8px quote, `28px` circular arrow controls); Status Labels (Active Green + optional Active Green Surface dot, Pending Ochre, Expiry Red); Terracotta Graphic Disc (`#d66733`, 50% radius, no shadow, isolated visual punctuation only)

## SECTIONS
- header: 54px Paper bar, wordmark left, Inter 14px/500 (18.2px lh, `-0.32px` tracking) nav links, theme toggle, Ledger Brown `9999px` sign-up pill right
- hero: wide text composition (left oversized Ink Inter Variable 82px/400 82px lh `-2.4px` tracking headline; right narrower Quiet Graphite Inter 16px/400 20.8px lh `-0.4px` copy + Ledger Brown & Oat Surface pills) above wide `16px`-radius payment photo/demo with optional Payment Approval Toast
- features: 3 Cream Product Feature Cards (Oat Surface, `16px` radius) + paired Espresso Product Demo Cards
- how_it_works: 3 steps with IBM Plex Mono 13px/500 uppercase eyebrows and clean Paper/Oat editorial framing
- testimonials: wide 3-panel horizontal Customer Story Carousel (`16px` photo cards, centered brand mark, Georgia 16px/400 quote below, `28px` circular arrow controls)
- pricing: 3 tiers with Oat Surface/Paper separation, Status Labels, Ledger Brown/Oat Surface pill CTAs
- faq: accessible accordion (plus optional search/filter input)
- cta: editorial Final CTA with Ledger Brown/Oat Surface pills and email capture
- footer: dense multi-link footer with secondary links and copyright
- extra: dark horizontal media selector, centered customer-logo strip, 2x5 Product Category Cell grid, large dark product-media sections with realistic UI fragments/device screens

## DO / DONT
- do: use Paper canvas + Oat Surface cards without cast drop shadows; keep 82px display at Inter Variable 400 with OpenType features; use Copper Link for inline product links; keep 4px base unit / 10px element gap / 32px section gap
- dont: no blue `#0040ff` or `#0000ee`; never make Ledger Brown conversion buttons square (must be `9999px` pill); no heavy outer drop shadows on cards; never bold 600-700 on 82px display; never replace IBM Plex Mono uppercase labels with Inter body text; never use Terracotta Disc as broad bg or action color; never use status colors outside compact payment/account states; never use "Mollie" trademarks
