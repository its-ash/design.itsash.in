# THEME: Flatfile
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: crisp editorial data-tooling aesthetic layering Parchment hero wash, Paper white, and Linen surfaces with Midnight Ink / Obsidian pills and rare Source Serif 4 quote accents
- brand: fictional data-tooling brand, product, and English editorial copy; never use "Flatfile", its logo, trademarks, or product names

## TOKENS
- light: `--color-midnight-ink: #090b2b`; `--color-obsidian: #151515`; `--color-graphite: #1b1b1e`; `--color-charcoal: #262626`; `--color-steel: #808080`; `--color-silver: #aaaaaa`; `--color-fog: #d7d7d7`; `--color-mist: #e5e7eb` (dividers, borders); `--color-parchment: #e5ebd3` (hero canvas wash only); `--color-linen: #f8f8f8` (card/section surface); `--color-paper: #fefefe` (near-white surface); `--color-slate-link: #8c8c8c`; map to `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success` with contrast pairing
- dark: invert light/dark surfaces and text seamlessly preserving contrast pairing (`#8c8c8c` link hover inverts to white on dark)
- shape: `--radius-sm: 8px` (tags), `--radius-md: 12px` (cards), `--radius-lg: 99px` (nav, buttons); `--shadow-sm: 0 1px 2px rgba(9,11,43,0.04)`, `--shadow-md: 0 8px 24px rgba(9,11,43,0.08)` (only 2 allowed shadows, otherwise shift surface tone one step); 8px base spacing (8, 16, 24, 32, 40, 64, 88, 112, 120px), `--spacing-gap: 16px`, max-width 1200px, section gap 64-88px (88px top pad on new sections), card pad 24-32px, element gap 16px
- motion: `--transition-fast: 150ms ease`, `--transition-normal: 250ms ease`, `--ease-standard: cubic-bezier(0.4,0,0.2,1)`, `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts Inter 400-500 (`--font-flatfile-diatype` / `--font-base`, Flatfile Diatype sub), Source Serif 4 (`--font-source-serif-4`, testimonial hero quotes only), Space Grotesk (`--font-sharp-grotesk`, Sharp Grotesk sub)
- scale: Display/H1 Inter 60px weight 400, `-1.92px` tracking, `#090b2b`; Quotes Source Serif 4 38px italic weight 400, `-1.14px` tracking, `#1b1b1e`; Prices Inter 38px weight 400, `-1.14px` tracking, `#090b2b`; Subtext `#8c8c8c` 18px 400; Card/tab titles 16-22px weight 500 `#1b1b1e`; Body 14-16px `#1b1b1e`; Stats 22px `#1b1b1e` + 12px `#aaaaaa` caption; never looser than `-0.0050em` tracking or bolder than 500 for display
- icons: Google Material Symbols/Icons only; colored file-type icons permitted strictly on white surface; no raw inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Primary CTA (`#151515` pill, 99px radius, white text, Inter 16px 500, pad 12px 24px); Secondary CTA (`#e5ebd3` pill, 99px radius, `#090b2b` 16px 500, pad 12px 24px, hero zone only); 40px circular arrow buttons (1px `#e5e7eb` border)
- card: Linen `#f8f8f8`, 12px radius, 1px `#e5e7eb` border, 24-32px pad; Hero floating product cards (white/`#fefefe`, 12px radius, 1px `#e5e7eb` border, subtle shadow, file rows with colored type icons + `.xlsx`, `.ndtx`, `.json` extension tags)
- other: Obsidian `#151515` pill tab bar (99px radius, 8px pad, white 14-16px 400 labels, active 500, `#262626` hairline dividers)

## SECTIONS
- header: sticky floating white pill bar (99px radius, centered with margin, 1px `#e5e7eb` border): logo, ghost links (`#1b1b1e` 16px 400 -> `#090b2b` hover), divider, "Log in" text link, dark CTA pill, theme toggle
- hero: full-bleed `#e5ebd3` Parchment wash; centered H1 (Inter 60px 400, `-1.92px` tracking, `#090b2b`), optional subtext (`#8c8c8c` 18px 400), optional dark CTA pill; bottom-anchored floating white product cards showing file rows + extension tags
- features: 3 Linen `#f8f8f8` cards on white (12px radius, 1px `#e5e7eb` border, 24-32px pad); chromatic icon on white, title Inter 16-22px 500 `#1b1b1e`, body 14-16px `#1b1b1e`; hover `translateY(-2px)`
- how_it_works: 88px section pad; 3 steps via `#151515` pill tab bar + centered single-column supporting copy below
- testimonials: single full-width Linen card (12px radius, 1px `#e5e7eb` border, 32px pad); top row author + role (`#1b1b1e` 16px) left, customer logos right; center italic quote Source Serif 4 38px 400 `-1.14px` `#1b1b1e`; bottom 2 metric stats (22px `#1b1b1e` + 12px `#aaaaaa` caption) + 40px circular arrow buttons right
- pricing: 3 Linen cards on white (12px radius, 1px `#e5e7eb` border, 24-32px pad); price Inter 38px 400 `-1.14px` `#090b2b`, feature list, CTA pill; middle tier emphasized via surface shift (no shadow)
- faq: accordion on white; question `#1b1b1e` 16-22px 500, answer 14-16px, `#e5e7eb` hairline dividers
- cta: centered, 88px top pad; H1 Inter 60px 400 `-1.92px` `#090b2b`, subtext `#8c8c8c` 18px, centered dark CTA pill
- footer: `#151515` Obsidian band; flat un-underlined `#8c8c8c` 14-16px links (white hover on dark), grouped secondary links, `#262626` thin dividers
- extra: single full-bleed atmospheric gradient band (`#5a7a72` dusty teal-green left to `#c89148` warm amber-orange right) with zero text/interactive overlay between major sections to break parchment/white rhythm

## DO / DONT
- do: `#151515` 99px pill CTAs; 60px Inter 400 `-1.92px` display headings (max 500); `#e5e7eb` structural dividers; Source Serif 4 solely for testimonial quotes; layer canvas Parchment -> Paper -> Linen; 88px section top pad; max-width 1200px centered
- dont: no secondary chromatic brand color (`#090b2b` only); no box-shadows to separate cards (except the 2 defined shadows); no chromatic body text (`#1b1b1e` or `#090b2b` only); no rectangular buttons; no chromatic bg behind chromatic icons; no tracking looser than `-0.0050em`; no `#e5ebd3` wash outside hero; no "Flatfile" assets
