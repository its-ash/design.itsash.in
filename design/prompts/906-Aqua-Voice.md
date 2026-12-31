# THEME: Aqua Voice
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: airy paper-white utility UI; crisp hairline surfaces; sparse sky-blue signal accents; faint near-white geometric paper-texture pattern on hero; UI screenshot cards instead of stock photography
- brand: invent fictional brand, product, and English copy; never use "Aqua Voice", "Aqua", or any real brand, logo, trademark, or product name

## TOKENS
- light: `--color-sky-signal:#67beff` (`--primary`); `--color-electric-iris:#4288ff` (`--secondary`); `--color-paper-white:#fafbfc` (`--bg-primary`, never `#ffffff` canvas; use `#fefefe` where near-white needed); `--color-mist:#f3f7fa` (`--bg-secondary`); `--color-fog:#f2f6fa` (`--bg-card`); `--color-linen:#e5e8ec` (`--border-default`); `--color-ash:#efefef` (hover/active fill); `--color-inkstone:#292c3d` (`--text-primary`); `--color-slate:#3e4150` (`--text-secondary`); `--color-pewter:#686a76` (`--text-muted`); `--color-graphite:#7d7e7e` (`--text-tertiary`); `--color-silver:#c2c3c8`; `--color-obsidian:#171719` (inverted bar); `--color-midnight:#1e1e20`; `--border-error:#e5484d`; `--border-success:#30a46c`
- dark: `.dark` and `@media (prefers-color-scheme:dark)`; pair light text on `--color-obsidian:#171719` / `--color-midnight:#1e1e20` dark surfaces and maintain contrast across all semantic tokens
- shape: `--radius-sm:4px`; `--radius-md:8px`; `--radius-lg:20px`; inner screenshot radius `12px`; `--shadow-subtle:0px 0px 0px 1px rgba(0,0,0,0.02), 0px 1px 1px 0.5px rgba(0,0,0,0.02), 0px 3px 3px 1.5px rgba(0,0,0,0.02), 0px 6px 6px -3px rgba(0,0,0,0.02), 0px 12px 12px -6px rgba(0,0,0,0.02), 0px 24px 24px -12px rgba(0,0,0,0.02)`; `--shadow-elevated:inset 0 1px 0 rgb(255,255,255), 0px 0px 0px 1px rgba(0,0,0,0.06), 0px 1px 1px 0.5px rgba(0,0,0,0.06), 0px 3px 3px 1.5px rgba(0,0,0,0.06), 0px 6px 6px -3px rgba(0,0,0,0.06), 0px 12px 12px -6px rgba(0,0,0,0.06), 0px 24px 24px -12px rgba(0,0,0,0.06)`; `--shadow-floating:0px 0px 0px 1px rgba(0,0,0,0.1), 0px 1px 1px 0.5px rgba(0,0,0,0.1), 0px 3px 3px 1.5px rgba(0,0,0,0.1), 0px 6px 6px -3px rgba(0,0,0,0.1), 0px 12px 12px -6px rgba(0,0,0,0.1), 0px 24px 24px -12px rgba(0,0,0,0.1)`; spacing `--spacing-gap:10px`, `--spacing-4/6/8/10/12/16/20/24/28/32/40/48/80/124`; max-width `1200px`; section gap `80-120px`; card padding `20-24px`; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: `--font-base` and `--font-display`: `'Inter', sans-serif` (weights `200, 400, 500`; weight `200` substitutes PP Neue Montreal for all display/headlines); `--font-mono`: `'Geist Mono', monospace` (weights `400, 500`)
- scale: `--text-caption:11px`; `--text-body:16px` (`400` Slate); `--text-subheading:20px`; `--text-heading-sm:24px`; `--text-heading:40px` (`200` feature subheading); `--text-heading-lg:56px`; `--text-display:72px`; headline line-height `1.00-1.10`, zero negative tracking
- icons: Google Material Symbols/Icons only, minimal line-based inline with text; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Filled CTA `#67beff` bg, white text, `8px` radius, `10px 16px` padding, `14px` weight `500`, no border/shadow; Ghost transparent bg, Slate `14px` weight `500`, `8px` radius, `10px 16px` padding, no border, hover `#efefef` fill
- card: Product Screenshot Card `20px` radius, Fog/Mist bg, `1px` Linen border, `24px` padding, inner UI screenshot `12px` radius, `--shadow-subtle`, centered below text blocks
- other: Key Hint Chip white bg, `1px` Linen border, `4px` radius, `4px 10px` padding, Geist Mono `13px` `500` Slate; Inline Link `#4288ff` `500` underlined, hover `0.8` opacity; Status Dot `8px` `#67beff` circle for live state; BEM classes throughout

## SECTIONS
- header: Announcement Bar full-bleed `#171719` `~40px` tall, centered `12px` white text with underlined "Download" link; Primary Nav white bg, no border/shadow, `~24px` x-padding, left `16px` `500` uppercase wordmark, right `14px` `400` Slate links (`Pricing, User Guide, Blog, Changelog, API, Download iOS`) + filled CTA
- hero: left-aligned `56-72px` weight `200` Inkstone headline in `~680px` max-width column, subtext, filled Sky Signal CTA, centered product screenshot card below; faint near-white geometric paper-texture pattern
- features: centered text block on Paper White or Mist (`40px` `200` subheading, `16px` Slate body, `~680px` max-width, Ghost CTA) + 3-card row (`column` on mobile) with Material Icon, title, description; `80-120px` rhythm
- how_it_works: 3 numbered steps with indicator, title, description
- testimonials: 2-3 quote cards with avatar placeholder, name, role, quote
- pricing: 3 tiers (Basic, Pro, Enterprise) with feature lists and CTAs
- faq: accordion Q&A with expand/collapse
- cta: centered headline, subtext, filled Sky Signal CTA
- footer: secondary links, copyright, Material Symbol social icons

## DO / DONT
- do: use Inter `200` (`1.00-1.10` lh) for all display/headlines; restrict `#67beff` to primary filled CTA and `8px` status dot; keep card padding `20-24px`, card radii `12-20px`, button radius `8px`; apply hairline Linen borders + `rgba(0,0,0,0.02)` shadow; center text blocks at `680px` max-width
- dont: never use weights `>500` or negative tracking on display text; never color body/headings/backgrounds outside neutral scale; never use shadows `>rgba(0,0,0,0.1)`, pill (`9999px`) primary buttons, gradients, glassmorphism, or heavy blur; never use `#4288ff` as fill; no lifestyle/stock photos or illustrations
