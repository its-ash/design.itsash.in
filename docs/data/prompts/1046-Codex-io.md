# THEME: Codex.io Visual Style
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: dark, quiet, high-contrast architecture with one electric citrine lime accent (`#e5ff5d`) and one `#eeeeee` cream reversal band; abstract isometric cube and constellation node geometry
- brand: fictional product/brand in English; never use "Codex.io", its logo, trademarks, or product names

## TOKENS
- light: cream reversal band `--color-cream-paper: #eeeeee` with `#111111` headlines and `#9c9c9c` muted copy; general light surface `#fefefe` where near-white needed
- dark: `--color-carbon-black: #111111` (`--bg-primary`, canvas); `--color-graphite: #2b2b2b` (`--bg-secondary`, elevated); `--color-ash: #6e6e6e` (muted surfaces); `--color-bone-white: #f9f9f9` (`--text-primary`); `--color-stone: #9c9c9c` (`--text-secondary`, hairline borders); `--color-smoke: #565656` (subtle dividers, dashed lines); `--color-chalk: #d6d6d6` (card borders); `--color-pure-black: #000000`; `--color-sand: #b7b3a2`; `--color-citrine-signal: #e5ff5d` (`--primary`)
- shape: `--radius-sm: 4px` (interactive/buttons/pills); `--radius-md: 8px` (nav container); `--radius-lg: 12px` (cards); `20px` (decorative); `--radius-pill: 9999px` (only where explicitly specified); no shadows on nav, buttons, or cards (`--shadow-sm`, `--shadow-md` defined); cube outer glow `rgba(229,255,93,0.15) 0 0 40px`; `max-width: 1280px` centered; section vertical padding `80px`; card padding `24px-32px`; element gap `16px-24px`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`; JS strictly for theme toggle persistence and presentational UI (FAQ accordion, modal open/close, loading states) without inserting HTML elements or form-validation/business logic

## TYPOGRAPHY & ICONS
- fonts: Neue Haas Grotesk Text (Google Fonts if available) or `Inter, Söhne, Neue Haas Grotesk Display, system-ui, sans-serif` bound to `--font-base`; OpenType `"kern" on, "liga" on`
- scale: display `80px` w400 lh `0.90` tracking `-0.01em` uppercase; section heading `24px` w500 lh `1.20`; body `16px` w400 lh `1.50` (`max-width: 560px`); nav brand `20px` w500 tracking `+0.027em`; nav links `12px` w500 tracking `+0.027em`; small labels/pills `10px-12px` w500 uppercase tracking `+0.027em` to `+0.032em`
- icons: Google Material Symbols/Icons only (`20px` centered in `40px` node rings, lime or white); no raw inline SVGs, local icons, photography, lifestyle imagery, or human faces

## COMPONENT OVERRIDES
- btn: Citrine Primary `#e5ff5d` fill, `#111111` text, `4px` radius, `12px 24px` padding, `16px` w500 + small left Material icon; Dark Primary `#111111` fill, `#f9f9f9` text, `4px` radius, `12px 24px` padding + small left Material icon; Ghost transparent fill, `1px` border (`#f9f9f9` on dark / `#111111` on light), `12px` w500 uppercase `+0.032em` tracking, `4px` radius, `10px 20px` padding
- card: color-stepped `#2b2b2b` surface, `12px` radius, `1px` `#d6d6d6` border, `24px-32px` padding, no drop shadows; hover `translateY(-2px)`
- other: Citrine Cube: CSS-transformed 3D translucent isometric lime block with internal gradient highlights and `rgba(229,255,93,0.15) 0 0 40px` glow (never flat 2D square); Constellation Diagram: central citrine cube + 12-16 radial node circles (`40px`, `1px` border, `20px` icon) linked by thin dashed `#565656` lines; Feature Pill: uppercase `10px-12px` `+0.032em` tracking `#e5ff5d` text, optional `4px`-radius bg; Split Feature Block: 40% text / 60% visual, `80px` gap

## SECTIONS
- header: transparent on `#111111`, `8px` container radius; left `#f9f9f9` `20px` w500 wordmark; center-right `12px` w500 `#f9f9f9` links (`32px` gap); right Citrine Primary Button
- hero: centered headline-over-cube composition; 3D citrine cube above `80px` uppercase headline + scattered orbiting node icons + Citrine Primary CTA + secondary Ghost CTA
- features: 3 capability cards on dark canvas + Split Feature Block / Constellation Diagram; band rhythm: dark hero -> dark logo cloud -> dark feature -> light reversal -> dark continues
- how_it_works: 3 steps with icons and concise copy
- testimonials: customer quotes with names and roles
- pricing: 3 tiers with feature lists and CTA buttons
- faq: accessible accordion or disclosure pattern
- cta: strong closing headline + primary action
- footer: secondary links, legal links, theme toggle
- extra: Logo Cloud: 2 centered rows of monochrome white fictional logos at `60%` opacity, `48px` col gap, no card bg; Reversal Band (max 1 per page): full-width `#eeeeee` cream bg, `80px` top/bottom padding, large cube clusters at far left/right, centered content stack

## DO / DONT
- do: include citrine cube presence, cube geometry, or constellation pattern implying a center cube on every screen; keep all visuals monochrome white or `#e5ff5d`; ask user instead of generating unrequested JS validation/business logic or extra HTML markup
- dont: use photography or human faces; render citrine cube as flat 2D square; introduce blue, red, purple, or extra lime shades; use pill-shaped buttons except where explicitly specified; add shadows to nav, buttons, or cards; use more than one `#eeeeee` reversal band per page; inject HTML elements from JS
