# THEME: Hatch
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Tactile cream-paper creative agency aesthetic; zero shadows; depth exclusively from cream/white contrast + 1px black borders; hand-drawn mint highlight swashes behind 1-2 headline keywords; asymmetric pastel confetti dots; serif display paired with clean grotesque body.
- brand: Invent an original fictional creative-agency brand name, product name, and all English copy; NEVER use "Hatch", its logo, trademarks, or product names anywhere.

## TOKENS
- light: `--color-cream-paper:#f5f4f0` (canvas; `#fefefe` for near-white tokens, never pure white canvas); `--color-pure-white:#ffffff` (card/button surfaces); `--color-ink-black:#000000` (primary text, 1px hairline borders, icon strokes); `--color-charcoal:#222222` (body text, secondary headings); `--color-slate:#333333` (nav text, subdued labels); `--color-fog:#dddfe2` (subtle link underlines, dividers); `--color-mint-splash:#99ffcc` (primary CTA fill, headline highlight swashes, active nav emphasis); `--color-plum-ink:#160042` (deep accent, dark surface text, illustration fills); `--color-aubergine:#26153f` (outlined action border, dark button outline variant); `--color-sky-pop:#7bbbff`, `--color-bubblegum:#ff99cc`, `--color-peach-pop:#ffcc99` (decorative illustration strokes, confetti dots, small accent chips).
- dark: Provide `@media (prefers-color-scheme: dark)` and `.dark`; adapt cream canvas to dark plum/ink surface (`#160042` or `#26153f`-adjacent) and white cards to dark elevated surface while keeping 1px borders and light/dark contrast pairing.
- shape: `--radius-sm:4px`; `--radius-md:12px` (buttons); `--radius-lg:16px` (cards); `--radius-xl:40px`; `--radius-pill:9999px` (nav pill CTA); `--shadow-sm:none`, `--shadow-md:none` (strictly zero drop shadows); max-width 1200px centered; section gap 96px; `--spacing-gap:24px`; card padding 28-40px; BEM naming.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts DM Serif Display (700 only, `--font-recoleta` sub for Recoleta) for headlines/display >=24px; Inter (400, 700, `--font-base` / `--font-lota` sub for Lota Grotes Que Alt) for body/UI and <24px text.
- scale: `--text-caption:14px` (lh 1.5); `--text-body:18px` (lh 1.5+); `--text-subheading:24px` (lh 1.3); `--text-heading-sm:32px` (lh 1.2, ls -0.9px); `--text-heading:48px` (lh 1.1, ls -1.34px); `--text-heading-lg:64px` (lh 1.1, ls -1.79px); `--text-display:84px` (lh 1.05, ls -2.35px); `--text-hero:151px` (lh 1.0, ls -4.23px, equiv -0.028em).
- icons: Google Material Symbols/Icons only; no inline SVGs or local icon files.

## COMPONENT OVERRIDES
- btn: Mint CTA (`#99ffcc` bg, `#000000` text, 1px solid `#000000`, 12px radius, pad 10px 16px, Inter 700 18px); Dark Outline (transparent bg, 1px solid `#000000` or `#26153f`, 12px radius, pad 10px 16px, `#000000` Inter 700); Pill Nav CTA (9999px radius, `#99ffcc` bg, 1px solid `#000000`, pad ~6px 16px, Inter 700). Always pair Mint CTA on left with Dark Outline companion on right (12px gap).
- card: `#ffffff` bg, 1px solid `#000000` border, 16px radius, 28-40px padding, zero shadow; hover `translateY(-2px)` only (no shadow).
- other: Mint highlight swash (max 1-2 keywords/headline; irregular oval, ~8px horiz pad/side, ~70% cap height, `#99ffcc` fill, no stroke/shadow, -3deg to 3deg rotation, behind text covering x-height/lower cap); Confetti dots (6-12px filled circles in `#ff99cc`, `#7bbbff`, `#ffcc99`, `#99ffcc`, 4-8 per hero/section, varied size/color, asymmetric, non-clustered); Mascot (blue speech bubble with pink headphones in lower-left hero).

## SECTIONS
- header: Transparent/cream nav bar; left fictional wordmark DM Serif Display 700 24px; center Inter 400 14-18px links (~22px horiz pad); right Mint pill CTA; non-sticky, no mega-menu, no shadow.
- hero: Full-bleed `#f5f4f0` cream canvas; centered DM Serif Display 700 84-151px headline with mint swash behind 1-2 keywords; Inter 400 18px subtext (max-width 600px centered); Mint filled + Dark outline button pair (12px gap); 4-8 scattered confetti dots; lower-left mascot (blue speech bubble + pink headphones).
- features: 3 white cards (1px black border, 16px radius, 32px pad, centered Material icon, zero shadow), flex row to column on mobile.
- how_it_works: 3 numbered steps with Material icons, DM Serif Display titles, Inter descriptions.
- testimonials: White cards (1px black border, 16px radius, zero shadow) with quote and Google Icon avatar placeholder (no photos).
- pricing: 3 tier cards; middle tier emphasized with `#99ffcc` mint accent border or highlight; feature lists, price, CTA per tier.
- faq: Keyboard-accessible accordion (`aria-expanded`), smooth CSS transitions, no JS validation beyond toggle.
- cta: Centered DM Serif Display headline with mint swash, short copy, Mint filled CTA + Dark outline companion.
- footer: Minimal flex layout with secondary links and fictional brand wordmark.

## DO / DONT
- do: Enforce zero shadows across all elements; reserve `#99ffcc` strictly for buttons and highlight swashes; rotate `#7bbbff`, `#ff99cc`, `#ffcc99` across decorative roles; left-align body paragraphs >3 lines (max-width 600px); use DM Serif Display 700 >=24px only and Inter <24px.
- dont: No box-shadow/drop-shadow anywhere; no `#99ffcc` as card/large surface fill; no sky/peach/pink on buttons; no Recoleta/DM Serif Display below 24px; no pure `#000000` large filled shapes (strokes/text/outlines only); no centered body paragraphs >3 lines; no real "Hatch" branding.
