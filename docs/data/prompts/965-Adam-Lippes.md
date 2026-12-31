# THEME: Adam Lippes
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Monochrome editorial atelier on warm cream paper; zero chromatic accents or decorative gradients, `0px` sharp corners (except badges/pills), `1px` Onyx hairline rules as primary structural dividers, dense uppercase tracking; photography provides visual interest while UI recedes.
- brand: Invent plausible fictional brand name, product, and English copy; never use "Adam Lippes", its logo, trademarks, or product names.

## TOKENS
- light: `--color-bone-canvas:#fefcf8` (`--bg-primary`, warm off-white canvas, never pure white); `--color-press-white:#fefefe` (card/input/overlay/navbar surfaces, use `#fefefe` not `#ffffff`); `--color-onyx-black:#000000` (primary text, hairlines, filled buttons, icons, swatch borders); `--color-graphite:#403f3e` (secondary text/icons); `--color-carbon:#121212` (deep alt-black); `--color-iron:#1d1d1d` (refined button borders); `--color-slate:#2f2f2f` (mid-emphasis labels); `--color-stone:#4c4c4a` (secondary body, subtle borders; note carousel arrow also specifies `#b2b0ae`); `--color-ash:#b2b0ae` (light neutral action fill on dark surfaces). Shadows: `--shadow-sm:rgba(0,0,0,0.05) 0px 4px 5px 0px`; `--shadow-md:rgba(0,0,0,0.15) 0px -8px 24px 0px`. Zero chromatic accents.
- dark: Invert to dark monochrome canvas with light text, preserving monochrome editorial character (zero chroma) and contrast pairings.
- shape: compact density; spacing scale `--spacing-5` through `--spacing-40` (`5,6,8,9,10,12,13,14,15,16,17,20,24,30,32,40px`); max-width `1440px`; section gap `48px`; card pad `16px`; element gap `10px`; `--radius-sm/md/lg:0px` (cards/buttons/dividers), badges `40px`, pills `1000px` (cart badge `~16px` circle, carousel arrow `24x24px` circle).
- motion: Subtle image zoom or text underline on product cards (no hover lift); `transition: var(--transition-normal)` respecting `prefers-reduced-motion`.

## TYPOGRAPHY & ICONS
- fonts: `--font-base`: `'Jost', sans-serif` (sub for Optima; fallback `Jost, "Avenir Next", "Futura PT", "ITC Avant Garde Gothic", sans-serif`), weight `400`; never use Arial as primary face.
- scale: `--text-caption:10px`; `--text-body:14px` (lh `1.2-1.5`, tracking `0.0310em`); `--text-heading:24px` (tracking `~0.74px`); nav/button labels uppercase `11-12px` weight `400` tracking `0.0640em`; text links `16px` lowercase.
- icons: Google Material Symbols/Icons only; no raw inline SVGs or local icon files.

## COMPONENT OVERRIDES
- btn: Filled Onyx: `#000000` bg, `#fefefe` text, Jost `12px` uppercase `400`, tracking `0.0640em`, pad `12px 20px`, radius `0px`, no shadow; hover inverts to white bg, black border, black text. Ghost: transparent/`#fefcf8` bg, `1px solid #000000`, `#000000` text, same type/pad/radius.
- card: Product/Feature Card: `#fefefe`/transparent bg, borderless, `0px` radius, `16px` pad; seamless-white photo; lowercase `14px` `#000000` name left + price/value right; horizontal `8x8px` square color swatches (`0px` radius, `1px solid #000000`, `5px` gap; active gets heavier border/filled interior); no hover lift (subtle zoom/underline only). Category Banner Card: photo is card (borderless/bg-less), left-third overlay (`24px` `#000000` heading, `14px` `#4c4c4a` subtext, Filled Onyx CTA).
- other: Top Nav: fixed `~60px` full-width `#fefefe`, `1px #000000` bottom border, `--shadow-sm`, `z-index:--z-dropdown`; left 5 uppercase Jost `11px` links (`0.0640em` tracking); center stacked 2-line uppercase wordmark (`0.0640em`); right `"SEARCH"` label + account icon + cart icon w/ `~16px` `#000000` circular count badge (white numeral); mobile collapses to Material hamburger + drawer. Carousel Arrow: `24x24px` `#b2b0ae` circle, centered black arrow, borderless/shadowless. Email Signup Bar: full-width `#fefcf8`, `1px solid #000000` top border, pad `16px 0`, left `12-14px` `#000000` copy, right `"+"` expand icon. Text Link: `16px` lowercase `#000000`, underline on hover. Promo Hairline Rule: `1px solid #000000` primary horizontal divider.

## SECTIONS
- header: Fixed `60px` `#fefefe` top nav bar (5 left links, stacked center wordmark, search/account/cart+badge right, theme toggle).
- hero: Full-bleed editorial photo (`picsum.photos` placeholder URL, no real imagery) with vertically centered left-third overlay (`24px` Jost `400` `#000000` `~0.74px` tracking heading, `14px` `#4c4c4a` subtext, Filled Onyx CTA).
- features: Responsive grid (5-col desktop scaling down) of borderless `0px`-radius Product/Feature cards (image, lowercase title + price, `8x8px` swatches).
- how_it_works: 3 steps with hairline-marked numbered markers (zero chroma), Material icon, title, description; flex row -> column mobile.
- testimonials: 2-3 editorial quote blocks with `1px` hairline rules and attribution, no colored avatars.
- pricing: 3 tier cards with `1px` hairline borders, feature lists, Filled/Ghost CTAs; highlighted tier via heavier border weight (not color).
- faq: Accessible `<details>`/`<summary>` or custom widget accordion with `1px` hairline dividers.
- cta: Full-width strip with heading + Filled Onyx button.
- footer: Full-width `#fefcf8` Email Signup Bar (`1px #000000` top rule, `"+"` expand icon), secondary monochrome links, copyright.

## DO / DONT
- do: Use `#fefcf8` warm cream canvas and `#fefefe` elevated surfaces; enforce zero-chroma monochrome; keep `0px` sharp corners (except `40px` badges, `1000px` pills, small circular cart badge & carousel arrows); divide sections with `1px solid #000000` hairlines; differentiate tiers/states via border weight and inversion.
- dont: Never use chromatic accents, gradients, Arial as primary font, inline SVGs, real brand imagery/trademarks, or hover-lift transforms on product cards.
