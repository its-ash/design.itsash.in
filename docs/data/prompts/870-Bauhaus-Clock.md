# THEME: Bauhaus Clock
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: precision industrial-timepiece showcase on a cool Gallery Gray canvas with 30px-radius Porcelain cards, frosted floating nav, low-key luminous teal clock imagery, and crisp Inter typography
- brand: invent fictional brand name, clock product name, and English copy; never use real brand name, logo, trademarks, or product names; zero lorem ipsum

## TOKENS
- light: `--color-gallery-gray: #eef0f2` (default page canvas, header field, unboxed benefit/low-contrast sections); `--color-porcelain: #ffffff` (review tiles, floating nav, pricing cards; `#fefefe` where near-white needed); `--color-instrument-ink: #04080d` (hero/primary headlines, body copy, dark clock-media fields, purchase pill); `--color-charcoal-type: #121317` (secondary headings, testimonial quotes, star markers); `--color-slate: #6a6b6f` (muted copy, FAQ answers); `--color-graphite: #4a4e52` (footer links, subdued inline nav); `--color-dial-teal: #a1e5e4` (isolated Aqua Feature Card surface only); `--color-mint-glass: #d5efef` (inline text-highlight bands in review tiles, pale feature surfaces); `--color-evergreen-dial: #00753e` (isolated clock-dial artwork surface only); `--color-machine-night-gradient: radial-gradient(53% 128% at 36.4% -18.1%, #6d6f73 0%, #04080d 95.8527%)`; `--color-icy-display-gradient: linear-gradient(#d6f6ff 0%, #f2ffff 100%)`; `--color-luminous-teal-gradient: radial-gradient(50% 50% at 50% 24.1%, #bfffff 0%, #29cfcf 100%)`
- dark: `@media (prefers-color-scheme: dark)` and `.dark` map light `#eef0f2`/`#ffffff` surfaces to `#04080d`/`#121317` with `#ffffff`/`#eef0f2` text while preserving teal/aqua dial accents
- shape: comfortable density; spacing scale 4/5/8/10/12/14/15/16/20/23/25/30/35/50/75/100px; section gap 50px; card padding 30px; element gap 15px; radii: cards/images 30px, buttons/links 100px, pills/avatars 9999px, small-controls 12px; shadows: subtle `0 1px 2px rgba(0,0,0,0.1)`, subtle-2 `0 0 0 0.5px rgba(0,0,0,0.1)`, subtle-3 `0 0 0 1px rgba(18,19,23,0.02)`, sm `inset 0 -5px 7px 4px rgba(0,0,0,0.15), inset 0 2px 0.5px 0 rgba(255,255,255,0.5)`; floating nav `0 0 0 0.5px rgba(0,0,0,0.1), 0 1px 2px 0 rgba(0,0,0,0.1)` + `blur(9px)`; black purchase pill `inset 0 2px 0.5px 0 rgb(255,255,255), inset 0 1px 1px 0 rgba(255,255,255,0.5), 0 0 1px 0 rgba(0,0,0,0.1), 0 2px 4px 0 rgba(0,0,0,0.1), 0 12px 30px 0 rgba(0,0,0,0.1)`; featured review tile `0 0 0 1px rgba(18,19,23,0.02)` (standard review tiles have zero shadow)
- motion: `--transition-fast/normal`; `--ease-standard`; `prefers-reduced-motion`; active `scale(0.97)`; card hover `translateY(-2px)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts Inter (system-sans substitute), weights 400/500/599/600/700; OpenType features `"blwf", "cv03", "cv04", "cv09", "cv11"`
- scale: micro-label 400 12px/1.2 0px; body 400 20px/1.4 -0.2px; body-strong 600 20px/1.2 0px (author name 20px/24px near-600, role 16px/19.2px, announcement pill 20px/25px 500, footer link 20px/24px 400/500); product-name 400 32px/1.2 (32px/38.4px); testimonial-quote 400 32px/1.2 +0.192px (+0.2px); section-heading 600 40px/1.1 -0.2px; feature-heading 600 60px/1.07 -1.02px (60px/64px -1px); hero-display 600 96px/1.0 -1.152px (-1.2px); oversized-display 500 215px/1.2 -3.225px
- icons: Google Material Symbols/Icons only (stars, circular checkmarks, subtle right chevron)

## COMPONENT OVERRIDES
- btn: Black Purchase Pill (`#04080d`/`#000000` fill, `#ffffff` text, 100px radius, 8px vertical padding, 20px text, multi-layer inset/drop shadow); Aqua Announcement Pill (`linear-gradient(#d6f6ff 0%, #f2ffff 100%)`, 9999px radius, 8px horizontal spacing, 20px/25px weight 500 `#04080d`, small `#bfffff` to `#29cfcf` Luminous Teal radial dot at left + subtle right chevron)
- card: Review Tile (`#ffffff`, 30px radius, 30px padding, zero shadow, `#d5efef` Mint Glass inline highlight bands behind selective words, `#04080d` text + compact author metadata); Featured Review Tile (`#ffffff`, 30px radius, 75px top / 30px side-bottom padding, `0 0 0 1px rgba(18,19,23,0.02)`); Aqua Feature Card (`#a1e5e4`, 30px radius, 75px top / 50px horizontal / 30px bottom padding, `#04080d` text, isolated single color-field card)
- other: Floating Product Navigation (`#ffffff`, 9999px radius, `blur(9px)`, `0 0 0 0.5px rgba(0,0,0,0.1), 0 1px 2px 0 rgba(0,0,0,0.1)`, clock emblem + 32px/38.4px product name left, Black Purchase Pill right); Cinematic Clock Media Frame (wide `#04080d`/`#000000` frame, 30px radius, no border, Machine Night Gradient, blurred teal light, mechanical dial details, low-key interior); Benefit Checklist Row (20px+ `#04080d` text, circular check icon left, 15px internal & row gaps, unboxed `#eef0f2`); Star Testimonial Marker (5 small `#121317` star icons, 8px gaps)

