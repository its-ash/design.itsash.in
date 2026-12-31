# THEME: Textla
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: bold botanical-editorial SMS aesthetic; sunlit cream canvas, deep forest-ink typography and hard `8px` offset shadows, oversized condensed display type, marigold accents, rounded `40px` cards and pill buttons paired with desert line-art illustrations.
- brand: fictional SMS marketing brand, product name, and English copy/labels throughout; never use "Textla", its logo, trademarks, or product names; BEM naming.

## TOKENS
- light: `--color-sunlit-cream:#f2ee98` (`--bg-primary` canvas; never pure white page bg; use `#fefefe` for near-white); `--color-forest-ink:#10380b` (`--primary`, `--text-primary`, `--text-secondary`, `--border-default`, shadow color); `--color-marigold:#fce519` (`--secondary`, star ratings, hero CTA, decorative icons); `--color-sage-wash:#dbe8ac` (subtle panel tint); `--color-vivid-fern:#30be60` (`--text-success`, `--border-success`, outline accent); `--color-parchment:#fefde6` (`--bg-secondary` elevated card surface); `--color-snowcap:#ffffff` (text on dark Forest Ink surfaces and mockup interiors only); `--text-error:#b00020` (`--border-error`).
- dark: `@media (prefers-color-scheme: dark)` and `.dark` persisted via `localStorage`; coherent dark botanical palette preserving all token names and contrast pairing.
- shape: `--radius-sm:16px` (minimum radius, never `0px`), `--radius-md:40px` (cards/images), `--radius-lg:1440px` (pill buttons); `--shadow-sm:8px 8px 0 0 var(--color-forest-ink)`, `--shadow-md:8px 8px 0 0 var(--color-forest-ink)` (elevated cards/mockups only, never buttons/inputs); `--spacing-gap:24px`; max-width `1200px` centered, `40px` gutters, `80-120px` vertical gaps; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`.
- motion: `--transition-fast:150ms ease`, `--transition-normal:250ms ease`, `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`.

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'RethinkSans'` (Google Fonts substitutes: Inter, Manrope, or Plus Jakarta Sans; never weight `<600`); `--font-display:'National 2 Condensed'` (Google Fonts substitutes: Bebas Neue, Oswald, or Antonio; never below `20px`).
- scale: hero display up to `180px` (`56px+` headlines, `-0.03em` tracking, italic `800` hero word); feature/quote labels `24-32px` condensed `700`; testimonial name `20px` RethinkSans `700`, role `16px` `600`; nav links `16px`.
- icons: Google Material Symbols/Icons only (no inline SVGs or local icon files); 5-star ratings, chevrons, phone icon, `40px` circular Marigold icon containers with line-art icons.

## COMPONENT OVERRIDES
- btn: `1440px` pill radius, no shadow; variants: Marigold Pill CTA (`#fce519` bg, `#10380b` text, `12px 28px` pad), Forest Pill (`#10380b` bg, `#f2ee98` text), Ghost Text (`transparent` bg/border, trailing chevron), Outlined Call (`1px` `#10380b` border, leading phone icon); always pair filled pill CTA with ghost text-link sibling.
- card: `40px` radius, `24-40px` pad, hard offset shadow `8px 8px 0 0 #10380b` on elevated cards/mockups.
- other: status pill badge (`#10380b` fill/`#f2ee98` text default; `#fce519` fill/`#10380b` text active); star rating display (5 `#fce519` stars + "Five star rating" label); G2 Leader ribbon (red/orange gradient, pointed bottom, optional top-right overlap on testimonials); chat bubble card (`#ffffff`, `40px` radius, asymmetric tail corner, sender/reply bubbles, circle avatar initials).

## SECTIONS
- header: single transparent top bar (no sidebar or sticky mega-menu); dark green wordmark logo, `16px` nav links, outlined phone button + Marigold "Try for free" pill.
- hero: `#f2ee98` canvas, 2-col split; left: oversized display headline (National 2 Condensed up to `180px`, italic `800` hero word), subtext, dual CTA (Marigold pill + ghost chevron), 5-star rating row; right: Product Dashboard Card overlapping cactus line illustration.
- features: 3 cards (`40px` circular `#fce519` icon container with line-art icon, `24-32px` condensed `700` label, optional subtext) + 2-col layout pairing feature icon list with chat bubble illustration card.
- how_it_works: 3 numbered steps with display numerals, title, description.
- testimonials: 2-col grid of Parchment `#fefde6` cards (`40px` radius, optional hard offset shadow, optional top-right G2 Leader ribbon); avatar, `20px` RethinkSans `700` name, `16px` `600` role, `24-32px` condensed `700` quote, 5 marigold stars.
- pricing: 3 tiers with feature lists, display numeral prices, CTA button; middle tier highlighted via `#fce519` accent or `#10380b` fill.
- faq: accessible keyboard-operable accordion (`aria-expanded`).
- cta: `#10380b` or `#fce519` band, oversized headline, dual CTA.
- footer: logo wordmark, secondary links, Material Symbols social icons.
- extra: alternating `#f2ee98` Sunlit Cream and `#10380b` Forest Ink bands (`80-120px` gaps); full-width `#fce519` Marigold 4-col Stat Counter Bar (large condensed numbers + labels, `80px` vertical pad); 16:9 Video Testimonial Frame (`40px` radius, `1px` border, hard shadow, caption below, sole photographic element); hand-drawn `1.5-2px` `#10380b` monochrome line art (cacti, clouds, sunbursts, desert flora) flat/unshaded in hero negative space and feature backgrounds (never inside cards).

## DO / DONT
- do: use `#10380b` for body text, borders, icons, primary fills; apply `8px 8px 0 0 #10380b` shadow only to elevated cards/mockups; pair every filled pill CTA with a ghost text-link sibling; keep RethinkSans `>=600`, condensed display `>=20px` (`56px+` headlines `-0.03em` tracking).
- dont: never use `#fce519` for body text or large fills outside stat bar/CTA/stars; never use soft Gaussian shadows; never use sharp `0px` radii (`16px` min); never introduce blue, purple, or non-green/yellow hues (G2 ribbon red/orange gradient is explicit component exception); never use pure white as page bg; never use "Textla" or real trademarks.
