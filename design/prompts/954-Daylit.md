# THEME: Daylit
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: warm parchment-and-wine fintech aesthetic with lemon-whisper highlights, citrine accents, soft rose-glow gradients, and flat geometric illustrations
- brand: fictional fintech brand, product, and realistic English copy; never use "Daylit" or real trademarks

## TOKENS
- light: `--color-parchment: #fbf9f6` (page canvas; `#fefefe` only where near-white needed); `--color-pure-white: #ffffff` (cards); `--color-wine-ink: #4d1520` (primary text/actions); `--color-midnight-wine: #360912` (inverted dark surface); `--color-lemon-whisper: #faffa7` (banner, highlight fill, accent); `--color-butter-cream: #feffe1` (highlight fill); `--color-blush-rust: #662f3d`; `--color-citrine-pop: #e6b800`; `--color-mauve-ash: #825b63`; `--color-linen-beige: #f2eee7` (muted border); `--color-sandstone: #d3cac3` (muted border); `--color-driftwood: #aaa49f`; `--color-slate-smoke: #717182` (secondary text); `--color-charcoal-ink: #101828`; `--color-dawn-glow: #e9e3d8`; `--color-rose-whisper: #d7a0a0`; `--color-plum-echo: #906c7b`; map to semantic `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success` with contrast pairing
- dark: invert canvas to `#360912` (midnight wine) or darkened parchment; cards to `#4d1520`/`#662f3d` tints; text to `#fbf9f6`/`#faffa7`; borders to `#662f3d`/`#825b63`; preserve warm tone (no cold grays) and contrast pairing; keep `#faffa7` as accent fill only (never text on dark)
- shape: 4px spacing scale (4, 8, 12, 16, 20, 24, 32, 40, 60, 64, 76, 80, 88, 92, 96, 128px); max-width 1200px (24-40px horizontal pad), section gap 80px, card pad 24px, element gap 8px; radius 6px (cards/buttons/inputs/nav links), 13px (illustration panels), 24px (large buttons), 1440px (pill badges only); `--shadow-xl: rgba(77,21,32,0.16) 19px 32px 73px 0px` hero-scale elevation only (plus `--shadow-sm`, `--shadow-md`)
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts Tt Commons Pro (sub Switzer/General Sans/Inter) 400/500/600 (`--font-base`), Geist Mono (sub JetBrains Mono/IBM Plex Mono) 400/500 uppercase pill badges
- scale: 9-85px range; `--text-body-sm: 14px/1.5`, `--text-body: 16px/1.5` (16-18px 400, lh 1.5-1.6, `-0.012em`), `--text-subheading: 22px/1.33`, `--text-heading-sm: 32px/1.2`, `--text-heading: 44px/1.15`, `--text-heading-lg: 56px/1.0`, `--text-display: 76px/0.95` (display 56-85px weight 400, `-0.021em` to `-0.04em`, lh 1.0-1.05); pill badges Geist Mono 12-14px 500 uppercase
- icons: Google Material Symbols/Icons only (including social icons, carets, close `x`); no raw inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Primary filled (`#4d1520` bg, white or `#faffa7` text, 6px radius [24px large], pad 10px 20px or 12px 20px, 16px 500, optional trailing yellow grid/dot icon); Ghost/text (transparent, no border, `#4d1520` or `#717182` 16px 500, optional right chevron)
- card: `#ffffff` bg, 1px `#f2eee7` border, 6px radius, 24px pad (`--shadow-xl` hero-scale only); Testimonial (`#faffa7` or `#feffe1` bg, 1px matching border, 6-13px radius, 20-24px pad, company `#4d1520` 14px 600, quote `#4d1520` 15-16px 400, 32px circular avatar, author 14px 500 `#4d1520`, role `#717182`)
- other: Pill badge (`#faffa7` or `#906c7b` bg, `#4d1520` or white text, 1440px radius, pad 4px 12px or 6px 14px, Geist Mono 12-14px 500 uppercase, optional left `+` icon); Illustration panel (13px radius, `#faffa7`/`#feffe1` fill, flat geometric wine-on-lemon/cream illustrations, optional gradient 3 overlay); Logo bar (`#fbf9f6` bg, "Trusted by" `#717182` left, grayscale/muted logos 40-48px high, 8-10px gaps)

## SECTIONS
- header: optional full-bleed `#faffa7` announcement banner (`#4d1520` 14px centered + right `x` close) + `#fbf9f6` nav bar (64-80px height, optional 1px `#f2eee7` bottom border, logo left, nav links 14-15px 500 `#4d1520` 24-32px gap + carets, right: Login, Capital, filled Book a Demo, theme toggle)
- hero: 2-col split: left text (56-68px 400 `#4d1520` headline, subhead, CTAs) backed by soft gradient 1 glow; right 13px-radius geometric illustration panel (`#faffa7`/`#feffe1`)
- features: 3-col flex row (stack mobile), `#ffffff` cards, 6px radius, 24px pad, Material Symbol icon, title, description
- how_it_works: 3-step horizontal flow (stack mobile) with pill-style numbered badges, title, description, connecting line/arrow
- testimonials: 2-3 warm-tinted cards (`#faffa7`/`#feffe1`) in flex row/wrap with quote, 32px circular avatar, author, role
- pricing: 3 cards; middle tier highlighted via elevated shadow or border accent; tier name, price, features, CTA
- faq: accordion items with `aria-expanded` and keyboard operability
- cta: centered headline, subtext, primary CTA; optional `#faffa7` accent or inverted dark band (gradient 2)
- footer: multi-col links (Product, Company, Resources, Legal), logo, Material Symbol social icons, copyright; optional inverted dark surface
- extra: 3 large-scale atmospheric gradients only (never text/buttons/small UI): (1) hero glow `linear-gradient(51.57deg, rgb(238,143,162) 20%, rgb(255,255,255) 77%)`, (2) footer/CTA `linear-gradient(49deg, rgb(77,21,32) 20%, rgb(179,49,74) 162%)`, (3) illustration overlay `linear-gradient(120deg, rgba(250,255,167,0), rgba(255,187,117,0.4))`; imagery flat geometric illustrations only (no photography, people, or product screenshots)

## DO / DONT
- do: `#4d1520` default text and primary button fill; `#fbf9f6` canvas; 6px radius cards/buttons/inputs, 1440px pills only; weight 400 for display >=44px; `--shadow-xl` on hero-scale cards only; `#faffa7` as decorative accent fill; left-align body copy; flat geometric illustrations only
- dont: no cold grays (`#e5e7eb`, `#f3f4f6`, `#6b7280`); no 8px/12px radius on cards/buttons; no 600/700 on body or headings (max 600 emphasis); no pure `#000000` text; no drop shadows on buttons/nav/small UI; no blue/green/standard status colors (use opacity, position, single brand hue); no `#faffa7` as text on dark surfaces; no centered body paragraphs >2 lines; no photography/people/screenshots; no "Daylit" trademarks
