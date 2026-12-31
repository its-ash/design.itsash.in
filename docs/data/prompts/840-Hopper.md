# THEME: Hopper
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: bright consumer travel-booking aesthetic; full-bleed rounded destination photography, flat tonal `#f6f6f6`/`#ededed` bands, crisp `1px` dividers, `#1878ec` conversion accents
- brand: invent fictional travel brand, product, and English copy; never use "Hopper", its logo, trademarks, or product names; no lorem-ipsum-only where real copy expected

## TOKENS
- light: `--color-hopper-blue`: `#1878ec`; `--color-white`: `#ffffff` (use `#fefefe` where near-white needed); `--color-cloud`: `#f6f6f6`; `--color-mist`: `#ededed`; `--color-divider-gray`: `#d9d9d9`; `--color-ink`: `#111111`; `--color-graphite`: `#606060`; `--color-placeholder-gray`: `#b3b3b3`
- dark: `common.md` dark tokens under `@media (prefers-color-scheme: dark)` and `.dark` with contrast pairing enforced
- shape: base `4px`; spacing scale `--spacing-*`: `4,8,12,16,20,24,28,32,40,48,56px`; section gap `48px`, card padding `12px`, element gap `8px`; radii: cards `16px`, links `4px`, pills `9999px`, images `32px`, inputs `0px`, buttons `1000px`, compact controls `12px`, circular utility `50%`; shadows: `--shadow-sm`, `--shadow-md` used sparingly (rely on tonal shifts and `1px` `#d9d9d9` borders)
- motion: inherit `common.md` (`--transition-fast`, `--transition-normal`, `--ease-standard`)

## TYPOGRAPHY & ICONS
- fonts: `--font-base`: `'Nunito Sans', sans-serif` (Proxima Nova substitute; weights 400,600,700,800)
- scale: `--text-destination-link` `14px/1.43` 400; `--text-body` `16px/1.5` 400; `--text-nav` `16px/1.5` 600; `--text-section-heading` `20px/1.4` 700; `--text-card-heading` `24px/1.33` 700; `--text-app-heading` `32px/1.25` 800; `-0.16px` letter-spacing on tightened `16px` UI text
- icons: Google Material Symbols (compact white or dark line symbols); no raw inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: circular `#1878ec` search submit (`9999px` radius); transparent sign-in (`1px solid #ffffff`, `12px` radius, `8px 24px` padding); circular utility icon button (`1px solid #ffffff`, `50%` radius, `8px` padding); common controls `8px 12px` padding, `8px` gap
- card: flat `#f6f6f6` feature cards (`16px` radius, `0` shadow, `0` internal padding, image-first, `1px solid #d9d9d9` border only when separating from `#ffffff`); `#1878ec` promotional tile (`32px` radius, `0` shadow, white copy/icons)
- other: horizontal booking search bar (`#ffffff` pill, `9999px` radius, `1px solid #d9d9d9` field dividers, `0px` individual input radius, `#111111` values, `#b3b3b3` placeholders, padding `25px 4px 7px 24px`)

## SECTIONS
- header: transparent overlay nav inside hero over destination photo; `#ffffff` `16px/24px` 600 labels + white line icons; right-aligned transparent sign-in (`12px` radius) and circular icon button (`50%` radius), theme toggle
- hero: contained destination photograph (`32px` radius) with overlay nav and centered horizontal white pill booking search bar (`9999px` radius) containing `0px`-radius fields, `1px #d9d9d9` dividers, and inset right circular `#1878ec` search submit button
- features: 3 flat `#f6f6f6` cards (`16px` radius, no shadow, no internal padding, image-first, `1px #d9d9d9` border where needed)
- how_it_works: `#ffffff` band, 3 numbered steps with `#1878ec` accents, `1px #d9d9d9` dividers, compact headings
- testimonials: `#ffffff` surface, `#111111` quote text, `#606060` attribution, subtle `1px #d9d9d9` borders
- pricing: 3 flat tiers (`#f6f6f6` standard with `1px #d9d9d9` border if needed; highlighted tier as `#1878ec` promotional tile with `32px` radius, no shadow, white copy/icons)
- faq: `#ffffff` accordion, `1px #d9d9d9` dividers, `#111111` questions, `#606060` answers
- cta: `#1878ec` promotional tile (`32px` radius, no shadow, white copy) or `#ffffff` surface with `#1878ec` button
- footer: `#ededed` Mist band; `20px/28px` 700 `#111111` section heading; 4 columns of `#1878ec` `14px/20px` 400 links (`8px` vertical rhythm); `#606060` secondary text
- extra: app acquisition section with `32px/1.25` 800 heading, QR code and store-rating graphics as functional proof

## DO / DONT
- do: use `#ffffff` default content surface and `#f6f6f6`/`#ededed` muted bands; `#111111` headings; `#1878ec` for search submit, destination links, compact promo tiles; `1000px`/`9999px` pill hero/search controls; `32px` radius for hero photo and blue promo tiles; `1px solid #d9d9d9` dividers; `8px 12px` control padding and `8px` gaps
- dont: no drop shadows on `#f6f6f6` cards or `#1878ec` promo tiles; no `#1878ec` as page background; no dark text or filled dark buttons on hero overlay nav; no sharp corners on hero imagery (keep `32px`); no borders thicker than `1px #d9d9d9`; no nav/sign-in/trip links below `16px/24px` 600; no individually rounded search inputs (keep `0px` inside shared pill); no "Hopper" brand/logo/trademarks/product names
