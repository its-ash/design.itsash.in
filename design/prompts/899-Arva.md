# THEME: Arva
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Pastoral sustainable-agriculture editorial; Bone canvas, quilted pastel tiles, deep forest-green structural bands, vivid lime marquee, 100px pill buttons
- brand: Fictional sustainable-agriculture / regenerative-supply-chain startup, product, and English copy; never use "Arva", its logo, trademarks, or product names; no lorem-ipsum-only copy

## TOKENS
- light: `--bg-primary: #f1efdf` (Bone canvas, never `#ffffff` base); `--bg-secondary: #ffffff` (cards; `#fefefe` where near-white bg needed); `--bg-tertiary: #efefef` (Ash Gray); `--primary: #07503f` (`--color-forest-ink`, structural bands); `--secondary: #e8fe85` (`--color-vivid-lime`, marquee/promo micro-accents); `--text-primary: #212529` (Charcoal); `--text-secondary: #353535` (Graphite); `--text-muted: #6d6d6d` (Pewter); `--border-default: #c3cda7` (Moss) or `#353535`; accessible `--text-success`, `--text-error`, `--border-error`, `--border-success`; pastel tiles `--color-sky-card: #b2cee7`, `--color-peach-card: #fceace`, `--color-sage-card: #e6ecd5`; light bg pairs with dark text, forest green bands pair with light text
- dark: `@media (prefers-color-scheme: dark)` & `.dark`: deep charcoal/forest-tinted dark canvas, darkened pastel tiles, light text, keep `#07503f` accent and contrast
- shape: `--radius-sm: 20px; --radius-md: 30px; --radius-lg: 100px; --radius-pill: 110px` (`100px` button pills, `20px+` cards, `33px` inputs); `--shadow-sm`, `--shadow-md` sparse (no card box-shadows, depth via color shifts); `--spacing-gap: 8px; --spacing-section: 50px; --spacing-card-padding: 30px`; full-bleed bands with `1200px` centered inner max-width; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: `--font-base`: Inter (Google Fonts `100-600`); `--font-serif`: Cormorant Garamond or Source Serif Pro (Google Fonts `300, 500, 600` substitute for Reckless)
- scale: `--text-caption: 12px; --text-body-sm: 14px; --text-body: 16px; --text-subheading: 24px; --text-heading-sm: 37px; --text-heading: 45px; --text-heading-lg: 57px; --text-display: 80px`; Reckless `45-57px` headlines (`>=24px`, never body); Inter `14-17px` body (`<=60ch`, left-aligned)
- icons: Google Material Symbols only (leaf icon in header, outlined checkmarks in marquee, card top icons, FAQ expand/collapse); no inline SVGs or local files

## COMPONENT OVERRIDES
- btn: `100px` pill radius on every button (`110px` header pill)
- card: `20px+` radius, `30px` padding, no box-shadow; Pastel Quilt Cards rotate one surface per card (`#b2cee7`, `#fceace`, `#e6ecd5`)
- other: inputs `33px` radius; naturalistic warm-toned landscape/agricultural photography only (no illustrations)

## SECTIONS
- extra: Lime Marquee Strip above header: full-bleed `#e8fe85`, `32px` height, repeating Inter `13px` `#212529` text separated by outlined checkmark Material Icons
- header: `#07503f` bg, `60px` height; nav links left (Inter `15px` white); centered wordmark + leaf Material Icon; right: white `110px`-pill CTA, language selector, theme toggle
- hero: `100vh` full-bleed landscape agricultural photo (no overlay); centered white serif headline `57-80px` weight `300` (tracking `-0.012em`) or Inter `600`; two `100px`-pill buttons (filled forest primary + ghost outlined secondary); "Scroll to Explore ↓" bottom center (Inter `13px`)
- features: 3 Pastel Quilt Cards in a row on Bone `#f1efdf` (single col mobile), rotating sky/peach/sage; Material Icon top, Reckless heading `24-37px`, Inter body `14-17px`
- how_it_works: 3 numbered steps on Bone `#f1efdf`; `#07503f` step numbers, serif headings, left-aligned body `<=60ch`
- testimonials: 3-col quilted card row (sky/peach/sage), raster logo placeholder, quote (Inter `14-15px`), author (Inter `500-600` `14px`), role (Inter `400` `13px`)
- pricing: 3 tiers on Bone `#f1efdf`; `20px`-radius white cards, forest filled `100px`-pill CTA; highlighted tier uses forest green band or pastel surface
- faq: Bone `#f1efdf` accordion; serif questions, Inter answers, Material Icon expand/collapse
- cta: full-bleed `#07503f` band; white serif headline, white body, white pill button
- footer: `#07503f` bg, `110px+` top padding, white text/links, multi-col link grid (Inter `14-15px`), repeated logo lockup

## DO / DONT
- do: use `#f1efdf` Bone base; rotate one pastel surface per card in a row; use `#07503f` structural bands; apply `100px` button pills, `20px+` cards, `33px` inputs; keep body left-aligned `<=60ch`
- dont: use `#ffffff` as page base; set Reckless `<24px` or as body copy; center body paragraphs; add card shadows; add saturated colors beyond `#07503f` and `#e8fe85`; spread lime beyond marquee/micro-accents; use illustrations
