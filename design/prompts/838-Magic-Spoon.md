# THEME: Magic Spoon
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: high-energy nostalgic snack brand; saturated grape/bubblegum gradients, lilac and sky-blue bands, marshmallow cards, bold concord purple typography
- brand: invent fictional high-protein snack brand, product names, and English copy; never use "Magic Spoon", its logo, trademarks, or product names

## TOKENS
- light: `--color-electric-grape`: `linear-gradient(45deg, #e30ba6, #5b00ed)` (hero/promo fields); `--color-deep-concord`: `#3f0791` (headings, outlines, conversion buttons, product-link text); `--color-bubblegum-flash`: `#e30ba6`; `--color-sky-scoop`: `linear-gradient(0deg, #d4beff 50%, #bfedfe)` (pale blue bands); `--color-lilac-aisle`: `#dad9ff` (default canvas / `--bg-primary`); `--color-soft-grape`: `#cac4f4` (category-control fills); `--color-marshmallow`: `#fefefe` (`--bg-secondary`, cards, controls, reversed text); `--color-midnight-cereal`: `#000000` (footer, dark utility); `--text-primary`: `#3f0791`; `--text-secondary`: `#3f0791`; `--border-default`: `#3f0791`
- dark: `common.md` dark tokens under `@media (prefers-color-scheme: dark)` and `.dark` with contrast pairing enforced
- shape: `--radius-sm`: `15px`; `--radius-md`: `20px`; `--radius-lg`: `25px`; `--radius-pill`: `52px`; `--radius-full`: `9999px`; cut-corner `25px 25px 25px 0px` for image/translucent panels; footer input `30px` radius; `--shadow-md`: `rgba(0,0,0,0.08) 0px 15px 50px 0px`; `--shadow-lg`: `rgba(0,0,0,0.1) 0px 20px 60px 0px`; `--spacing-gap`: `10px`
- motion: inherit `common.md` (`--transition-fast`, `--transition-normal`, `--ease-standard`)

## TYPOGRAPHY & ICONS
- fonts: `--font-base` / `--font-poppins`: `'Poppins', sans-serif` (400,500,600,700,900); `--font-mabry-pro`: `'Arial Black'` (Mabry Pro substitute, 900) for review proof
- scale: `--text-body` Poppins 400 `16px/1`; `--text-nav` Poppins 700 `16px/1` (uppercase); `--text-review-proof` Mabry Pro/Arial Black 900 `16px/1.2`; selector pills Poppins 600 `18px/27px`; `--text-price-label` Poppins 700 `24px/1.25`; `--text-product-card-heading` Poppins 700 `32px/1.25` (uppercase); `--text-hero-heading` Poppins 700 `60px/1.05` (`63px` line-height); `--text-section-heading` Poppins 700 `64px/1`; `--text-display` Poppins 700 `80px/1`
- icons: Google Material Symbols; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Deep Concord (`#3f0791`) filled conversion buttons (`20px` radius); Marshmallow (`#fefefe`) selector pills (`52px` radius, `2px` `#3f0791` outline, Poppins 600 `18px/27px`); Marshmallow outlined `52px`-radius header bundle button
- card: Merchandise tiles (`#fefefe`, `25px` radius, no heavy shadow); elevated cards use only `--shadow-md` or `--shadow-lg`; image/translucent panels use `25px 25px 25px 0px` cut-corner
- other: Footer signup input (transparent fill, `#fefefe` text/border, `30px` radius, inset ring); category controls (`#cac4f4` Soft Grape)

## SECTIONS
- header: compact bar over Electric Grape, `#fefefe` Poppins 700 `16px/16px` uppercase labels, `#fefefe` outlined `52px`-radius bundle button right, theme toggle
- hero: Electric Grape (`linear-gradient(45deg, #e30ba6, #5b00ed)`) field; left dense product still-life placeholder; right `#fefefe` Poppins 700 `60px/63px` headline + 2x2 grid of Marshmallow selector pills (`2px` `#3f0791` outline, `52px` radius, Poppins 600 `18px/27px`)
- features: 3 Marshmallow (`#fefefe`) merchandise tiles (`25px` radius), product cutout, price (`24px/1.25`), Poppins 700 `32px/40px` uppercase name, Mabry Pro 900 `16px` review proof, Deep Concord (`#3f0791`) shop button
- how_it_works: 3 steps with Material icons and text
- testimonials: cards with Mabry Pro 900 `16px/1.2` review proof stamps
- pricing: 3 tiers with Deep Concord (`#3f0791`) conversion buttons (`20px` radius)
- faq: accordion with expand/collapse
- cta: Electric Grape field with conversion button
- footer: Midnight Cereal (`#000000`) ground, signup input (transparent fill, `#fefefe` text/border, `30px` radius, inset ring), secondary links

## DO / DONT
- do: default canvas Lilac Aisle (`#dad9ff`); alternate Lilac Aisle, Sky Scoop, Marshmallow (`#fefefe`), and Electric Grape fields; use Deep Concord (`#3f0791`) for headings/outlines/buttons; use Poppins 700 `60px/63px` or `64px/64px` headlines; use `52px` outlined selectors, `20px` filled buttons, `25px` card corners, `25px 25px 25px 0px` cut-corners
- dont: no `#000000` for headings or conversion buttons; no `4px`/`8px`/`12px` button radii; no display weights below 700; no pastel text; no heavy shadows on basic tiles; no neutral lifestyle photos; no single purple background; never `#ffffff` instead of `#fefefe`; no "Magic Spoon" brand/logo/trademarks/product names
