# THEME: Applied Labs
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: light, warm editorial sunlit cream paper with single-point cobalt punctuation and translucent chat bubbles floating over warm photography
- brand: invent fictional AI-powered customer support brand, product, and English copy; never use "Applied Labs", its logo, trademarks, or product names

## TOKENS
- light: `--color-white:#ffffff` (canvas level 0; use `#fefefe` where near-white needed); `--color-cream:#f7f7f4` (level 1 warm sections); `--color-fog:#f5f5f5` (level 2 elevated cards); `--color-ash:#e4e4e7` (hairline borders/dividers); `--color-stone:#8c8c8c` (tertiary/placeholders/disabled); `--color-steel:#737373` (secondary body); `--color-graphite:#666666`; `--color-charcoal:#4d4d4d` (nav/subdued headings); `--color-warm-gray:#7d7c78` (icon fills); `--color-espresso:#26251e` (primary text on cream, dark CTA); `--color-midnight:#09090b` (primary text on white); `--color-pure-black:#000000`; `--color-deep-ink:#111111` (footer/nav accents); `--color-slate-blue:#5c7aa1` (level 4 cool accent, max `10-15%` surface); `--color-warm-sand:#b39987` (level 3 trust band, max `10-15%` surface); `--color-cobalt-spark:#0051ff` (inline links/emphasis only, max 1 per section, never filled buttons); `--color-emerald:#00cb39` (supporting accent, not status)
- dark: `.dark` and `@media (prefers-color-scheme:dark)`; swap canvas -> near-black, cream -> dark warm gray, text -> light, borders -> dark gray; keep Cobalt (contrast-checked); invert CTA buttons to light fills with dark text
- shape: base `4px`; radii tags/pills `9999px`, inputs `4px`, buttons/cards `8px`, large hero-feature cards `24px`, chat bubbles `12-16px`, photos `0px`; `--shadow-xl:rgba(38,37,30,0.14) 0px 18px 36px 0px`; elevated stack `rgba(0,0,0,0.03) -65px 67px 56px 0px, rgba(0,0,0,0.05) -29px 30px 41px 0px, rgba(0,0,0,0.05) -7px 7px 23px 0px`; max-width `1200px`; section gap `80-120px`; card padding `12-16px`; element gap `12px`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-base`: `'Geist', 'Inter', sans-serif` (weights `300, 400, 500`; OpenType `"ss01" on, "cv11" on`)
- scale: `10-48px`, lh `1.00-1.55`; display `48px` `300` tracking `-0.96px` lh `1.08`; section heading `36px` `300` tracking `-0.72px` lh `1.17`; subheading `24px` tracking `-0.29px`; body `16px` tracking `0.08px`; micro `14px` tracking `0.14px`, `12px` tracking `0.12px`; never weight `600-700` on headlines
- icons: Google Material Symbols/Icons minimal `1-1.5px` outlined stroke in Midnight/Cobalt; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Primary CTA `#000000`/`#26251e` fill, white text, `8px` radius, `14px 24px` padding, Geist `500` `14px` `0.14px` tracking, hover elevation shadow, no border; Pill CTA `9999px` radius `8px 16px` padding; Ghost link Midnight `14px` Geist `400`, hover Cobalt; Cobalt inline link `#0051ff` underline on hover only
- card: `8px` radius (`24px` large hero-feature), `1px` `#e4e4e7` border, `16px` padding, white bg, `24px` Midnight/Cobalt icon, `16-18px` Geist `500` heading, `14px` Geist `400` Steel body (`12px` top margin), no shadow unless floating overlay/modal
- other: Underline inputs borderless top/sides, `1px` `#e4e4e7` bottom only (`->` Midnight on focus), `12px` y-padding, `14px` Geist `400` Midnight, Stone placeholder, transparent bg, select adds right Charcoal chevron; Chat Bubbles user `rgba(255,255,255,0.85)`/`12px` radius/`12px 16px` padding/Midnight text + avatar dot/icon, agent semi-transparent dark or cobalt-tinted/white text/`12px` radius/slightly larger + agent name caption; Section Heading Block `80-120px` top padding, `720px` max-width, `36px` Geist `300` + optional `18px` Steel subhead (`16px` top margin)

## SECTIONS
- header: sticky `64-72px` white nav, `#e4e4e7` bottom border, `0 24px` padding; left sparkle icon + wordmark; center links (`Product, Industries, Pricing, Assurance, Company`) `14px` Geist `500` Midnight `24-32px` spacing; right "Log In" ghost link + "Get Demo" pill CTA
- hero: 50/50 split; left `48px` Geist `300` Midnight (`-0.96px` tracking, lh `1.08`) + `16-18px` Steel subhead + dark CTA; right full-bleed warm photography (`0px` radius) overlaid with translucent chat bubbles (`12-16px` radius)
- features: 3 Feature Cards (`8px` radius, `1px` `#e4e4e7` border, `16px` padding)
- how_it_works: 3 steps on Cream `#f7f7f4` or white surface
- testimonials: warm editorial quote layout
- pricing: 3 tiers
- faq: accordion Q&A
- cta: 50/50 Form/Demo Section (left white/cream with `36px` Geist `300` headline, `16px` Steel body, 3-4 underline inputs with `24-32px` vertical gap, full-width `#000000`/`#26251e` `8px` submit; right full-bleed warm photo)
- footer: white/cream bg, `#e4e4e7` top border, `40-60px` y-padding, logo left, link columns center, legal/social right (`12-13px` Geist `400` Steel)
- extra: Trust Logo Strip immediately after Hero on Warm Sand `#b39987` or Cream `#f7f7f4` full-width band, centered "Trusted by millions of customers" `12-13px` Steel (`24px` bottom margin), 6-8 optically aligned monochrome Midnight/Charcoal logos spaced `48px`

## DO / DONT
- do: use Geist/Inter `300` for headlines; limit `#0051ff` to at most one inline link/accent per section; use warm-toned photography with composited chat bubbles and `1-1.5px` Material icons; ask before adding unrequested markup
- dont: never fill buttons with `#0051ff`; never use weights `600-700` on headlines; never add card shadows unless floating overlay/modal; never exceed `10-15%` surface for Warm Sand or Slate Blue; no illustrations or 3D renders
