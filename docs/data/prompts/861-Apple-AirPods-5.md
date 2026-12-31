# THEME: Apple AirPods 5 (Cinema on White)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Cinema on white; full-bleed saturated cinematic media paired with sparse white copy, translucent capsules, and shadowless Cloud Gray editorial surfaces
- brand: Invent fictional audio hardware brand, product name, logo, and English copy; forbid "Apple", logos, trademarks, or real product names

## TOKENS
- light: `--color-gallery-white:#fafafc`; `--color-cloud-gray:#f5f5f7` (editorial cards); `--color-studio-white:#ffffff` (use `#fefefe` where near-white needed); `--color-graphite:#1d1d1f` (headings, light-nav labels); `--color-slate:#5b5b61`; `--color-steel:#86868b` (supporting copy, footer metadata); `--color-divider-gray:#d6d6d6` (1px divider); `--color-control-mist:#e2e2e5`; `--color-apple-blue:#0071e3` (filled purchase pills only); `--color-link-blue:#0066cc` (text links only); `--color-new-orange:#b64400` (new-product annotations only); dark-film nav labels `rgba(255,255,255,0.8)`; map to `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: `@media (prefers-color-scheme: dark)` and `.dark` class; contrast pairing enforced (light bg -> dark text, dark bg -> light text)
- shape: base unit `4px`; element gap `4px`; card padding `20px`; section gap `163px` between major chapters; radius: cards `28px`, media cards `20px`, links `10px`, media controls/purchase capsules `36px`, buttons `9999px`/`980px`; shadow: `--shadow-subtle: rgba(0,0,0,0.11) 0px 0px 1px 0px inset` (only inset edge where needed; no drop shadows on cards); `--radius-sm/md/lg`, `--shadow-sm/md`, `--spacing-gap`, `--z-dropdown/modal/toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` (SF Pro Display/Text substitute) bound to `--font-base`; OpenType `numr` where applicable
- scale: `--text-nav` 12px/1.33 (-0.12px); `--text-badge` 12px/1.33 wt600 (-0.12px); `--text-body` 17px/1.47 (-0.374px); `--text-body-strong` 17px/1.24 wt600 (-0.374px); `--text-button-label` 17px/1.24 (-0.374px); `--text-section-heading` 24px/1.17 wt600 (0.216px); `--text-chapter-kicker` 28px/1.14 wt600 (0.196px); `--text-product-title` 32px/1.13 wt600 (0.128px); `--text-hero-heading` 64px/1.06 wt600 (-0.576px, 64px/68px); `--text-cinematic-heading` 80px/1.05 wt600 (-1.2px, 80px/84px)
- icons: Google Material Symbols/Icons only; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `#0071e3` filled purchase pills (`9999px`/`980px` radius) only; `#0066cc` unfilled text links only
- card: Cloud Gray `#f5f5f7`, `28px` radius, `20px` padding, Graphite heading, Steel copy, Link Blue link, zero drop shadow
- other: `36px`-radius translucent price-and-buy capsule; floating `36px` media pause control; `36px`-radius segmented progress capsule; `20px`-radius contained media panels

## SECTIONS
- header: Global nav `44px` bar with `12px` labels (`rgba(255,255,255,0.8)` on dark film, Graphite `#1d1d1f` on light) + theme toggle; Local product nav `52px` bar with `32px` product title + compact `#0071e3` Buy pill
- hero: Full-bleed cinematic media (`https://picsum.photos` placeholder, saturated light fields), left-aligned white copy (`32px`/`36px` product label, `64px`/`68px` wt600 `-0.58px` headline), lower-edge `36px`-radius translucent price-and-buy capsule with `#0071e3` pill, floating `36px` pause control, `36px`-radius segmented progress capsule
- features: 3 editorial Cloud Gray `#f5f5f7` cards (`28px` radius, `20px` padding, Graphite heading, Steel copy, Link Blue text link, no shadows)
- how_it_works: 3 steps with numbered Google Icons, headings, concise copy
- testimonials: 3 cards with quote, name, role
- pricing: 3 tiers with feature lists and CTA buttons (one highlighted recommended tier)
- faq: Keyboard-accessible accordion with `aria-expanded`
- cta: Centered headline + button
- footer: Secondary links, `1px` Divider Gray `#d6d6d6` rule, `12px`/`17px` Steel metadata

## DO / DONT
- do: Studio White/Cloud Gray canvas; `600`-weight display headlines; `#0071e3` filled purchase pills (`980px`/`9999px`); `#0066cc` text links; `20px` media radius, `28px` card radius; `163px` section gaps; shadowless cards
- dont: No `700`-`900` headline weights; no square/`4px` purchase controls; no Link Blue filled buttons; no opaque hero copy cards; no drop shadows on Cloud Gray cards; no `#b64400` New Orange for warnings/errors/large fields; no section gaps below `163px`; no real trademarks/names
