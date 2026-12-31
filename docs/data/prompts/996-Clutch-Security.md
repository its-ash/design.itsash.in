# THEME: Clutch Security Style
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: gallery-white minimalism; B2B security/SaaS; monochrome Canvas surfaces with Obsidian fills and single-use Electric Cobalt accent
- brand: fictional B2B security/SaaS brand; invent original brand name, product name, tagline, and English copy; never use "Clutch Security", its logo, trademarks, or product names; no lorem-ipsum

## TOKENS
- light: default; `--color-electric-cobalt: #004dff` (primary action accent, single-use per page); `--color-periwinkle-wash: #d9e4ff`; `--color-lavender-veil: #e6c5f7`; `--color-obsidian: #000000` (primary text, button fills); `--color-graphite: #6e6e6e` (secondary text); `--color-stone: #c9c9c9`; `--color-ash: #d9d9d9`; `--color-pewter: #dfdfdf` (secondary borders); `--color-slate-mist: #e5e7eb` (primary hairline borders); `--color-fog: #f9fafb` (subtle section lift); `--color-canvas: #ffffff` (dominant page/card bg); secondary near-white rule: use `#fefefe` instead of `#ffffff`; semantic aliases (`--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`) contrast-paired
- dark: `@media (prefers-color-scheme: dark)` + `.dark` class; canvas `#0a0a0a`; fog `#141414`; accent `#004dff`; text `#f5f5f5` / `#a0a0a0`; borders `#2a2a2a`
- shape: max-width `1200px` centered; section gap `80px` (`--spacing-80`); card padding `24px`; `--spacing-gap: 16px`; base unit `8px`, scale `8, 16, 24, 32, 40, 48, 64, 72, 80, 88, 96` (`--spacing-8` to `--spacing-96`); radius `--radius-sm`/`--radius-md: 6px` (cards, badges, inputs, buttons), `--radius-lg: 80px` (illustration); only shadow `--shadow-sm: rgba(0,0,0,0.16) 0px 2px 6px 0px`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-display`: Space Grotesk (Google Fonts, PP Radio Grotesk substitute; weights 400, 500, 600); `--font-base`: Inter (Google Fonts; weights 400, 500, 700); signature mixed-weight display headlines (1-2 key words 600, supporting words 400; never bold entire sentence)
- scale: `--text-caption: 10px/1.3/0.16em`; `--text-body: 16px/1.5/-0.02em`; `--text-subheading: 20px/1.4/-0.01em`; `--text-heading-sm: 26px/1.3/-0.01em`; `--text-heading: 38px/1.2/-0.01em`; `--text-heading-lg: 56px/1.1/-0.01em`; `--text-display: 68px/1.1/-0.01em`; nav/btn Inter `14px` 500; hero/testimonial subtext Inter `17px`
- icons: Google Material Symbols (outlined); forbid raw inline SVGs and local icon files

## COMPONENT OVERRIDES
- btn: `6px` radius, `10px/20px` padding, Inter `14px` 500; Filled Black (Primary): `#000000` bg, `#ffffff` text; Electric Cobalt (Brand Accent): `#004dff` bg, `#ffffff` text (max 1 per page); Outlined Action: transparent, `1px #000000` border/text, carries `→` glyph; Pill Connector: `#ffffff` bg, `1px #dfdfdf` border, `#000000` text, `6px` radius, `6px/14px` padding, Inter `14px`
- card: `#ffffff` fill, `1px #dfdfdf` border, `6px` radius, `24px` padding; hover `translateY(-2px)` + `--shadow-sm` shift
- other: Status Badge pill: `#f9fafb` bg, `#6e6e6e` text, `6px` radius, `4px/10px` padding, uppercase Space Grotesk `12px` 500, tracking `0.12em`; optional footer newsletter input and demo-booking modal

## SECTIONS
- header: sticky `#ffffff` bar, no border/shadow; left wordmark + mark (`#000000`); center Inter `14px` links (Platform, Solutions, Use Cases, Resources, Company) with `24-32px` gaps; right Filled Black CTA + theme toggle (`aria-pressed`)
- hero: full-bleed `#ffffff` band, `80px` top padding; centered mixed-weight Space Grotesk `68px` (1.10/-0.01em) `#000000` headline; centered Inter `17px` `#6e6e6e` subtext max-width `640px`; Electric Cobalt CTA ("Book a demo" equiv.) + Outlined Action ("See ... in Action →"); below: `80px`-radius 3D orbital illustration container with dark Obsidian sphere, `#e6c5f7` brand mark, orbiting circular icon tokens on Canvas badges with `#dfdfdf` borders
- features: 3 cards in 2-col comparison or 3-col desktop grid (1-col mobile); top `~48px` Material Symbol (`#000000`), Space Grotesk `26px` 600 `#000000` heading, Inter `16px` `#6e6e6e` body, bottom Status Badge pill; invent 3 feature names and badge labels
- how_it_works: `80px` top gap; centered mixed-weight headline; 3 steps in horizontal flex row (stack on mobile): numbered circle (`#000000` fill, `#ffffff` text, `6px` radius or pill), Space Grotesk `20px` heading, Inter `16px` body, `1px #e5e7eb` connector lines
- testimonials: centered headline; 2-3 cards in flex row (`#ffffff` fill, `1px #e5e7eb` border, `6px` radius, `24px` padding); left-aligned Inter `17px` `#6e6e6e` quote; `#000000` 500 name, `#6e6e6e` `14px` role/company; initials in `6px`-radius `#000000` circle or omit avatars
- pricing: 3 tier cards in flex row; `6px` radius, `24px` padding, no shadows, `1px #dfdfdf` border; middle highlighted tier uses `#d9e4ff` bg, `1px #004dff` border, Electric Cobalt CTA (standard tiers use Filled Black CTA); Space Grotesk `20px` 600 tier name, `56px` 600 price, Inter `14px` `#6e6e6e` period, Material Symbol check list
- faq: centered headline; accordion rows (`<details>`/`<summary>` or CSS `max-height` transition); Space Grotesk `20px` 500 `#000000` question + Material Symbol expand/collapse icon; `1px #e5e7eb` dividers
- cta: centered `#ffffff` band, `80px` vertical padding; mixed-weight Space Grotesk `56px` headline, `#6e6e6e` subtext, single Electric Cobalt CTA + optional outlined secondary button
- footer: `#ffffff` bg, `1px #e5e7eb` top border, multi-col flex layout; wordmark + tagline, columns (Product, Company, Resources, Legal), secondary links in Inter `14px` `#6e6e6e` (hover `#000000`); bottom copyright + social Material Symbol icons

## DO / DONT
- do: apply mixed-weight (400+600) to every display headline; restrict Electric Cobalt to 1 CTA + 1 pricing highlight per page; keep `80px` section gaps; use `#fefefe` for secondary near-whites and reserve `#ffffff` for dominant Canvas
- dont: never use "Clutch Security" or its marks; never add full-bleed dark sections in light mode; never bold a full display sentence; never add shadows beyond `--shadow-sm` or on pricing cards; never use raw inline SVGs or local icon files
