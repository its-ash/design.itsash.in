# THEME: Getanchor
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: warm cream editorial, nearly flat paper-grain aesthetic with single terracotta chromatic accent
- brand: invent fictional brand, product, and English copy; forbid "Getanchor", its logo, trademarks, or product names

## TOKENS
- light: `--color-ink:#1e1e1e`; `--color-cream-canvas:#e3d7cd` (page base, never `#ffffff`); `--color-warm-white:#f0e9e5`; `--color-paper-white:#f5f2f0`; `--color-pure-white:#ffffff` (near-white fallback `#fefefe`); `--color-sand-border:#c9c9c7`; `--color-stone-text:#767676`; `--color-charcoal:#000000`; `--color-terracotta:#ee884f` (sole chromatic accent); elevation stack `#e3d7cd` -> `#f0e9e5` -> `#f5f2f0` -> `#ffffff`; map to `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: invert cream stack to warm dark tones while preserving `--color-terracotta:#ee884f` as sole chromatic accent and ink-on-cream contrast logic
- shape: `--radius-sm:4px`; `--radius-md:4px`; `--radius-lg:4px` (cards, inputs, nav); `--radius-pill:4800px` (buttons, badges, icon containers); `--shadow-subtle:0px 1px 1px 0px rgba(0,0,0,0.06), 0px 2px 1px 0px rgba(0,0,0,0.04), 0px 4px 1px 0px rgba(0,0,0,0.01)` (<4px blur, opacity <=0.06)
- motion: `--spacing-gap`, `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Archivo', sans-serif` (Google Fonts weights 400, 600); OpenType `"ss01" on`
- scale: tokens `--text-caption`, `--text-body`, `--text-subheading`, `--text-heading-sm`, `--text-heading`, `--text-heading-lg`, `--text-display`; eyebrow/nav 11px 600 ls 0.66px (`0.06em`) uppercase; hero headline 68px 600 ls -2.04px (`-0.03em`) lh 0.9; final CTA 44px 600; step title 18px 600; FAQ Q 16px 600; feature title 15px 600; body/quote 16px 400; descriptions 15px 400 stone; author 14px 600; role 13px 400 stone
- icons: Google Material Symbols/Icons (pricing check icons, UI glyphs); no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Primary CTA (`#ee884f` fill, `#ffffff` text, 4800px pill, 8px 24px pad, no border/shadow); Dark CTA (`#1e1e1e` fill, `#ffffff` text, 4800px pill); Ghost Nav (no fill/border, `#1e1e1e` text, 400 weight); `.btn-danger` distinct in both themes
- card: Feature (`#f0e9e5` surface, 4px radius, 24px pad, no border/shadow); Testimonial (subtle border or shadow on `#e3d7cd`); Pricing (3 tiers, middle tier highlighted with terracotta border/accent)
- other: Nav bar (flat non-sticky, `--shadow-subtle`); FAQ accordion (5-6 items, CSS transitions)

## SECTIONS
- header: flat non-sticky bar with `--shadow-subtle`; logo left, centered Ghost Nav items (11px 600 `0.06em` uppercase), single Dark CTA pill right
- hero: `#f0e9e5` bg, 2-col split: left eyebrow (11px 600 0.66px uppercase `#1e1e1e`), 68px headline (`#1e1e1e`), 16px body, terracotta pill CTA; right product card on `linear-gradient(180deg, #e8a87a 0%, #f0c9a3 40%, #f0e9e5 100%)`
- features: 3-up grid, 24px gap; `#f0e9e5` cards, 4px radius, 24px pad, no border/shadow; 15px 600 `#1e1e1e` title + 15px 400 `#767676` desc
- how_it_works: 3 numbered steps in row (stack mobile); terracotta step number, 18px 600 `#1e1e1e` title, 15px 400 `#767676` desc, subtle hairline/spacing connector
- testimonials: 2-3 cards on `#e3d7cd`, subtle border/shadow; 16px 400 `#1e1e1e` quote, 14px 600 `#1e1e1e` author, 13px 400 `#767676` role
- pricing: 3 tiers; eyebrow tier name, display price, check-icon feature list; middle tier terracotta border/accent + terracotta pill CTA, others dark pill CTA
- faq: 5-6 accordion items; 16px 600 `#1e1e1e` Q, 15px 400 `#767676` A
- cta: centered on `#e3d7cd`; 44px 600 `#1e1e1e` headline, short desc, terracotta pill CTA
- footer: multi-col on `#e3d7cd`; logo, grouped nav links, secondary links, copyright; links `#767676` hover `#1e1e1e`
- extra: optional partner logo bar on `#e3d7cd`, monochrome `#1e1e1e` logos, 80-120px section gap

## DO / DONT
- do: `#ee884f` only for primary action fills/accent; Archivo 600 (`-0.03em` ls) on headlines; warm cream stack `#e3d7cd`->`#f0e9e5`->`#f5f2f0`->`#ffffff`; 4800px pills vs 4px cards/inputs/nav; shadows <4px blur opacity <=0.06; left-align paragraph copy; hero gradient only on full-bleed media containers
- dont: never `#ffffff` page base or `#000000` body text (use `#1e1e1e`); never 8/12/16px card radius; no heavy drop shadows or colored glows; no centered paragraph copy; never weights 700/800 or 400 on display sizes; never mix cream and `#ffffff` in one section; never use hero gradient as section bg or button fill
