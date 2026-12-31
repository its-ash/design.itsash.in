# THEME: Axelar
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Dark command-center aesthetic using strict tonal stepping (`#000000` void -> `#04070a` abyss canvas -> `#090c0f` carbon cards -> `#0f1214` obsidian nav -> `#1a1d1f` charcoal borders), `#ff6314` Signal Orange punctuation, diamond-lattice geometry, and `8-10px` colored node dots
- brand: Fictional brand name, product, tagline, and English copy only; never use "Axelar", its logo, trademarks, or product names

## TOKENS
- dark: `--color-abyss:#04070a` (page canvas, never `#000000`); `--color-void:#000000` (deepest layer, SVG icon fills); `--color-carbon:#090c0f` (card surfaces); `--color-obsidian:#0f1214` (nav, hover bg); `--color-charcoal:#1a1d1f` (borders, dividers, diamond lattice); `--color-steel:#676f7a` (muted text, secondary borders); `--color-cloud:#c6ced7`; `--color-mist:#e1e6eb`; `--color-snow:#f0f5fa`; `--color-white:#ffffff`; `--color-signal-orange:#ff6314` (primary CTA, orange product cards, active states); `8-10px` node dots only: `--color-node-green:#33ffac` (also announcement bar bg), `--color-node-violet:#5b76ff`, `--color-node-magenta:#ff2ad4`, `--color-node-cyan:#16c4ff`
- light: `@media (prefers-color-scheme: dark)` & `.dark` (`localStorage` + toggle); light sections flip surface stack: `#fefefe`/white canvas, `#f0f5fa` secondary text, `#e1e6eb` borders, `#04070a` headings; `#ff6314` orange product cards remain as color punctuation
- shape: Base unit `6px`; spacing scale `4, 5, 7, 9, 12, 14, 16, 19, 20, 24, 28, 32, 42, 43, 48, 64px`; max-width `1280px`; section gap `64px`; card pad `24px`; element gap `24px`; radii: small inline `4px`, cards `8px`, inputs/buttons `24px`, pill badges `100px`; shadows: inset rings only (`rgb(255,255,255) 0 0 0 1px inset`, subtle-2 inset ring), no drop shadows
- motion: `--transition-fast`; `--transition-normal`; `--ease-standard`; `--z-dropdown`; `--z-modal`; `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts bound to `--font-base` and font tokens: Clashgrotesk (`500, 600`, tracking `0.033em`) for headings, nav, buttons, links (not body paragraphs > 2 lines); Inter (`400, 600`) for body copy; DM Mono (`400, 500`) for technical labels, metadata, badges
- scale: caption `12px`, body-sm `14px`, body `16px`, body-lg `19px`, subheading `21px`, heading-sm `28px`, heading `37px`, heading-lg `56px`, display `74px`
- icons: Google Material Symbols/Icons only; `--color-void` (`#000000`) fills where needed

## COMPONENT OVERRIDES
- btn: Primary: `#ff6314` Signal Orange filled pill (`24px` radius); Secondary: ghost outlined pill (`1px solid #ffffff`, `24px` radius); labels uppercase Clashgrotesk `500` `14-16px`, tracking `0.033em`
- card: `8px` radius, `24px` pad; Dark Partner Card (`#090c0f` bg, `1px` `#1a1d1f` border, category dot + DM Mono label header, 2x2 logo grid with `1px` `#1a1d1f` cell borders); Orange Product Card (`#ff6314` bg, numbered step in white circle, dotted-pattern icon, DM Mono category tag, Clashgrotesk heading, Inter body at reduced opacity)
- other: Inputs: `24px` pill radius, inset border `#e1e6eb`, placeholder `#676f7a`; Category Dot Badge (`8-10px` node circle + DM Mono label); Pill Badge (`100px` radius, `#1a1d1f` or accent bg, `1px` `#676f7a` neutral border, `4px 12px` pad, DM Mono `400` `12-14px`); Trust Indicator Strip (small icon + DM Mono `400` `12px` `#676f7a`)

## SECTIONS
- header: Fixed/sticky `#0f1214` bar (~`60px` tall); logo left, links center (Clashgrotesk `500` `14px` `#f0f5fa`), social icons + `#ff6314` CTA pill right
- hero: Split layout on `#04070a`; left: Clashgrotesk `600` `56-74px` `#ffffff` headline, `21-28px` `#f0f5fa` subhead, Inter `400` `19px` body at reduced opacity, `#ff6314` filled + white ghost pill CTA pair; right: diamond-lattice visual (repeating `#1a1d1f` rhombus outlines on `#04070a`, scattered node dots, one diamond with pink-magenta/orange linear-gradient glow); Trust Indicator Strip at bottom
- features: 3 cards on `#04070a` dark canvas (Orange Product Card or Dark Partner Card style)
- how_it_works: 3 steps with numbered circular indicators
- testimonials: Cards with quote + author
- pricing: 3 tiers
- faq: Accordion items
- cta: Centered call to action with filled/ghost pill button pair
- footer: Secondary links, logo, social icons
- extra: Announcement Bar (full-width ~`40px` tall, `#33ffac` bg, Clashgrotesk `500` `14px` uppercase `#04070a`, dismissible with close icon)

## DO / DONT
- do: Use `#04070a` as dark page canvas; step surfaces `#000000` -> `#04070a` -> `#090c0f` -> `#0f1214` -> `#1a1d1f`; enforce radii (`24px` btn/input, `8px` card, `100px` pill badge, `4px` inline); use Inter for body > 2 lines
- dont: Never use `#000000` as page canvas; no drop shadows for elevation; no decorative gradients except the single hero lattice diamond glow; never use node accent colors (`#33ffac`, `#5b76ff`, `#ff2ad4`, `#16c4ff`) as large fills (`8-10px` dots/badges only, besides announcement bar); never use Clashgrotesk for body paragraphs > 2 lines
