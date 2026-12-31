# THEME: Alison Roman
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Warm editorial cookbook-author atelier; cream-paper canvas, transitional serif type, single warm near-black ink carrying all text and actions
- brand: Invent fictional brand name, product, and English copy; never use real brand name, logo, trademarks, or product names of the reference site

## TOKENS
- light: `--primary: #290a08`; `--secondary: #810c00`; `--bg-primary: #f6f0e1` (parchment canvas, never pure white); `--bg-secondary: #fffaec` (linen surface); `--text-primary: #290a08`; `--text-secondary: #290a08`; `--border-default: #e5e7eb`; `--accent-link: #fff3cc`; `--paper-white: #ffffff` (`#fefefe`-equivalent for highest surface lift only); semantic `--text-success`, `--text-error`, `--border-error`, `--border-success`; pair light bg with `#290a08` ink, `#290a08` surface with `#ffffff`
- dark: invert cream canvas to warm dark surface and ink text to warm cream under `.dark` and `prefers-color-scheme: dark`, preserving tonal two-tone character, 0px radius, shadowless look
- shape: `--radius-sm: 0px`; `--radius-md: 0px`; `--radius-lg: 0px` (0px on every element); `--shadow-sm: none`; `--shadow-md: none`; `--spacing-gap` plus `--spacing-8` through `--spacing-160` (8px base unit); max-width 1200px centered contained layout (no full-bleed sections); section separation 80-96px pure whitespace; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: `--font-display` Cormorant Garamond or EB Garamond (Jannon Neo substitute, Google Fonts); `--font-base` Lora or Source Serif Pro (Modale Antique substitute, Google Fonts), weight 400/500, tracking -0.01em
- scale: display 120px; heading-lg 80px; heading 48px; heading-sm 32px; subheading-lg 29px; subheading 26px; body 20px; body-sm 18px; display/headings use `--font-display` weight 300, line-height 1.0-1.1, tracking -0.03em (48px+) / -0.02em (20-32px)
- icons: Google Material Symbols only; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: primary order/pricing action is the only filled button (`#290a08` bg, `#ffffff` text, 0px radius, 8px 16px padding); other actions defer to it
- card: `#fffaec` linen surface, 0px radius, no border, no shadow, 48px padding
- other: inline links use `--accent-link` (`#fff3cc`) text color with no underline, never blue

## SECTIONS
- header: omitted as separate bar; continuous `#f6f0e1` parchment canvas top to bottom (visible dark-mode toggle with `aria-pressed` and `aria-label` placed unobtrusively)
- hero: centered display headline (`--font-display` 80-120px weight 300, `#290a08`, tracking -0.03em, line-height 1.0) on `#f6f0e1` parchment canvas, 96-113px vertical padding; no subtitle, no CTA, no decoration (type is the hero)
- features: 3 cards on `#fffaec` linen surfaces, 0px radius, no border/shadow, 48px padding; serif heading + body copy + optional inline link
- how_it_works: 3 steps, magazine-paced, generous whitespace
- testimonials: editorial quotes in serif, `#290a08` ink on cream
- pricing: 3 tiers; primary action is the only filled button (`#290a08` bg, `#ffffff` text, 0px radius, 8px/16px padding); other actions defer
- faq: accessible accordion with keyboard support and ARIA
- cta: centered serif headline + single filled order button
- footer: minimal text-only links in `--font-base` 18px weight 500, `#290a08`, on `#f6f0e1` canvas, 24px top/bottom padding, no background fill, no border-top (whitespace separation only); include secondary links

## DO / DONT
- do: 0px border-radius on every element; establish hierarchy solely through type scale, 80-96px whitespace, and cream/ink contrast; continuous `#f6f0e1` canvas; keep all content within 1200px
- dont: no pure `#ffffff` page background; no shadows, gradients, decorative borders, horizontal rules, or color bands; no blue or underlined inline links; no full-bleed sections; no subtitle, CTA, or decoration in hero
