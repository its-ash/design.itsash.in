# THEME: Leandra-isler
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: full-bleed warm vellum botanical editorial; zero elevation, zero card containers, hairline/whitespace rhythm, colossal display type + organic plant photography
- brand: invent fictional brand name, product, and English copy; never use "Praxis Leandra Isler", its logo, trademarks, or product names

## TOKENS
- light: `--color-vellum-sand: #f4e6cd` (`--bg-primary` full-bleed canvas, never pure white; `#fefefe` where near-white needed); `--color-pressed-linen: #edddc3` (`--bg-secondary` subtle bands); `--color-aged-ink: #1e211e` (`--primary`, `--text-primary`, `--text-secondary`, `--border-default`); `--color-charcoal-black: #000000` (display headings); `--color-twilight-bronze: #8f774b`, `--color-hayfield: #ba9d6a`, `--color-wheat-sheaf: #d6bd97` (vertical `184deg` 4-stop linear gradient `#8f774b -> #ba9d6a -> #d6bd97 -> #f4e6cd` wash on hero only)
- dark: define dark tokens under `@media (prefers-color-scheme: dark)` and `.dark` for architecture compliance while keeping vellum-sand light palette un-inverted by default
- shape: comfortable density; spacing tokens `4, 6, 8, 10, 11, 13, 14, 17, 20, 26, 30, 32, 40, 50, 60, 120px`; `--spacing-gap: 8px`; `--radius-sm`/`md`/`lg: 4px` (override: `0px` buttons/tags/cards, `4px` visible image edges); `--shadow-sm`/`md: none` (zero elevation, no glassmorphism, no border depth); no `max-width` wrapper (full-bleed edge-to-edge); section gap `80-120px`; card padding `0px`; element gap `4-8px`; body measure `~65ch` left-aligned; `--z-dropdown: 10`, `--z-modal: 20`, `--z-toast: 30`
- motion: `--transition-fast: 150ms ease`; `--transition-normal: 250ms ease`; `--ease-standard: ease`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` (weights `400, 500`; PP Neue Montreal substitute) bound to `--font-base` as single typeface
- scale: caption `14px`, body-sm `16px`, body `18px` (body copy strictly `16-20px`), subheading `24px`, heading-sm `26px`, heading `40px`, heading-lg `75px`, display `173px` (hero `122-173px`, e.g., `158px`); line-heights `0.90, 1.00, 1.20, 1.40, 1.50`; letter-spacing `-0.045em` at `158-173px`, `-0.030em` at `75-122px`, normal at body sizes
- icons: Google Material Symbols only for functional UI controls; zero decorative icons, stock illustrations, or abstract geometric shapes

## COMPONENT OVERRIDES
- btn: `border-radius: 0`; never boxed, never filled, never pill/chip; interactive links use `1px` underline in `#1e211e` offset `2-4px` below baseline (hover shifts underline to `2px` or color toward `#8f774b`)
- card: `0px` radius, `0px` padding; no card containers, panels, or shadows; flat text blocks on `#f4e6cd` separated by `80-120px` vertical space and optional `1px` `#1e211e` hairlines
- other: real botanical photography as sole non-neutral color; tight specimen crop on warm bg, natural full-color greens, no frame, `<=4px` edge radius, leaves extending past viewport edge, max 1 plant photo per major section

## SECTIONS
- header: slim top bar (`~70px`); left brand mark (small starburst + fictional brand name stacked `14px` `500`), center nav (`HOME, SERVICES, BLOG, ABOUT, CONTACT` `14px` `400`), right `1px`-underlined CTA link + theme toggle
- hero: single viewport-height full-bleed `#f4e6cd` with `184deg` 4-stop gradient wash; edge-to-edge left-aligned 3-line display headline (`158px` Inter `500`, `-0.045em`, lh `0.90`, `#000000`); botanical photo bottom-right bleeding past edge (`4px` radius, no border/shadow)
- features: 3 flat text blocks (`24-26px` `500` heading, `18px` `400` body) on `#f4e6cd` separated by `1px` hairlines or `80-120px` space; no boxes, shadows, or icons
- how_it_works: 3 numbered steps in full-bleed vellum bands; `75px+` display step numbers, `18px` body, hairline + vertical spacing
- testimonials: full-bleed vellum band; `18-20px` `400` quote, `14px` attribution, separated by hairlines, no card boxes
- pricing: 3 flat text columns separated by `1px` hairlines; `24px` `500` tier name, `40-75px` `500` price, `16-18px` features, `1px`-underlined CTA link
- faq: borderless CSS-transition accordion; `18-20px` `500` question, `18px` `400` answer
- cta: full-bleed vellum section with large display headline, underlined CTA link, optional botanical accent
- footer: `#f4e6cd` canvas with optional top `1px` hairline; 3-column grid `14px` `400` (left contact, center nav mirror, right legal/social); smallest type, most whitespace

## DO / DONT
- do: use Inter exclusively; keep `#f4e6cd` full-bleed edge-to-edge (`~65ch` left-aligned text measure); apply `184deg` 4-stop gradient on hero only; mark interactive links with `1px` baseline-offset underline; use real botanical photography
- dont: no new colors; no filled/pill/rounded buttons; no card boxes, panels, shadows, or glassmorphism; no `max-width` centered column for hero headline; no decorative icons, illustrations, or geometric shapes; keep body copy `16-20px`
