# THEME: Backlight
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: warm light editorial language on Cream Vellum with a single Vermillion accent, flat design separated by color contrast and 1px rules
- brand: invent fictional brand, product, and English copy; forbid "Backlight", its logo, trademarks, or product names

## TOKENS
- light: `--color-vermillion:#dd3508` (`--primary`; outlined action borders, linked labels, small icons, hero bg ONLY; not filled CTA); `--color-peach-hairline:#f3b8a9` (`--secondary`; decorative border/divider/active nav underline/avatar & thumb stroke/footer vertical rules); `--color-cream-vellum:#e4ddd5` (`--bg-primary` canvas below hero, input borders); `--color-bone-white:#ffffff` (`--bg-secondary` cards, hero CTA fill, hero/dark text; `#fefefe` near-white fallback); `--color-midnight-ink:#151515` (`--text-primary`, dark contrast band, dark chat bubbles, light btn borders); `--color-graphite:#4f4f4f` (`--text-secondary`, `--border-default` 1px card/FAQ rules); `--color-charcoal:#333333` (links on light, image strokes, secondary borders); `--color-ochre-tan:#d7cabb` (badge bg/border, secondary tint); `--color-press-black:#000000` (icon fills, tight print-contrast borders); semantic `--text-success`, `--text-error`, `--border-error`, `--border-success`
- dark: `@media (prefers-color-scheme: dark)` / `.dark` tokens preserving contrast pairings and vermillion accent
- shape: base 4px, scale 4/8/12/16/20/24/32/48/64/80/120px; max-w 1200px, section gap 64-96px, card pad 16-24px, element gap 16px; `--radius-sm:4px` (inputs), `--radius-md:8px` (cards, sticky banner), `--radius-lg:20px` (chat bubbles), badges 60px, buttons 80px; `--shadow-sm:none`, `--shadow-md:none`
- motion: `--spacing-gap`, `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Instrument Sans', sans-serif` (weights 400 body, 500 nav/buttons/cards, 600 headings); `--font-mono:'Fragment Mono', monospace` (400/700 timestamps, metadata, data tags, 'NEW' badge)
- scale: Instrument Sans 12/14/16/18/20/24/28/32/39/48px, lh 1.00/1.15/1.20/1.25/1.30/1.43, ls -0.020em (>=14px) and +0.020em (12px); `--text-caption` 12/17/+0.24px, `--text-body-sm` 14/20/-0.28px, `--text-body` 16/21/-0.32px, `--text-subheading` 18/23/-0.36px, `--text-heading-sm` 20/24/-0.4px, `--text-heading` 24/29/-0.48px, `--text-heading-lg` 32/37/-0.64px, `--text-display` 39/45/-0.78px, `--text-display-lg` 48/48/-0.96px; Fragment Mono 14px (-0.08em), 16px (-0.02em), lh 1.00/1.15/1.30
- icons: Google Material Symbols/Icons; 20px `#dd3508` plus (FAQ), `#151515` chevron (carousel arrows); no inline SVGs or local files

## COMPONENT OVERRIDES
- btn: Primary Pill (`#ffffff` fill, `#151515` text, 1px `#151515` border, 80px radius, 12px 24px pad, 14px Instrument Sans 500; sole hero action); Outlined Action (transparent, 1px `#dd3508` border, `#151515` text, 80px radius, 12px 24px pad, 14px 500); Carousel Arrow (40px circle, `#ffffff` fill, 1px `#151515` border, centered `#151515` chevron)
- card: Product Card (`#ffffff` fill, 1px `#4f4f4f` border, 8px radius, 16-24px pad, 18px 500 `#151515` title, 14px `#4f4f4f` body, no shadow/hover elevation); Chat Bubble Dark (`#151515` fill, `#ffffff` text, 20px radius, 16px pad, ~32px left avatar with `#f3b8a9` border, name + 14px Fragment Mono timestamp, 16px 400 msg); Chat Bubble Light (`#ffffff` fill, 1px `#4f4f4f` border, `#151515` text, 20px radius, 16px pad)
- other: Email Input (transparent bg, 1px `#ffffff` border/placeholder, 4px radius, 14px Instrument Sans, 12px 16px pad, no focus border weight/color change); FAQ Row (full-width, 1px `#4f4f4f` hairline divider, 24px v-pad, 18px 500 `#151515` Q, right 20px `#dd3508` plus, no card chrome); Pill Badge (`#d7cabb` bg, 1px `#4f4f4f` border, 60px radius, 4px 12px pad, 12px 500 `#151515`); Sticky Promo Banner (`#151515` fill, 8px radius, `#ffffff` text, 12px 700 Fragment Mono `#dd3508` 'NEW', 16px 500 headline, right inline thumb with 1px `#f3b8a9` stroke)

## SECTIONS
- header: transparent nav flush on Vermillion hero (non-sticky until hero ends); logo left (`#ffffff` 12px 600 uppercase wide tracking), `#ffffff` 14px 500 nav items with `#f3b8a9` active underline, `#ffffff` Primary Pill CTA flush right
- hero: full-bleed `#dd3508` Vermillion band (only surface use of Vermillion), 64-96px v-pad, max-w 1200px left-aligned; 48px `#ffffff` headline, 18px `#ffffff` body, transparent email capture input, `#ffffff` Primary Pill CTA
- features: 3 Product Cards on `#e4ddd5` Cream Vellum, 8px radius, 1px `#4f4f4f` border, no shadow
- how_it_works: 3 numbered steps, left-aligned text, optional sharp rectangular right-edge media crops
- testimonials: alternating dark (`#151515`) and light (`#ffffff`) 20px-radius Chat Bubble Cards dramatizing team conversations, ~32px avatars, Fragment Mono timestamps
- pricing: 3 tiers with `#d7cabb` Pill Badges, Product Card styling, Outlined Action buttons
- faq: single-column accordion rows with 1px `#4f4f4f` dividers, 18px 500 `#151515` Q, `#dd3508` plus icons
- cta: single Dark Contrast Band (`#151515` full-bleed, used once/page), 64-96px v-pad, `#ffffff` headline, Outlined Action button
- footer: on Vermillion continuation or `#151515`; `#ffffff` 14px text, link columns separated by `#f3b8a9` vertical rules, uppercase logo bottom-left
- extra: Sticky Promo Banner (`#151515`); carousel sections with 40px circular arrows above horizontal scroll; imagery strictly 32px avatars, banner thumb, or sharp right-bleed warm editorial photos (no stock lifestyle/illustrations/3D/abstract graphics)

## DO / DONT
- do: `#dd3508` only as full-bleed hero bg, 1px borders, and small icons; 80px pill buttons and 8px cards; `-0.02em` ls on Instrument Sans >=14px (`+0.02em` at 12px); `#e4ddd5` canvas with `#ffffff` cards; Fragment Mono 14px `-0.08em` for timestamps/metadata; left-align headlines with generous left padding
- dont: zero drop shadows/glows/gradients (solid flat colors only); never `#dd3508` as filled button bg or second chromatic color; never `#f3b8a9` as text or interactive fill; never `#151515` text on Vermillion hero (must be `#ffffff`); never center-align headlines