## SECTIONS
- header: Floating Product Navigation bar overlaying on scroll + theme toggle
- hero: centered Aqua Announcement Pill above centered Hero Display Statement (`#04080d` 96px/96px weight 600 -1.2px) on `#eef0f2`; below: 30px-radius black Cinematic Clock Media Frame (`--color-machine-night-gradient`)
- features: oversized centered heading (60px/64px weight 600 -1px) + 3 cards (one isolated `#a1e5e4` Aqua Feature Card + two `#ffffff` Porcelain 30px-radius cards)
- how_it_works: 3 unboxed steps on `#eef0f2` styled as Benefit Checklist Rows (circular check icons, 15px gaps)
- testimonials: 5-star `#121317` marker + 32px/38.4px +0.2px Editorial Testimonial (9999px avatar, 20px/24px author, 16px/19.2px role) + Review Tile carousel with `#d5efef` Mint Glass highlights and one Featured Review Tile
- pricing: 3 Porcelain 30px-radius cards with Black Purchase Pill CTAs and Benefit Checklist Rows
- faq: accordion on `#ffffff` or `#eef0f2` (`#04080d` questions, `#6a6b6f` answers)
- cta: centered on `#eef0f2` with oversized heading, Benefit Checklist reassurance, and Black Purchase Pill CTA
- footer: `#4a4e52` Graphite (or 70% `#04080d`) utility links 20px/24px weight 400 (500 maker credit), no underlines, restrained inline spacing, secondary links only

## DO / DONT
- do: use `#eef0f2` Gallery Gray as default canvas and `#ffffff` Porcelain for cards/floating nav; set hero 96px/96px weight 600 -1.2px and section headings 60px/64px weight 600 -1px; use 30px radius for cards/media, 100px for purchase controls, 9999px for pills/avatars; keep standard review tiles at 30px padding with zero shadow and 15px internal gaps; isolate `#a1e5e4`, `#d5efef`, `#00753e` to product-display surfaces/highlights
- dont: replace `#eef0f2` canvas with pure white across the page; use squared card corners; add heavy shadows to standard white cards; use saturated aqua/green as universal button fill; exceed weight 600 on headings or widen tracking; style footer links in default blue; flatten dark low-key clock imagery into bright catalog photos
