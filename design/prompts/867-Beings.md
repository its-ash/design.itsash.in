# THEME: Beings Editorial Portrait
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: light, warm paper editorial portrait gallery; strict 0px rectilinear geometry with raw tightly cropped high-contrast portraits and oversized hairline orbital circles
- brand: invent fictional brand name, product, and English copy; never use real "Beings" brand name, logo, trademarks, or product names; stay strictly within Cocoa Ink and peach-to-umber color range (no bright blue/green/red status colors)

## TOKENS
- light: `--color-paper-white: #ffffff` (primary canvas); `--color-milk-paper: #fff4ec` (warm light surface, partner labels on dark); `--color-cocoa-ink: #1b0800` (primary text, nav, dark surface); `--color-talent-peach: #f6c9a1` (display text on dark surfaces only); `--color-home-umber: #381a06` (deep editorial panel); `--color-join-blush: #fae3cf` (participation CTA surface); `--color-shortlist-clay: #78492d` (saved-talent surface); `--color-shortlist-cream: #fdf4ed` (text on clay); `--color-peach-wash: #ffe2cc`; `--color-profile-copper: #db9a68`; `--color-fine-grey: #999999` (thin unfilled circular linework only); use `#fefefe` where near-white needed
- dark: `@media (prefers-color-scheme: dark)` and `.dark` pair `#1b0800` Cocoa Ink / `#381a06` Home Umber surfaces with `#f6c9a1` Talent Peach / `#fff4ec` Milk Paper / `#fdf4ed` Shortlist Cream text
- shape: base 6px; scale 6/8/12px; element gap 12px; border-radius 0px everywhere (links, images, cards, buttons, shortlist surfaces; no rounded corners anywhere); zero shadows anywhere
- motion: `transition: var(--transition-normal)` respecting `prefers-reduced-motion`; active `scale(0.97)`; card hover `translateY(-2px)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts only; Space Grotesk (Die Grotesk B SemiBold substitute, weight 400); Archivo (Die Grotesk B Bold substitute, weight 400); Archivo Black (Die Grotesk B/C Black substitute, weight 400); Anton (Bonto substitute, weight 400)
- scale: all weights 400; nav-control Space Grotesk/Archivo 12px/16.8px uppercase; body Space Grotesk 12px/16.8px; skip-link Space Grotesk 15px/21px; partner-label Space Grotesk 16px/17.6px; intro-heading Archivo 22px/24.2px; statement-heading Archivo Black 30px/35.25px; display-title Anton 66px/66px tracking -1.99px
- icons: Google Material Symbols/Icons only

## COMPONENT OVERRIDES
- btn: Transparent Utility Button (transparent bg, `#1b0800` text+border, 0px radius, 0px padding, uppercase Archivo 12px/16.8px); Text Nav Link (transparent, `#1b0800`, Archivo 12px/16.8px uppercase, 0px radius, 8px padding, no filled background)
- card: sharp 0px rectilinear geometry, zero shadows; Shortlist Surface (`#78492d` clay bg, `#fdf4ed` cream Space Grotesk 16px/17.6px text, 0px radius)
- other: Intro Copy Block (`#1b0800` Archivo 22px/24.2px heading + Space Grotesk 12px/16.8px support copy); Dark Editorial Statement Panel (`#381a06` Home Umber bg, `#f6c9a1` Talent Peach Archivo Black 30px/35.25px statement + Space Grotesk 12px/16.8px support copy); Bonto Display Title (Anton 66px/66px -1.99px `#f6c9a1` on `#381a06`); Sharp Portrait Media Block (tightly cropped high-contrast portrait, 0px radius, no border/shadow, on `#ffffff` or `#fff4ec`); Orbital Line Motif (single oversized `#999999` Fine Grey unfilled circular hairline overlapping portrait boundary and adjacent empty surface, transparent interior); Partner Name Label (`#fff4ec` Milk Paper Space Grotesk 16px/17.6px on `#1b0800` or `#381a06`)

## SECTIONS
- header: Utility Header on `#ffffff` bar, `#1b0800` 12px/16.8px uppercase Archivo nav labels, 8px internal link padding; Skip Link (`#ffffff` Space Grotesk 15px/21px on `#1b0800` focus surface)
- hero: `#ffffff` Paper White canvas, compact 12px/16.8px uppercase Archivo nav row in `#1b0800`, monumental `#1b0800` identity wordmark, sharp 0px tightly cropped portrait with `#999999` orbital hairline overlap
- features: 3 cards with 0px sharp geometry, zero shadows, `#fff4ec` / `#78492d` / `#381a06` editorial surfaces
- how_it_works: 3 editorial steps using Intro Copy Block typography (Archivo 22px/24.2px + Space Grotesk 12px/16.8px)
- testimonials: Dark Editorial Statement Panel (`#381a06` Home Umber, `#f6c9a1` Archivo Black 30px/35.25px quote + Space Grotesk 12px/16.8px support copy)
- pricing: 3 tiers in 0px rectilinear cards across `#fff4ec`, `#ffe2cc` Peach Wash, and `#381a06`
- faq: accessible accordion with 0px borders and `#1b0800` rules
- cta: participation surface (`#fae3cf` Join Blush) with Anton 66px/66px (-1.99px) or Archivo Black 30px/35.25px display and Transparent Utility Button
- footer: secondary links and Partner Name Labels (`#fff4ec` Space Grotesk 16px/17.6px on `#1b0800` or `#381a06`)

## DO / DONT
- do: enforce 0px radius on every card, link, button, shortlist tile, and portrait; restrict `#f6c9a1` Talent Peach to dark `#1b0800`/`#381a06` surfaces; overlay single `#999999` unfilled orbital circle across portrait/surface boundaries; keep all status feedback within cocoa-to-peach range
- dont: add rounded corners or box shadows anywhere; use bright blue/green/red status colors; set Talent Peach on light backgrounds; reference real "Beings" branding
