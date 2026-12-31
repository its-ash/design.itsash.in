# THEME: Pravah
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: warm parchment canvas, aubergine-black full-bleed inversion band, single-family grotesque, pointillist/technical flat printed aesthetic
- brand: fictional brand, product, and realistic English copy; never use "Pravah", its logo, trademarks, or product names

## TOKENS
- light: `--color-parchment: #f3f1ed` (page canvas; never pure white default); `--color-pure-white: #fefefe` (cards, badges, inset panels); `--color-ink-black: #181011` (primary text, default borders, nav strokes, structural outlines); `--color-charcoal: #222222` (secondary headings, heavier text); `--color-aubergine-black: #302023` (full-bleed dark-section bg only); `--color-ash: #aaaaaa` (muted text, inactive states, lighter borders); `--color-dim: #666666` (captions, timestamps, tertiary metadata); `--color-bone: #d8d4d4` (hairline borders, illustration fills, low-emphasis dividers); map to `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success` with dark-on-light contrast pairing
- dark: invert parchment canvas to deep warm dark (`#1a1614`); lift text to light tones; keep `--color-aubergine-black: #302023` sections as the lightest dark band; preserve light-on-dark contrast pairing
- shape: `--radius-sm: 4px`, `--radius-md: 4px`, `--radius-lg: 4px`, `--radius-pill: 100px` (primary CTAs only); `--shadow-sm`, `--shadow-md` reserved solely for glass notification cards (`0 4px 20px rgba(0,0,0,0.15)` + `backdrop-filter: blur(8px)`); flat depth via surface shifts + 1px borders; 8px spacing scale (`--spacing-8` to `--spacing-160`: 8, 16, 24, 32, 48, 64, 80, 96, 112, 160px); max-width 1200px, section gap 64px, card padding 24px, element gap 8px
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-base` Inter via Google Fonts (ABCfavorit Book substitute); single grotesque family only; OpenType `"ss04" on, "ss11" on` globally on all text; weight 400 for body and most display, 700 strictly for emphasis lines, nav, and specific heading accents
- scale: `--text-caption: 12px`, `--text-body-sm: 14px`, `--text-body-lg: 17px`, `--text-subheading: 20px`, `--text-heading-sm: 28px`, `--text-heading: 32px`, `--text-heading-lg: 40px`, `--text-display: 48px`; letter-spacing `-0.02em` on text >=28px, `0.10em` on uppercase labels/badges <=12px
- icons: Google Material Symbols/Icons; CSS-drawn diamond shapes (8px nav diamond, 3x3 or 4x4 grid of 8-10px Ash `#aaaaaa` diamonds); no raw inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Pill CTA (100px radius, always outlined ghost, 1px `#181011` border on transparent fill, 15px weight 400 `#181011` text, pad 8px 20px, no fill state); Square Outlined (4px radius, 1px `#181011` border, pad 4px 16px, 14-15px weight 400)
- card: Feature (`#fefefe` fill, 4px radius, 1px `#d8d4d4` border, 24px pad); Alert/status (`#fefefe` fill, 4px radius, 1px `#d8d4d4` border, 16px pad, max-width 280px, uppercase badge 2px 8px pad / 12px 400 `#181011` / 0.10em tracking / 4px radius, title 14px 700 `#181011`, explanation 12px 400 `#aaaaaa`); Hero glass alert (semi-transparent white, 4px radius, 12px pad, 14px 700 titles, `0 4px 20px rgba(0,0,0,0.15)`, `backdrop-filter: blur(8px)`)
- other: uppercase tracked label pattern (12px, `0.10em` tracking, 2px 8px pad, 4px radius) for all section classifications/status tags; 4px input radius; separate dark-section list items with 1px `#181011` dividers at 30% opacity instead of extra vertical padding

## SECTIONS
- header: `#f3f1ed` Parchment bg, no fill, 1px `#d8d4d4` bottom border, 64px height; left 8px diamond + fictional brand (15px 400 `#181011`); center nav links (Problem, Technology, Team; 14px 400 `#181011`, 12px gap); right outlined pill CTA "Get In Touch" (100px radius, 1px `#181011`, 8px 20px pad, 15px) + theme toggle
- hero: 2-col split: left 45% on `#f3f1ed` (intro line 28-32px 400 `#aaaaaa`, e.g., "The grid is at its limits."; headline 40-48px 400 `#181011` `-0.02em` tracking; outlined pill CTA "Get In Touch"); right 55% full-bleed dark power infrastructure visual rendered as white dot-matrix pattern on `#302023` Aubergine Black bg with 2 overlaid glass notification cards
- features: `#f3f1ed` bg, 64px section pad; uppercase "FEATURES" label badge above; 3 equal cards in a row (stack mobile), `#fefefe`, 4px radius, 1px `#d8d4d4` border, 24px pad, 3x3 or 4x4 diamond grid icon (8-10px `#aaaaaa` diamonds), heading 20px 700 `#181011`, body 14-15px 400 `#222222`
- how_it_works: `#f3f1ed` bg; 3 steps in a row with numbered indicator (diamond grid icon or simple numeral), heading 20px 700, body 14-15px 400, separated by 1px `#d8d4d4` dividers or generous gaps
- testimonials: `#f3f1ed` bg; 2-3 cards (`#fefefe`, 4px radius, 1px `#d8d4d4` border, 24px pad), quote 15px 400 `#222222`, author 14px 700 `#181011`, role 12px 400 `#aaaaaa`
- pricing: `#f3f1ed` bg; 3 cards in a row (`#fefefe`, 4px radius, 1px `#d8d4d4` border, 24px pad); middle tier emphasized via subtle tonal shift or thicker `#181011` border (never `#302023` card band); tier name 14px 700 uppercase tracked, price 40px 400 `#181011`, feature list 14px 400, pill or square outlined CTA
- faq: `#f3f1ed` bg; accordion items with question 17px 700 `#181011`, answer 15px 400 `#222222`, 1px `#d8d4d4` dividers
- cta: single full-bleed `#302023` Aubergine Black inversion band; white heading 40px 400, `#aaaaaa` body 15px 400, centered white-border/text outlined pill CTA
- footer: `#f3f1ed` bg, 1px `#d8d4d4` top border; multi-col fictional brand, secondary links (Problem, Technology, Team, Privacy, Terms) 14px 400 `#181011`, copyright 12px 400 `#aaaaaa`

## DO / DONT
- do: apply `"ss04" on, "ss11" on` globally; `-0.02em` tracking >=28px and `0.10em` uppercase <=12px; keep warm-neutral palette; build depth via tone shifts + 1px borders; recreate diamond/wireframe visuals with CSS shapes or Material Symbols
- dont: no chromatic accents (no blue/green/red); no shadows on cards/buttons (glass alert exception only); no multiple font families; no 700 weight for body/long-form copy; no `#302023` on inline/small elements (at most 1 full-bleed section); no gradients on text/buttons/bgs; no radius >8px on cards/containers (only 100px pill CTA); no raw inline SVGs; no "Pravah" assets
