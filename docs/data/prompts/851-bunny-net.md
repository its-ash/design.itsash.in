# THEME: Orbital Rabbit Relay (bunny.net Style)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: bright sky-blue orbital cloud relay aesthetic with deep launch-bay navy containers and warm coral-orange conversion accents
- brand: invent fictional brand, product, and English copy; never use "bunny.net", its logo, trademarks, or real product names

## TOKENS
- light: `--color-cloud-canvas:#e1f2ff` (default page bg, never pure white); `--color-ice-surface:#eff8ff`; `--color-white-surface:#fefefe` (near-white surfaces); `--color-mist-divider:#d3e2f1`; `--color-graphite:#666666`; `--color-edge-navy:#183d6d` (light-surface headings); `--color-launch-bay:#051e38`; `--color-network-deep:#022e57`; `--color-signal-blue:#8bb3da`; `--color-signal-orange:#fd8d32`; `--color-coral-launch:linear-gradient(180deg, #ff7a53, #ffa84a)`; `--color-comet-spectrum:linear-gradient(85.19deg, #ff2a64 -133.27%, #ffaf48 105.93%)`
- dark: define `@media (prefers-color-scheme: dark)` and `.dark` overrides; pair light bg with dark text and dark bg with light text
- shape: `--radius-sm:6px`; `--radius-md:10px`; `--radius-lg:20px`; `--shadow-sm:0px 4px 11px rgb(212, 211, 221)`; `--shadow-md:0px 6px 40px rgba(0, 0, 0, 0.04)`; max-width `1140px` centered; `--spacing-gap:15px` (element gap); `--section-gap:32px`; card padding `30px`; comfortable density
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; `--z-dropdown:100`; `--z-modal:1000`; `--z-toast:2000`

## TYPOGRAPHY & ICONS
- fonts: `--font-base` = `Rubik` (Google Fonts, weights `400, 500, 600, 700`); fallbacks `Arial Rounded MT Bold` (headings), `Arial` (body); OpenType `"kern"`
- scale: `--text-caption:400 14px/2.07 Rubik`; `--text-body:400 18px/1.2 Rubik`; `--text-card-title:700 20px/1.3 Rubik`; `--text-rating:700 28px/1 Rubik`; `--text-section-heading:700 45px/1.2 Rubik`; `--text-promo-heading:700 45px/1.3 Rubik`; `--text-hero-display:700 54px/1.2 Rubik`
- icons: Google Material Symbols/Icons only (no inline SVGs/local icon files); directional arrow on hero CTA, step icons, quote/star icons, pricing check icons, accordion expand/collapse icons

## COMPONENT OVERRIDES
- btn: primary conversion CTA uses `--color-coral-launch` gradient, white Rubik 500 (`20px/24px` in hero), `6px` radius, directional arrow icon; outlined nav login uses transparent fill, `1px` white border, white `16px/19px` Rubik 400, `6px` radius, `10px` padding; nav get-started uses `--color-coral-launch`, white Rubik 500, `6px` radius, compact `5px-10px` nav padding
- card: White Surface (`#fefefe`), `10px` radius, `--shadow-md` (`0px 6px 40px rgba(0, 0, 0, 0.04)`); feature capability card padding `18px 20px 18px 32px`
- other: partner logo rail below hero in muted dark gray or Edge Navy, grayscale, low visual hierarchy

## SECTIONS
- header: floating dark translucent navy bar (`20px` radius) over hero; white `16px/19px` Rubik 400 links, `15px` horizontal gap, `5px-10px` control padding; outlined login + Coral Launch get-started buttons + theme toggle
- hero: Launch Bay (`#051e38`) container, `20px` radius, deep blue illustrated backdrop; left col: white Rubik 700 `54px/64.8px` headline, white Rubik 400 body copy, Coral Launch trial button + white or Signal Blue `14px/22px` reassurance line; right side: large contained mascot-and-rocket illustration; partner logo rail directly below
- features: 3 cards on Cloud Canvas; centered Edge Navy Rubik 700 `45px/54px` heading, Edge Navy Rubik 400 `24px/38px` supporting line; two columns of White Surface capability cards around central rabbit technician illustration preserving generous empty blue space; compact colorful product illustration beside Edge Navy Rubik 700 `20px/26px` title and Edge Navy body
- how_it_works: 3 evenly spaced step blocks on Cloud Canvas; Edge Navy headings/body, `15px` content gaps, `32px` section gap, Material Symbols step icons
- testimonials: Cloud Canvas or Ice Surface band; White Surface cards, `10px` radius, Edge Navy text, compact padding; rating display (`Rubik 700 28px`), Material Symbols quote/star icons
- pricing: 3 tiers on Cloud Canvas; White Surface cards, `10px` radius, `--shadow-md`; highlighted tier uses Launch Bay or Network Deep bg, white text, Coral Launch CTA; feature lists with Material Symbols check icons
- faq: Cloud Canvas accordion; Edge Navy headings, smooth CSS expand/collapse, Material Symbols icons
- cta: Network Deep (`#022e57`) `10px`-radius banner, `30px 32px` padding; left-aligned white Rubik 700 `45px/58.5px` heading, Coral Launch conversion button, Signal Blue supporting note; right-aligned rocket illustration
- footer: Cloud Canvas base, multi-column nav; Edge Navy branded links, Graphite secondary text, thin `#e1f2ff` separators, secondary links
- extra: Hiring Corner Widget: small white card anchored at lower-left viewport edge, `10px` radius, compact padding, illustrated bunny character, Edge Navy `18px` Rubik text, small Edge Navy close control

## DO / DONT
- do: use Cloud Canvas `#e1f2ff` as default page canvas and `#fefefe` for white surfaces; set light-surface headings in Edge Navy `#183d6d`; keep `10px` card radius and `6px` button radius; use invented English copy
- dont: never replace Cloud Canvas with pure white across whole page; never use Coral Launch or Signal Orange as universal status-color system; never render light-surface headings in black; never make feature cards square or pill-shaped; never apply shadows heavier than `0px 6px 40px rgba(0, 0, 0, 0.04)` to standard white cards; never substitute filled blue conversion buttons for Coral Launch gradient; never set public nav links above `16px/19px` or heavier than Rubik 400
