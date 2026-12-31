# THEME: Grove AI
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: monochrome editorial serif + grotesque/mono paired with single Forest Grove green accent, documentary imagery, subtle hairline shadows
- brand: fictional brand, product, category, and English copy; never use "Grove AI", "Grace", "Meet Grace", or real trademarks/logos

## TOKENS
- light: `--primary: #0b835c` (Forest Grove green accent); `--secondary: #1c2b27`; `--bg-primary: #ffffff` (spec canvas, prefer `#fefefe` for card-internal bgs); `--bg-secondary: #eff1f6` (Mist Gray); `--text-primary: #1c1c1e`; `--text-secondary: #303033`; `--text-muted: #676768`; `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success` with dark-on-light contrast pairing
- dark: invert light surfaces and text seamlessly under `@media (prefers-color-scheme: dark)` and `.dark`, keeping contrast pairing in every theme
- shape: `--radius-sm: 8px`, `--radius-md: 12px` (tight), `--radius-lg: 20px`, `--radius-xl: 24px` (cards), `--radius-pill: 9999px` (pills; nothing 14-18px); `--shadow-subtle`, `--shadow-subtle-2`, `--shadow-subtle-3`, `--shadow-subtle-4` (max 1-2px blur, hairline halos only); 4px scale `--spacing-4` to `--spacing-96`; max-width 1200px, section gaps 80px+, card padding 24px, element gap 10px
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts Libre Caslon Text (display serif), Geist (`--font-base`, body/interface), Geist Mono (monospace)
- scale: Hero H1 Libre Caslon Text 92px weight 400, line-height 1.2, letter-spacing `-0.011em` (first word `#1c1c1e`, single brand word `#0b835c`); stat numbers Geist 40px weight 600 `#1c1c1e`; body/captions Geist 14px `#303033` (body copy left-aligned, capped ~520px); small-caps labels Geist 12px uppercase `0.1em` tracking (`#0b835c` or `#676768`); announcement banner Geist 12-14px
- icons: Google Material Symbols/Icons only (line-based minimal icons colored `#0b835c`); no raw inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: canonical CTA pair, `9999px` pill radius: Filled Dark (`#1c1c1e` fill, white text, inset white highlight + 1px outer shadow) and Outlined (transparent, `#1c1c1e` border); never use `#0b835c` as solid button fill
- card: Stat card (`#eff1f6` fill, 20px radius, 24px pad; proof-point formula: small-caps `#0b835c` label -> `#0b835c` directional icon -> Geist 40px 600 `#1c1c1e` number -> single-line Geist 14px `#303033` caption); Testimonial card (white, 20px radius, 32px pad, hairline shadow `0 0 1px rgba(0,0,0,0.35)` + `0 1px 2px rgba(0,0,0,0.25) inset`)
- other: Announcement pill (transparent, 1px `#0b835c` border, `9999px` radius, Geist 12px uppercase `0.1em` tracking, `#0b835c` text, 8px 16px pad); reduced-contrast grayscale logo strips

## SECTIONS
- header: Top announcement banner (dark green strip, white text, Geist 12-14px, 4px vertical pad, centered single line + trailing arrow) + sticky white nav bar (subtle bottom border, 16px vertical pad, logo left, nav links, ghost pill "Sign In" right, theme toggle)
- hero: announcement pill, Libre Caslon Text 92px headline with single `#0b835c` brand word, subhead max 520px, 2-col split with canonical CTA pair left and floating product mockup card right
- features: 3 cards, `#eff1f6` Mist Gray surface, 20px radius, 24px pad
- how_it_works: 3 steps
- testimonials: carousel cards (white, 20px radius, 32px pad, hairline shadow)
- pricing: 3 tiers
- faq: FAQ section
- cta: centered canonical CTA pair
- footer: secondary links

## DO / DONT
- do: reserve `#0b835c` strictly for brand word in serif headlines, small-caps labels, and icon/directional accents; keep shadows max 1-2px blur hairline halos; left-align body copy capped ~520px; use documentary/human-centered imagery and reduced-contrast grayscale logo strips
- dont: no extra accent colors beyond monochrome + `#0b835c`; never use `#0b835c` for solid button fills or large backgrounds; no radii 14-18px; no raw inline SVGs; never mention "Grove AI" or "Grace"
