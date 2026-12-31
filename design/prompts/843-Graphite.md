# THEME: Graphite Obsidian Dark
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: High-contrast obsidian dark developer tool aesthetic; hollow luminous geometric line art; hairline `#262626` borders and subtle inset glows; 1152px max-width centered on uninterrupted Obsidian Canvas
- brand: Fictional brand, product, and English copy; never use "Graphite", its logo, trademarks, or product names; BEM naming

## TOKENS
- light: Dark-first and dark-only default theme; still define `@media (prefers-color-scheme: dark)` and `.dark` class with visible toggle (`localStorage` + `prefers-color-scheme`)
- dark: `--color-obsidian-canvas:#0a0a0a` (`--bg-primary`); `--color-true-black:#000000` (feature tabs); `--color-charcoal-surface:#171717` (`--bg-secondary`, announcement bar, pale btn text, dark pill icon btn); `--color-graphite-edge:#262626` (`--border-default`, secondary btn fill); `--color-steel-border:#464646` (`--border-emphasis`, secondary btn border); `--color-cloud-white:#fafafa` (`--text-primary`); `--color-paper-white:#e5e5e5` (`--primary`, pale conversion btn fill); `--color-fog:#a1a1a1` (`--text-secondary`); `--color-ash:#737373`; `--color-signal-orange:#ff8833` (inline links only); `--color-solar-spectrum:linear-gradient(90deg, #ffb931 15%, #ffffff 30%, #ffffff 40%, #2e73fc 50%)` (sparse polygon stroke accents)
- shape: max-width 1152px; base 8px; spacing `--spacing-8/16/24/32/48/56/64/72/128/224`px; section gap 224px; card padding 16px; element gap 8px; radius: `--radius-sm:8px` (buttons), `--radius-md:10px` (cards, frames, shells), `--radius-lg:9999px` (pills), badges 20px, feature tabs 4px; shadows: `--shadow-sm` `0px 4px 4px 0px rgba(0,0,0,0.25)`, `--shadow-md` `0px 8px 10px 0px rgba(0,0,0,0.3)`, `--shadow-subtle` `0px 0px 2px 2px rgba(101,129,128,0.15) inset, 0px 0px 4px 4px rgba(32,47,46,0.15) inset`, pale inset edge `0px 1px 0px 0px rgb(255,255,255), 0px -2px 6px 0px rgba(0,0,0,0.1)`, secondary btn `0px 1px 3px 0px rgba(0,0,0,0.1), 0px 1px 2px -1px rgba(0,0,0,0.1)`
- motion: standard `--transition-fast`, `--transition-normal`, `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` (`--font-base`, substitute for matterFont); OpenType `font-feature-settings: "clig" 0, "liga" 0`
- scale: `--text-micro-nav` 10px/700 lh 2; `--text-caption` 12px/400 lh 1.33; `--text-nav-control` 14px/500 lh 1.43; `--text-body` 16px/400 lh 1.25; `--text-body-relaxed` 16px/400 lh 1.5; `--text-body-large` 18px/400 lh 1.25 (ls -0.9px for compact links); `--text-subheading` 20px/500 lh 1.4; `--text-feature-heading` 24px/600 lh 1.17; `--text-section-heading` 36px/500 lh 1.11; `--text-display` 60px/500 lh 1 (60px) ls -1.5px; Inline Orange Link 16px/400 lh 20px
- icons: Google Material Symbols; Cloud White or Fog marks; Signal Orange right arrow on inline links

## COMPONENT OVERRIDES
- btn: Pale Conversion Button: `#e5e5e5` fill, `#171717` 14px/500 text, 8px radius, `8px 16px` padding, `1px rgba(255,255,255,0.1)` border, pale inset edge shadow; Charcoal Secondary Button: `#262626` fill, Cloud White 14px/500 text, `1px #464646` border, 8px radius, `8px 16px` padding; Transparent Nav Control: transparent bg, Fog 14px/500 text, `1px rgba(255,255,255,0.1)` border, 8px radius, `8px 16px` padding; Dark Pill Icon Button: `#171717` fill, Cloud White icon, `#262626` edge, 9999px radius, 32px visual button, `--shadow-sm`; Inline Orange Link: `#ff8833` 16px/400 lh 20px + small right arrow, never in a filled container
- card: Feature Mosaic Card: Obsidian Canvas, `1px #262626` border, 10px radius, 16px padding around copy, embedded imagery clipped to 10px radius, 24px/600 Cloud White heading, Fog 16px copy, inline Signal Orange link; Customer Story Card: 10px radius, `1px #262626` border, Obsidian Canvas lower content + isolated light/partner-colored logo panel above, 12px/400 outlined chip (20px radius), 16px body, `--shadow-md`
- other: Top Announcement Bar: full-width `#171717`, `1px #262626` top/bottom borders, 8px vertical padding, centered 14px/500 Cloud White + Fog trailing link; Floating Primary Nav: Obsidian Canvas shell, `1px #262626` border, 10px radius, 16px H-padding, 8px gaps; Product Demo Frame: Obsidian Canvas, `1px #262626` border, 10px radius, `--shadow-subtle` inset glow, dark blurred code-review media with Cloud White overlay label, bottom row of True Black `#000000` feature tabs (`1px #262626`, 4px radius, 12px H-padding, 8px gaps, 12-14px Fog text); Luminous Polygon Graphic: offset rotated rounded-square outlines (10-20px corner rounding), hollow center, mostly Cloud White strokes, soft black glow, blurred duplicate outlines, sparse `--color-solar-spectrum` accents (not filled)

## SECTIONS
- header: Top Announcement Bar + Floating Primary Nav shell (logo, 6 Fog 14px/500 links, account controls, Pale Conversion sign-up button, theme toggle)
- hero: Asymmetric split: left 60px/500 Cloud White headline (ls -1.5px) + Pale Conversion & Charcoal Secondary buttons + contained Product Demo Frame; right hollow Luminous Polygon Graphic
- features: 3 Feature Mosaic Cards in a row
- how_it_works: 3 numbered steps with headings and descriptions
- testimonials: 3 Customer Story Cards in a row/carousel
- pricing: 3 tiers (starter, pro, enterprise) with feature lists and CTAs
- faq: Accessible accordion
- cta: Centered headline + Pale Conversion button
- footer: Secondary links, logo, copyright

## DO / DONT
- do: Uninterrupted `#0a0a0a` Obsidian Canvas, 224px section spacing, 1152px max-width, `1px #262626` hairline framing, `"clig" 0, "liga" 0` OpenType, hollow blurred polygon outlines in hero
- dont: Never use real "Graphite" brand/logo/trademarks; never put Signal Orange `#ff8833` inside a filled button or container; never make the hero polygon a solid filled illustration
