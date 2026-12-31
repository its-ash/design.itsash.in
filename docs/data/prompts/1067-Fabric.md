# THEME: Fabric (Editorial Manuscript)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: editorial-manuscript literary software aesthetic; 98% achromatic newsprint/press-black canvas, `1px` black hairline borders, light-weight serif display headings, soft electric-violet glow halos behind tilted UI artifacts
- brand: fictional brand, product, and copy; forbid "Fabric", its logo, trademarks, or product names; BEM naming

## TOKENS
- light: default theme; `--color-electric-violet: #1100ff` (glow halos, focus rings, card shadow tints only); `--color-ink-violet: #19154e` (link text, ghost borders); `--color-press-black: #0a0a0a` (`--primary`, `--text-primary`, sole filled btn bg); `--color-carbon: #000000` (`--border-default`, `1px` structural borders); `--color-paper-white: #fefefe` (`--bg-primary`, never pure `#ffffff`); `--color-newsprint: #f3f3f3` (`--secondary`, `--bg-secondary`); `--color-graphite: #666666` (`--text-secondary`); `--color-slate: #333333`; `--color-pewter: #404040`; `--color-ash: #b3b3b3`; `--color-smoke: #737373`; `--color-gold: #fff500` (5 rating stars); `--text-success`/`--text-error`/`--border-error`/`--border-success` defined for both themes
- dark: `@media (prefers-color-scheme: dark)` + `.dark` override maintaining contrast pairing and 98% achromatic restraint with violet glow accents only
- shape: `--radius-sm: 8px` (buttons, nav); `--radius-md: 16px` (cards, testimonials); `--radius-lg: 24px` (large feature cards); `40px` radius (pills/badges only); `--shadow-subtle: rgba(0,0,0,0.1) 0px 1px 1px 0px, rgba(0,0,0,0.05) 0px 2px 4px 0px`; `--shadow-violet-glow: rgba(17,0,255,0.15) 0px 0px 40px 0px`; `--spacing-gap: 10px`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`
- motion: `--transition-fast: 150ms ease`, `--transition-normal: 250ms ease`, `--ease-standard: cubic-bezier(0.4,0,0.2,1)`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Inter', system-ui, sans-serif` (400 body, 500 UI labels, 600 buttons; never `>600` in UI); `--font-display: 'Cormorant Garamond'` weight 300 (Google Font substitute for GT Alpina Light); `--font-manrope: 'Manrope', sans-serif`
- scale: `--text-caption: 11px` (annotation pill labels Inter 500); `--text-body: 16px` (body strictly `15-18px`); `--text-body-lg: 18px`; `--text-subheading: 28px` (feature H3 `32px` serif 300); `--text-heading: 52px`; `--text-display: 80px` (serif 300, `-1.6px` / `-0.02em` tracking, `#0a0a0a`, scales `80px -> 52px -> 32px` mobile); rating row `15px` Inter 400; nav/btn `15-16px` Inter 600
- icons: Google Material Symbols (search, menu, star, chevron); no inline SVGs/local icon files

## COMPONENT OVERRIDES
- btn: `.btn-primary` (`#0a0a0a` bg, white text, `8px` radius, Inter 600 `15-16px`, `10px 12px` pad, `--shadow-subtle`; sole filled surface); `.btn-ghost` (no fill, `#19154e` text + `1px` `#19154e` border, `8-16px` radius, underlined by default)
- card: `16px` radius (`24px` large feature cards), `24px` feature padding, optional `1px` `#000000` border, `--shadow-subtle` on testimonials
- other: Annotation Markers (`8-12px` violet/coral circles + adjacent `40px`-radius pill labels `11px` Inter 500 white on colored bg); tilted hero preview cards (`-5deg` to `+5deg`, z-layered, rounded colored rectangles acceptable stand-ins, zero lifestyle photography); JS limited to theme toggle, mobile nav, FAQ accordion, smooth anchor scroll (ask before adding validation/modal/helper JS)

## SECTIONS
- header: nav with `8px` radius elements; collapses to Material hamburger icon on mobile
- hero: `#fefefe` bg, centered stack (max-w ~800px); rating row (`15px` Inter 400 + 5 `#fff500` stars) above `80px` weight 300 serif H1 (`#0a0a0a`, `-1.6px` tracking) + `16-18px` `#666666` subtext; `.btn-primary` + `.btn-ghost`; floating cluster of tilted (`-5deg` to `+5deg`) product preview cards with `--shadow-violet-glow` halo behind
- features: 3 cards (`#fefefe`, `16-24px` radius, optional `1px` `#000000` border, `24px` pad, `32px` serif 300 H3, `16px` `#666666` body, bottom `#19154e` link with `1px` underline)
- how_it_works: 3 numbered steps, serif titles, Inter descriptions, `1px` `#000000` hairline separators
- testimonials: `16px` radius `#fefefe` cards with `--shadow-subtle`, quote, author, role, avatar placeholder circle
- pricing: 3 tiers (name, price, feature list, CTA); highlight middle tier via subtle border emphasis + `.btn-primary`, others use `.btn-ghost`
- faq: keyboard-accessible accordion (questions Inter 500, answers Inter 400 `#666666`, CSS transitions)
- cta: centered serif headline, supporting text, `.btn-primary` + `.btn-ghost`
- footer: `1px` `#000000` hairline top border, secondary links Inter 400/500 `#666666` hovering to `#0a0a0a`

## DO / DONT
- do: `#0a0a0a` as sole filled button surface; `1px` `#000000` structural borders; `#19154e` for all links (1px underline) and ghost borders; 98% achromatic palette with `#1100ff` strictly as glow/focus/shadow tint; serif 300 display `52-80px`
- dont: `#1100ff` as filled btn bg or body text; sans-serif for hero H1; heavy drop shadows; new chromatic colors; `40px` radius on cards; body text `<15px` or `>18px`; Inter weight `>600` in UI; blue links; lifestyle photography
