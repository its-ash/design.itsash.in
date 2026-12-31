# THEME: Abetterlou
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: "Embers on saddle leather"; warm dark "private clinic at dusk" system with coffee-black canvas, warm cream type, single amber action accent, and 9999px pill controls on 6px structural surfaces
- brand: invent fictional brand name, product, and English copy; never use "Abetterlou" or real brand names, logos, or trademarks; single naming convention (BEM or fixed utilities)

## TOKENS
- light: `--color-warm-cream:#fff1e0` (inverse light bands e.g. FAQ); `--color-soft-cream:#f1f1f1`; near-white `#fefefe` only where needed; on Cream surfaces use `#140b00` primary text
- dark: default dark system; `--color-espresso:#140b00` (`--bg-primary`); `--color-midnight-cocoa:#0b0600` (`--bg-secondary`, footer/recessed); `--color-warm-cream:#fff1e0` (`--text-primary`); `--color-driftwood:#85796c` (`--text-secondary`); `--color-walnut:#43392d` (`--border-default`, hairlines); `--color-cedar:#4f4538` (input border); `--color-burnt-edge:#181109`; `--color-amber-forge:#ffb442` (`--primary`, action fill only); `--text-success`; `--text-error`; `--border-error`; `--border-success`
- shape: `--radius-sm:6px`; `--radius-md:6px` (nav, cards, structural surfaces); `--radius-lg:9999px` (buttons, inputs, inline links, icon circles, badges); `--shadow-sm:none`; `--shadow-md:none` (flat, depth via contrast + 1px Walnut hairlines); spacing 4,6,8,9,10,12,13,14,16,20,24,28,32,52,72,152px (max-width 1200px, section gap 52px, card padding 12px, element gap 12px); `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: `--font-base` PP Neue Montreal (Google Fonts substitute Inter); weights 400 and 500 only (no 600+); OpenType `"ss01" on, "kern" on, "liga" on`
- scale: caption 12px (lh 1.4, ls 0.12px); body 14px (lh 1.5); body-lg 16px; subheading 19px; heading-sm 22px (ls -0.05px); heading-lg 35px (ls -0.21px); display 43px (ls -0.3px); display-lg 55px (ls -0.44px); hero 73px (ls -0.8px); hero-xl 81px (ls -1.13px); tight negative tracking on 22px+
- icons: Google Material Symbols/Icons; monochrome `#fff1e0` line icons ~16-20px inside 40px circular `#43392d`-bordered containers; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Amber Filled Pill (`#ffb442` fill, `#fff1e0` text, 9999px radius, 12px 15px padding) + optional 36px Amber Forge arrow icon circle; Cream Outlined Pill (9999px radius) beside Amber pill for secondary hierarchy
- card: feature card transparent surface, `1px solid #43392d` bottom border only, 12px padding, 40px circular Walnut-bordered icon container, 14px weight 500 `#fff1e0` title + 14px weight 400 `#85796c` body, 12px icon-to-text gap; structural card frames use 6px radius (never 9999px)
- other: pill input (transparent, `1px solid #4f4538`, 9999px radius, 12px vertical padding, 14px `#85796c` placeholder -> `#fff1e0` input, focus border `#ffb442`); badge/tag (`#43392d` fill or outlined Cream, 9999px radius, 4-10px vertical padding, 12px text); optional clock-dial data graphic (`#0b0600` Midnight Cocoa band, 60 `#fff1e0` dots ring, vertical pendulum line, 69px numeric readout, 13px label)

## SECTIONS
- header: transparent -> solid `#140b00` on scroll; fictional monogram left, nav links center, outlined Cream pill ("Patient Portal") + Amber filled pill ("Join the list") right; 6px radius on nav inner elements
- hero: full-bleed masculine golden-hour lifestyle photography (60+ men) with `#140b00` scrim; split layout: left rail 73px weight 400 `#fff1e0` (ls -0.80px, lh 1.0) headline + 16px weight 400 `#85796c` subtext (max-width 440px) + Amber Filled Pill CTA + 36px Amber arrow circle, right side photograph
- features: 3-up feature grid on `#140b00` canvas, transparent surfaces with `1px solid #43392d` bottom hairlines
- how_it_works: 3 numbered steps with title + body in Espresso/Cream hierarchy
- testimonials: quote cards with author attribution
- pricing: 3 tiers with price, feature list, CTA button
- faq: inverse `#fff1e0` Warm Cream surface; full-width rows, `1px solid #43392d` separator, question 17px weight 500 `#140b00`, `+` icon right in `#140b00`, 14px vertical padding
- cta: centered headline + Amber Filled Pill button
- footer: `#0b0600` Midnight Cocoa surface, `#fff1e0`/`#85796c` content, compact rows, 12px caption legal text, secondary links

## DO / DONT
- do: reserve `#ffb442` for primary actions and 1-per-section accents only; 9999px pill radius on controls and 6px on cards/nav; weights 400/500 only; tight negative tracking at 22px+; 52px section spacing, 12px element gaps; left-align headlines; flat elevation via contrast and 1px Walnut hairlines
- dont: no second chromatic accent; no `#000000` or `#ffffff` (stay in `#140b00`->`#fff1e0` band, `#fefefe` only if needed); no box-shadows, blurs, or glows; no pill button inside 6px card frame or 9999px card; no body text <14px or >18px; no amber text on light Cream sections; max 2 font weights per screen
