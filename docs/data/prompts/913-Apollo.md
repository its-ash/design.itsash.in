# THEME: Apollo
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: warm editorial print-publication light theme; warm linen canvas, ash-mist hairline rules, whisper-thin `300` display serif, terracotta accent rationed to borders/active nav/monogram, deep espresso structural dark, zero shadows
- brand: fictional brand name, product, and English copy only; never use real brand name "Apollo", logo, trademarks, or product names

## TOKENS
- light: `--bg-primary`/`--color-warm-linen` `#f9f8f0` (canvas, never `#ffffff`); `--text-primary`/`--color-espresso-bark` `#3c261c` (body, nav bg, structural borders); `--primary`/`--color-terracotta-ember` `#e97451` (action borders, active nav border-bottom, monogram); `--color-iris-ink` `#4a43dd` (decorative brand-voice display headings only); `--color-honey-parchment` `#f7efc5` (highlight washes, eyebrow bg); `--border-default`/`--color-ash-mist` `#dddedf` (hairline borders/dividers/card edges); `--color-blush-cream` `#fcede8` (hover/callout surfaces); `--color-lilac-mist` `#e4e3f2` (secondary panel surface); `--color-carbon` `#000000` (image fills & footer text only)
- dark: `@media (prefers-color-scheme: dark)` + `.dark` class; warm dark espresso-tinted canvas, light text, keep `#e97451` terracotta accent & contrast pairings; visible toggle with `aria-pressed`/`aria-label`
- shape: `--radius-sm`/`--radius-md`/`--radius-lg` all `3px` (hard max `3px` everywhere); `--shadow-sm`/`--shadow-md` `none`; max-width `1200px` centered; `--section-gap` `68px`; `--card-padding` `45px`; `--spacing-gap` `20px`; spacing scale `--spacing-10,14,17,18,20,23,30,34,40,45,60,68,90` px
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` (MonaSans sub) bound to `--font-base`, `Cormorant` weight `300` (paradigm-pro sub) bound to `--font-display` (never >`300`)
- scale: caption `12px/1.84`; body-sm `14px/1.5`; body `18px/1.55` (`400`, `#3c261c`, max measure `~600px`, `20px` paragraph gap); body-lg `20px/1.49`; subheading / section heading `32px/1.27` (`500`, uppercase, `0.07em` tracking, `#3c261c`); heading / serif display `36px/1.17` (`300`, lh `0.97`, `0.03em` tracking, `#4a43dd` iris ink for brand-voice or `#3c261c` for standard); display/hero `47px/0.95` (`300`, `0.08em` tracking, `#f9f8f0`); section eyebrow `12px` (`600`, uppercase, `0.1em` tracking, `#3c261c`, `30px` above heading)
- icons: Google Material Symbols only; fictional brand mark is a styled text/SVG-free `W` monogram (~`24px`, `#e97451`) or Material Symbol, not a real logo

## COMPONENT OVERRIDES
- btn: Primary CTA transparent fill, `1px` `#e97451` border, `3px` radius, `23px 45px` padding, `12px/500` uppercase `0.07em` tracking (`#f9f8f0` on espresso nav, `#3c261c` on warm linen); Ghost transparent fill, `1px` `#f9f8f0` border, `3px` radius, `17px 34px` padding, `12px/500` uppercase `0.07em` tracking `#f9f8f0` on espresso nav; zero shadows
- card: `3px` radius, `45px` padding, `1px` `#dddedf` hairline border, zero shadow; hover `translateY(-2px)` + tonal shift
- other: feature list bullets `6px` `#e97451` terracotta dot, `14px` indent, `14px` vertical gap, `1.84` lh

## SECTIONS
- header: `#3c261c` espresso nav (~`60px` height) overlaid on hero; links `12px/500` uppercase `0.1em` tracking `#f9f8f0`, padding `17px 34px`, active link `#e97451` bottom border; centered `24px` terracotta `W` monogram; right primary CTA + theme toggle
- hero: full-bleed warm golden-hour photo, overlaid espresso nav; centered `47px/300` display serif (`0.95` lh, `0.08em` tracking, `#f9f8f0`) + `14px/500` uppercase eyebrow (`0.07em` tracking, `#f9f8f0`) + Primary CTA
- features: 3 cards in a row (column on mobile); eyebrow, heading, body, optional feature list with `6px` terracotta dots
- how_it_works: 3 numbered steps with descriptions
- testimonials: quotes with attribution
- pricing: 3 tiers with feature lists and CTAs
- faq: CSS-driven keyboard-accessible accordion
- cta: centered display heading + button
- footer: secondary links, brand mark, legal (`#000000` footer text)

## DO / DONT
- do: enforce `3px` border-radius on every interactive element, card, and image; use `#dddedf` for all hairlines/dividers; use `#3c261c` for body & structural dark; uppercase `0.07-0.1em` tracking on section headings, nav links, eyebrows; `68px` vertical gaps, `45px` padding
- dont: no radius >`3px`; no `#ffffff` backgrounds (use `#f9f8f0`); no drop shadows; no large terracotta fills; no `#4a43dd` iris ink on body or nav; no `#000000` outside image fills & footer text; no display serif weight >`300`; no mixing multiple accent colors in one view
