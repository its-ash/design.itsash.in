# THEME: Coastal Soundstage (Bose Style)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: flat, photography-led coastal retail soundstage with crisp `1px` rules, surface-stepped neutrals, and oversized condensed display headlines
- brand: invent fictional audio brand, fictional product names, and English copy; never use "Bose", its logo, trademarks, or real product names; use sized placeholder URLs (e.g. `https://picsum.photos`), no real brand assets

## TOKENS
- light: `--color-soprano-white:#ffffff` (`--bg-primary`; use `#fefefe` where near-white needed); `--color-studio-mist:#f8f8f8` (`--bg-secondary`/`--secondary`); `--color-warm-porcelain:#f1efee`; `--color-bass-black:#131317` (`--primary`/`--text-primary`); `--color-countertenor-gray:#b4bec7`; `--color-steel-gray:#949494` (`--border-default`); `--color-charcoal-helper:#40464b` (`--text-secondary`); `--color-pure-black:#000000`; `--color-quiet-placeholder:#545454`; `--color-chord-blue:#005bff` (inline learning links only)
- dark: `@media (prefers-color-scheme: dark)` and `.dark` switching bg/text vars seamlessly; light bg pairs with dark text, dark bg with light text
- shape: `--radius-sm:2px` (buttons); `--radius-md:88px` (status badges); `--radius-lg:9999px` (pill search); `0px` square corners on cards/banners/announcement; `--shadow-sm:none`; `--shadow-md:none` (flat surfaces separated by `1px` `#ffffff` or `#949494` rules and white -> mist -> porcelain shifts); `--spacing-gap:16px`; spacing scale `--spacing-4`..`--spacing-120` (`4, 8, 12, 16, 24, 32, 40, 48, 56, 64, 72, 120 px`)
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-bose-headline` = `Dosis` (Google Fonts condensed display substitute); `--font-bose-text` / `--font-base` = `Arial, Helvetica Neue` sans-serif stack
- scale: `--text-microcopy`: `12px/1.33` (400); `--text-nav`: `15px/1.2` (400, uppercase); `--text-body`: `16px/1.5` (400); `--text-button-label`: `16px/1.5` (500); `--text-body-strong`: `18px/1.5` (500, `-0.36px` tracking); `--text-campaign-support`: `24px/1.5` (500); `--text-heading`: `32px/1.2` (400, `0.96px` tracking); `--text-display`: `60px/0.88` (900, `1.2px` tracking); `--text-hero-display`: `96px/0.88` (900, `1.44px` tracking)
- icons: Google Material Symbols/Icons only (no inline SVGs/local icon files); thin monochrome black outline utility icons

## COMPONENT OVERRIDES
- btn: White Hero Explore Button (`#ffffff` fill, `#131317` text & border, `2px` radius, `12px 24px` padding, uppercase `16px` weight 500, `0.8px` tracking); Inline Hero Shop Link (transparent, `#ffffff` uppercase text, no padding/radius, thin directional arrow); Outlined Product Purchase Button (`#ffffff` fill, `1px #131317` border, `#131317` label, `2px` radius, `12px 24px` padding, uppercase `16px` weight 500, `0.8px` tracking); Dark Purchase Fill (`#131317` fill, `#ffffff` text, `2px` radius, same padding)
- card: Trending Product Tile = square-cornered `0px` `#f8f8f8` surface, no shadow, `1px` white separators; upper isolated product photo on pale neutral bg; lower `#131317` title, price, color label, swatches, badge, rating in compact `12px/16px` text; Testimonial card = white, `1px #949494` border, `0px` radius, no shadow
- other: Product Status Badge (`#131317` fill, `#ffffff` text, `88px` radius, `4px 12px` padding); Color Swatch (circular `50%` swatches inside `50px` padded `#f8f8f8` disc, active `1px #131317` ring, inactive `#949494` outline); Pill Search Field (`#f8f8f8` surface, `9999px` radius, `16px 24px` padding, `#545454` placeholder, `#000000` search icon, no shadow)

## SECTIONS
- header: flat `#ffffff` utility bar (`1px` rule, no shadow) with left-aligned `#131317` `15px/18px` uppercase nav, centered wordmark, right-aligned utility icons + pill search + theme toggle; framed above by flat full-width `#b4bec7` announcement strip (`12px/1.33` `#131317` centered text, far-edge close icon)
- hero: full-bleed square-cornered photographic campaign panel (tightly cropped muted coastal neutral or saturated studio portrait/product-worn scene, darkened lower portion); lower-left `#ffffff` copy: `96px/84px` weight 900 (`1.44px` tracking) title, `24px/36px` weight 500 support, White Hero Explore Button + Inline Hero Shop Link
- features: 3 Trending Product Tiles (`#f8f8f8`, `0px` radius, `1px` white separators) with upper isolated product imagery, lower status badge, color swatches, rating, Outlined Product Purchase Button; desktop 4-col rail pattern uses pagination dots & circular prev/next controls below
- how_it_works: 3 `#f8f8f8` square-cornered tiles, no shadow, `1px` white separators; step numbers `32px/1.2` weight 400 (`0.96px` tracking), body `16px/1.5`
- testimonials: white `0px`-radius cards with `1px #949494` border, no shadow; `18px/1.5` weight 500 quote, `14px/1.33` attribution, optional `100%`-radius avatar with `1px #131317` border
- pricing: 3 `#f8f8f8` square-cornered cards separated by `1px` white gutters, no shadow; tier name `32px`, price `60px` weight 900 (`1.2px` tracking), `16px` feature list, Outlined Purchase Button (featured tier may use `#131317` dark fill with `2px` radius)
- faq: white surface accordion separated by `1px #949494` rules; `16px` weight 500 question, `16px/1.5` answer, Material Symbols toggle
- cta: contained Campaign Image Hero panel (split-image fashion photography, no decorative frame, darkened lower-left `#ffffff` copy): `60px/53px` weight 900 (`1.2px` tracking) title, `24px` support, White Hero Explore Button
- footer: dense white utility zone with `1px #949494` top rule, no shadow; `#40464b` `14px/1.33` links, uppercase `12px` section labels, secondary links, newsletter pill search field, Material Symbols social icons, copyright

## DO / DONT
- do: keep all surfaces flat (no card/header/search/button shadows); separate layers with `1px` `#ffffff`/`#949494` rules and surface tone shifts; keep photography dominant over text in campaign panels
- dont: never round card corners (`0px` required); never replace display font with wide geometric sans or use it below `32px`; never make all buttons dark-filled (`#ffffff` bordered controls over imagery/product surfaces); never use `#005bff` as filled action background (inline learning links only); no gradients; never use `#949494` for body copy (fine borders/inactive outlines only)
