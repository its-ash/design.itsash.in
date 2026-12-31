# THEME: Alden
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Minimalist editorial SaaS; 98% achromatic white-and-parchment canvas, zero shadows, razor-tight negative tracking, soft sage and sky accents
- brand: Invent fictional brand name, product, and English copy; never use "Alden", its logo, trademarks, or product names

## TOKENS
- light: `--color-parchment-cream: #f3f1eb` (`--bg-secondary`, full-band product stage); `--color-ink-black: #28262a` (`--text-primary`); `--color-graphite: #4a4a4c` (`--text-secondary`); `--color-paper-white: #ffffff` (`--bg-primary`, use `#fefefe` where near-white needed); `--color-fog-border: #dddcdd` (`--border-default`); `--color-silver: #cbcbcb`; `--color-sky-highlight: #97cde5` (`--secondary`, inline heading phrase highlight + subtle bottom-right wash); `--color-sage-action: #c8dfaa` (`--primary`, pill CTAs + highlighted pricing tier); semantic `--text-success`, `--text-error`, `--border-error`, `--border-success`; pair light bg with dark text, dark bg with light text
- dark: invert surfaces (dark canvas, lighter cards) and adjust text to light tones while preserving `#97cde5` and `#c8dfaa` as functional accents
- shape: `--radius-sm: 4px`; `--radius-md: 16px`; `--radius-lg: 24px`; `--radius-pill: 100px` (every button and badge); `--shadow-sm: none`; `--shadow-md: none` (zero box-shadows; depth via surface contrast only); `--spacing-gap: 16px`; scale 8, 16, 24, 32, 40, 48, 64, 80, 112px; max-width 1200px centered, section gap 80px, card padding 40px, element gap 16px; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast: 150ms ease`; `--transition-normal: 250ms ease`; `--ease-standard: ease`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Inter', sans-serif` (400, 500, 600; Stk bureau Sans substitute); `--font-display: 'Source Serif 4', serif` (400, 500; Stk bureau Serif substitute, 40px+ and editorial quotes only); Tailwind CSS CDN mapped to CSS variables
- scale: caption 12px/1.2/0.24px (+0.02em badges); body-sm 14px/1.5/-0.28px; body 16px/1.5/-0.32px (-0.02em); subheading 18px/1.4/-0.36px; heading-sm 24px/1.3/-0.48px; heading 32px/1.2/-0.64px; heading-lg 48px/1.2/-1.44px (-0.03em); display 56px/1.0/-2.24px (-0.04em)
- icons: Google Material Symbols/Icons via CDN; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Pill Primary `#c8dfaa` Sage Action fill, `#28262a` text, 100px radius, 12px 20px padding, Inter 16px/500, no border, no shadow; Ghost Navigation Link no bg/border, `#28262a` 14-16px/400, 8px 12px hit area, no underline (active weight 500)
- card: Feature Card `#ffffff` fill, 16px radius, 1px `#dddcdd` border or borderless, 40px padding, 24px/500 `#28262a` heading, 16px `#4a4a4c` body, no shadow, no hover lift unless interactive
- other: Pill Badge `#dddcdd` or `#97cde5` fill, `#28262a` or `#ffffff` text, 30-50px (or 100px) radius, 8px 16px padding, Inter 12px/500, +0.24px tracking; Avatar Stack circular 40px avatars with 1px `#dddcdd` ring, overlapping 8-12px loosely around section openers, no labels

## SECTIONS
- header: `#ffffff` bg, 16px v-padding, left `#28262a` wordmark (18px/500), right nav links (14px/400, 32px gap) + 'Get Started' `#c8dfaa` pill CTA; no shadow, no border-bottom, non-sticky
- hero: centered on `#ffffff` canvas; 56px Inter 400 `#28262a` headline (ls -2.24px, lh 1.00) with one phrase wrapped in `#97cde5` span; 18px/400 `#4a4a4c` subline 24px below; `#c8dfaa` pill CTA 24px below subline
- features: 3 cards in vertical centered stack (not multi-column grid), `#ffffff` fill, 16px radius, 1px `#dddcdd` border, 40px padding
- how_it_works: 3 steps in centered stack with step numbers, headings, descriptions
- testimonials: Quote Block centered Source Serif 4 (24-32px/400 `#28262a`, highlighted phrase in `#97cde5`), attributor (40px avatar, 14px/500 name, 12px `#4a4a4c` role), subtle bottom-right `#97cde5` radial/linear Decorative Blue Wash fading to transparent (never full bg)
- pricing: 3 tiers (`#ffffff` fill, 16px radius, `#dddcdd` border), feature lists, pill CTAs; recommended tier highlighted with `#c8dfaa` Sage Action accent
- faq: semantic accordion with ARIA and smooth CSS transitions
- cta: centered headline with `#97cde5` phrase, subline, `#c8dfaa` pill CTA on `#ffffff` canvas or optional `#f3f1eb` band
- footer: minimal secondary links and logo wordmark; non-sticky
- extra: Cream Product Stage (`#f3f1eb` full band, 24px radius inner device frames, 40-48px internal padding, no shadow); Logo Strip (single horizontal row, 16px gap, monochrome `#28262a` logos on `#ffffff`, no frame/divider)

## DO / DONT
- do: keep canvas 98% achromatic (`#c8dfaa` and `#97cde5` only chromatic pixels); use Inter for all functional UI and Source Serif 4 only at 40px+ / editorial quotes; apply tight negative tracking; highlight individual heading words only with `#97cde5`; 100px radius on every button and badge; use `#f3f1eb` as full bands/containers for staging product screenshots; separate layers via white-to-parchment contrast
- dont: no box-shadows anywhere; no new accent colors; no 24px radius on buttons; no `#97cde5` on body paragraphs or full backgrounds; no serif for UI chrome; no multi-column grid for features stack; no staging product screenshots on pure white
