# THEME: Eddie
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Pastel sticker pack on warm cream paper; playful, product-forward soft-canvas world where rounded cards float with lavender shadows and burst into wisteria, vivid lime, and sky blue.
- brand: Fictional brand, product, and copy in English; never use "Eddie", its logo, trademarks, or product names.

## TOKENS
- light: `--color-graphite:#000000` (primary text, filled buttons, dominant borders); `--color-cream:#f7f4f2` (page canvas, never pure white); `--color-paper-white:#ffffff` (card surfaces & inverted text on black only); `--color-lavender-mist:#eeeafa` (shadow tint / near-white lavender surface); `--color-ash:#cdcbd0` (hairline borders, link underlines, light dividers); `--color-slate:#4d4c51` (dark borders, elevated separators); `--color-fog:#767481` (secondary body text, subdued borders); `--color-mist:#9a98a1` (nav inactive text, lightest nav border); `--color-wisteria:#d8d1ff` (lavender cards, badges, accent); `--color-periwinkle:#b7b2ff` (mid-violet badge fills, icon highlights); `--color-lime-voltage:#d2e534` (high-energy accent card, highlight badge); `--color-sky-signal:#89cdf3` (info badge, location-tag accent).
- dark: Source is light-first ("Light mode only" conceptually) while requiring `.dark` & `@media (prefers-color-scheme: dark)` tokens + `localStorage` toggle (`aria-pressed`/`aria-label`) for accessible contrast switching.
- shape: Strict 5-value radius hierarchy (no intermediates): `--radius-sm:2px`, `--radius-nav:15px`, `--radius-btn:25px`, `--radius-badge:30px`, `--radius-card:40px`. Single shadow only: `--shadow-elevated:rgba(198,185,237,0.3) 5px 5px 20px 0px` (on nav, buttons, cards). Flat fills only (no gradients). Spacing: `--spacing-5:5px`, `--spacing-7:7px`, `--spacing-8:8px`, `--spacing-10:10px`, `--spacing-12:12px`, `--spacing-13:13px`, `--spacing-15:15px`, `--spacing-20:20px`, `--spacing-24:24px`, `--spacing-25:25px`, `--spacing-30:30px`, `--spacing-40:40px`, `--spacing-50:50px`, `--spacing-60:60px`, `--spacing-100:100px`. Max-width 1200px, section gap 80-100px, card pad 20-40px, element gap 10px.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`.

## TYPOGRAPHY & ICONS
- fonts: `--font-base`: `'Inter', sans-serif` (Google Fonts, Founders Grotesk substitute, weights 400, 600, 700). Letter-spacing normal at all sizes.
- scale: `--text-caption:14px` (lh 1.30); `--text-body-sm:16px` (lh 1.30); `--text-body:18px` (lh 1.30); `--text-subheading:22px` (lh 1.10); `--text-heading-sm:26px` (lh 1.10); `--text-heading:30px` (lh 1.10); `--text-heading-lg:66px`; `--text-display:119px` (lh 0.80, w700).
- icons: Google Material Symbols only (building, pin, lightning, robot face approximation, close); no inline SVGs. Imagery style: isometric 3D product renders on light gray stage with soft ground shadow, flat rounded brand-colored illustrations, small ~48px headshot.

## COMPONENT OVERRIDES
- btn: Filled black: `#000000` bg, `#ffffff` text, 25px radius, 10px 20px pad, 16px w600, `--shadow-elevated`; Ghost: `#ffffff` bg, 1px `#cdcbd0` (or `#4d4c51`) border, 25px radius, 10px 20px pad, `--shadow-elevated`.
- card: 40px radius on major feature/pricing/CTA cards, 20-40px pad, `--shadow-elevated` on elevated cards; mix of `#d8d1ff` and `#ffffff` surfaces; 1px `#cdcbd0` hairlines used sparingly.
- other: Inline links: `#000000` text, 1px `#cdcbd0` underline, 13px pad, no hover color change. Tag pills: 30px radius, 5px 10px pad, 16px w400 `#000000`.

## SECTIONS
- header: Floating `#ffffff` pill nav (15px radius, 10px 15px pad, `--shadow-elevated`); left: `#d8d1ff` 30px-radius mascot badge + 'Accueil' 16px w600; right: ghost button + filled black button + dark mode toggle, 10px gap.
- hero: Centered 119px w700 display headline (0.80 leading, `#000000`) with inline ~48px `#d8d1ff` 30px-radius mascot square (black robot icon) replacing a word; below: 3 tag pills (30px radius, 5px 10px pad): `#d8d1ff` + building icon, `#89cdf3` + pin icon, `#d2e534` + lightning icon.
- features: 3 cards (`#d8d1ff` and `#ffffff` mix, 40px radius, 20-40px pad, `--shadow-elevated`), 26-30px w600 heading, 16-18px w400 `#000000` text.
- how_it_works: 3 numbered steps with 30px-radius badges, 22-26px headings, 16-18px body on `#f7f4f2` or `#ffffff`.
- testimonials: `#ffffff` 30px-radius cards inside `#d2e534` card or on `#f7f4f2`, ~48px circular headshot, 16-18px w600 name, 14-16px w400 `#4d4c51` role.
- pricing: 3 tiers, 40px-radius cards, middle tier highlighted with `#d2e534` or `#d8d1ff`, price, feature list, CTA button.
- faq: Accordion with 18-22px w600 questions, 16-18px w400 answers, 1px `#cdcbd0` dividers.
- cta: `#d2e534` card (40px radius, 40px pad), 30-66px w700 heading, filled black CTA button.
- footer: `#f7f4f2` or `#ffffff` surface, 1px `#cdcbd0` top border, secondary links, 16px w400 text.

## DO / DONT
- do: Enforce strict radii (2, 15, 25, 30, 40px) and single lavender shadow; keep text on `#d8d1ff`, `#d2e534`, `#89cdf3` strictly `#000000` and primary body `#000000` on `#f7f4f2`.
- dont: Never use "Eddie" brand/marks; never use gradients, intermediate radii, or extra shadows; never use gray for primary body copy.
