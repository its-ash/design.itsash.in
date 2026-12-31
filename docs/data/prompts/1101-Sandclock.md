# THEME: Sandclock-Inspired DeFi Yield Terminal
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: DeFi command terminal at midnight; matte black canvas, hairline graphite borders, flat surfaces, single vivid mint-green signal, typography-driven text-and-data UI
- brand: invent fictional DeFi yield protocol brand, product, and English copy; never use "Sandclock", its logo, trademarks, or product names

## TOKENS
- light: `#fefefe` near-white where needed (do not default to `#ffffff`); light bg pairs with dark text
- dark: `--color-abyss:#0a0a0a` (page canvas); `--color-carbon:#171717` (card/panel surface); `--color-graphite:#222222` (hairline borders/dividers); `--color-ash:#9b9b9b` (de-emphasized text/helper labels); `--color-chalk:#ffffff` (primary text/icons); `--color-signal-mint:#3fe280` (sole chromatic accent: primary CTAs, active nav border, live-data/TVL stat card border); plus semantic `--bg-primary`/`--bg-secondary`/`--text-primary`/`--text-secondary`/`--text-success`/`--text-error`/`--border-default`/`--border-error`/`--border-success`; `.dark` / `@media (prefers-color-scheme:dark)` + `localStorage` + visible toggle (`aria-pressed`/`aria-label`)
- shape: `--radius-sm`; `--radius-md:12px` (cards); `--radius-lg:16px` (buttons); pill `9999px`; hero button `64px`; never <12px on containers or <16px on buttons; `--shadow-sm`/`--shadow-md` (no card/modal/panel shadows; only subtle CTA lift `0 2px 3px 0 rgba(24,39,75,0.08)`); spacing scale 8,16,24,32,40,48,64,80,112px; `--spacing-gap`; max-width ~1200px, section gaps 48-64px, card pad 16px, element gap 16px; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; Tailwind `@layer`/`@apply` mapped to vars + BEM

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter',sans-serif` (weights 400/500, `+0.05em` letter-spacing on all Inter text); display font: Aeonik substitute (Satoshi or General Sans via Google Fonts) at weight 400 `72px` ONLY for hero display text
- scale: `--text-caption` (14px/1.43/0.7px); `--text-body` (16px/1.5/0.8px); `--text-subheading` (20px/1.4/1px); `--text-heading-sm` (24px/1.33/1.2px); `--text-heading` (36px/1.11/1.8px); `--text-display` (72px/1/-1.8px)
- icons: Google Material Symbols monochrome white (or `#3fe280` in feature icon units) line icons sparingly as functional markers; no inline SVGs or local files

## COMPONENT OVERRIDES
- btn: Primary CTA (`#3fe280` bg, `#0a0a0a` text, Inter 500 16px, `0.05em` tracking, `12px 24px` pad, `16px` radius, `0 2px 3px 0 rgba(24,39,75,0.08)` shadow); Ghost (`transparent`, `1px solid #222222`, `#ffffff` text, Inter 500 16px, `12px 24px` pad, `16px` radius, small leading Google Icon); Connect Wallet nav button (`#ffffff` fill, `#0a0a0a` text, Inter 500 16px, `9999px` pill radius, sole inverted-color UI in nav)
- card: Generic Card (`#171717` bg, `1px solid #222222`, `12px` radius, `16px` pad, no shadow); TVL Stat Card (`#171717` bg, `1px solid #3fe280`, `12px` radius, `16-24px` pad, 14px uppercase-tracked Ash label above 36px Inter 500 `#ffffff` value); Announcement Card (`#171717` bg, `12px` radius, top half full-bleed artwork/gradient exception, bottom half `16px` pad w/ Graphite pill badge + `#ffffff` text, 20px Inter 500 `#ffffff` heading, 14px Inter 400 Ash body); Security Badge Tile (`#171717` bg, `12px` radius, centered 24px white line icon above 14px Inter 400 `#ffffff` label, no border/shadow)
- other: Feature Icon Block (16-20px `#ffffff` or `#3fe280` icon + 14px Inter 400 `#ffffff` label, 4-8px gap, no bg/border)

## SECTIONS
- header: minimal non-sticky top bar, left logo, center-left Inter 400 16px `#ffffff` links (active: `3px solid #3fe280` bottom border), right Connect Wallet `#ffffff` pill
- hero: 2-col split: left 72px Aeonik-sub 400 single-statement headline; right supporting copy + stacked Primary CTA & Ghost Button; full-width `#ffffff` partner logo strip below on Abyss canvas (even spacing, no borders/separators)
- features: 3 cards (Generic Card or borderless Feature Icon Blocks aligned to vertical rhythm)
- how_it_works: 3 compact, information-dense numbered feature/card steps
- testimonials: Generic Card testimonials
- pricing: 3 Generic Card tiers; highlight one tier w/ `#3fe280` border (TVL Stat Card style)
- faq: semantic accessible accordion/list
- cta: centered heading + Primary CTA w/ generous spacing
- footer: minimal secondary links, `#ffffff` text on `#0a0a0a` Abyss

## DO / DONT
- do: `#0a0a0a` canvas, `#171717` cards, `#222222` borders; layer depth via surface shift not shadow; restrict `#3fe280` strictly to primary CTAs, active nav underline, and live-data stat card borders; `+0.05em` tracking on all Inter text; keep UI text-and-data driven
- dont: no gradients (except external artwork in Announcement Card top half); no card/modal/panel drop shadows; no product photography, lifestyle imagery, or illustration chrome; no radius <12px on containers or <16px on buttons; never use display font for subheadings or body
