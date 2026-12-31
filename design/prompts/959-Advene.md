# THEME: Advene Editorial Fashion
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: light editorial warm-parchment fashion spread; paired roman and italic serif headings, monospace micro-labels, coarse halftone editorial imagery, depth via surface color shifts only
- brand: invent fictional brand name, product, and English copy; never use "Advene", its logo, trademarks, or product names

## TOKENS
- light: `--primary:#66040c` (oxblood); `--secondary:#9a9260` (olive khaki); `--bg-primary:#dfe0db` (parchment stone); `--bg-secondary:#eeefea` (bone white); `--text-primary:#000000`; `--text-secondary:#3c3c3b`; `--text-success`; `--text-error`; `--border-default:#000000`; `--border-error`; `--border-success`; `--bg-white:#ffffff` (`#fefefe` where near-white needed); `--bg-buttercream:#f7dc99`; `--bg-sage:#c1c19f`; `--text-ash:#808080`; `--cobalt:#007aff`
- dark: invert surfaces and text under `@media (prefers-color-scheme: dark)` and `.dark` with contrast pairing enforced
- shape: `--radius-sm:20px`; `--radius-md:20px`; `--radius-lg:41px`; `--shadow-sm`/`--shadow-md` minimal/none (no drop shadows on cards, buttons, nav); cards/images sharp-cornered (`0px` radius); interactive radii only (`20px` buttons/links, `41px` primary hero CTA pill); non-hero max-width `1440px`; section gaps `80-120px`; `--spacing-gap`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Lora',serif` (Google Font substitute for Signifier, weights 400 and italic 400); `--font-mono:'JetBrains Mono',monospace` (Google Font substitute for Pitch, weights 400, 700); `--font-ui:system-ui`
- scale: `--text-caption:11px` (lh 1.7, ls `0.7px` / 0.064em mono micro-labels); `--text-body-sm:14px` (lh 1.67); `--text-body:18px` (lh 1.5); `--text-subheading:24px` (lh 1.3); `--text-heading-sm:28px` (lh 1.2, ls `0.5px`); `--text-heading:36px` (lh 1.15, ls `0.8px`); pair roman and italic within single headings
- icons: Google Material Symbols via Google Fonts

## COMPONENT OVERRIDES
- btn: primary hero CTA `41px` pill radius; secondary outlined `20px` radius (`#007aff` cobalt border, transparent bg); arrow link 14px serif carbon + `→` (no underline default, underline/color shift hover)
- card: `0px` radius, subtle border, `#eeefea`/`#ffffff` surface bg, no drop shadow
- other: buttercream (`#f7dc99`) announcement bar ~36px, centered 11px tracked mono copy, right-aligned `×` close; vertical side tab on right edge ~30px wide, rotated "Discover" in 11px mono, oxblood (`#66040c`) on parchment (`#dfe0db`); warm-toned coarse halftone dot effect on editorial images only (not product shots)

## SECTIONS
- header: `#ffffff` bg, 1px carbon bottom border, ~60px height; left links (Shop, About) 14px serif; centered spaced-caps wordmark ~18px; right utility (Account, currency, Cart) 14px; graphite text; buttercream announcement bar above; right-edge rotated "Discover" side tab
- hero: full-bleed `100vh` 50/50 split with overlaid `41px` pill CTA bottom-left
- features: 3 sharp-cornered cards (`0px` radius)
- how_it_works: 3 steps
- testimonials: editorial customer quotes
- pricing: 3 tiers
- faq: expandable questions
- cta: final CTA
- footer: footer with secondary links

## DO / DONT
- do: pair roman and italic serif within single headings; apply warm coarse halftone dot pattern to editorial images only; layer depth via surface color shifts (`#dfe0db`, `#eeefea`, `#c1c19f`, `#f7dc99`, `#ffffff`); write all user-facing copy in English
- dont: no drop shadows on cards, buttons, or nav; no rounded corners on cards or images (`0px`); no halftone treatment on product shots
