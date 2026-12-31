# THEME: AVNIER
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Nocturnal film-set industrial aesthetic; binary black-and-white system, technical monospace utility copy, oversized display category labels, low-key equipment photography, sharp square controls; purple/warm production light stays inside imagery only
- brand: Fictional brand, wordmark, product names, and English copy only; never use "AVNIER" or any real brand trademarks

## TOKENS
- light: `--color-white:#ffffff` (default canvas; `#fefefe` where near-white needed); `--color-black:#000000` (`--primary` light, full-bleed hero/footer bands); `--color-charcoal-ink:#0a0a0a`; `--color-focus-gray:#737373`; `--secondary:#ffffff` (light)
- dark: `--primary:var(--color-white)`; `--secondary:var(--color-black)`; abrupt `#000000`/`#0a0a0a` and `#ffffff` contrast pairing via `.dark` and `@media (prefers-color-scheme: dark)`
- shape: `--radius-sm/md/lg:0px` (cards, images, inputs, buttons all `0px`; sole exception is circular floating black close control); `--shadow-subtle:0 0 0 1px #000000`; `--shadow-subtle-2:0 0 0 1px rgba(0,0,0,0.55)` (no soft drop shadows; flat surfaces separated by 1px black/white rules); `--spacing-4`..`--spacing-80` (`4,5,8,10,12,13,15,16,19,20,22,24,27,30,50,80` px); `--spacing-gap:10px` (compact gap), section gap `50px`, card padding `30px`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-space-mono:"Space Mono"` (w400; substitute "IBM Plex Mono"); `--font-avnier-font` / `--font-base`: substitute `"Space Mono"` (w400, 500) for broad compact display face
- scale: `--text-utility-link` (Space Mono 400 `12px`/1.4/`0.996px`); `--text-body` (`13px`/1.2); `--text-footer-heading` (`14px`/1.43/`20.02px`); `--text-account-label` (`14px`/1.2); `--text-image-panel-heading` (display 500 `15px`/1.14/`17.1px`); `--text-hero-heading` (display 500 `25px`/1.18/`29.5px`); `--text-editorial-heading` (display 500 `33px`/1.3/`42.9px`); `--text-category-heading` (display 500 `55px`/1.18/`64.9px`)
- icons: Google Material Symbols/Icons; thin outlined white/black line drawings with technical equipment-label character (square search/account/bag, circular outlined play-arrow, right-aligned thin triangle arrows, plus-sign separators, diagonal cross close)

## COMPONENT OVERRIDES
- btn: Dark hero discovery link (transparent bg, `0px` radius, 0 padding, white uppercase mono text beside circular 1px white-outlined play-arrow icon); Black Skip Button (`#000000` fill, `#ffffff` Space Mono `15px` uppercase `1px` tracking, padding `9px 30px 11px`, `0px` radius); circular Close Control (`#000000` circle with white diagonal cross)
- card: `0px` radius, 1px rules, shadowless, `30px` padding; Editorial Image Tile (edge-to-edge sharp dark tiles, eyebrow Space Mono `13px` white, title display `15px`/`17.1px` w500 white, right arrow)
- other: Newsletter email field (transparent on `#000000`, 1px `#ffffff` border, `#ffffff` text, `0px` radius, padding `15px 50px 15px 0px`, right-aligned outlined arrow submit); Shipping Utility Strip (`#ffffff`, Space Mono `13px` uppercase `#000000`, plus-sign separators, `10px` gap)

## SECTIONS
- header: Minimal top nav on `#000000` hero: Space Mono `13px` uppercase `#ffffff` links, centered white wordmark, thin outlined square search/account/bag icons
- hero: Black split carousel: dark equipment/product photo left (merging with `#000000`), `#000000` info panel right, white title `25px`/`29.5px` w500, Space Mono `13px` uppercase white copy, 1px white carousel rule with numbered stops (`0px`), dark hero discovery link
- features: 3 sharp `0px` ruled shadowless cards
- how_it_works: 3 steps
- testimonials: Monochrome ruled testimonials
- pricing: 3 tiers
- faq: Ruled FAQ list
- cta: Transparent text-and-arrow discovery link or Black Skip Button
- footer: `#000000` band divided by 1px `#ffffff` rules: 4-block service benefit row (thin white line icons + Space Mono `12px` uppercase white copy, `10px` gap), ruled link columns (`14px`/`20.02px` white titles + smaller links), newsletter email field, legal/payment row
- extra: White Editorial Introduction (`#ffffff` full-width, offset text block, `33px`/`42.9px` w500 `#000000` uppercase heading, Space Mono `13px` uppercase paragraph, outlined black play-arrow link); Category Index Row (`#ffffff`, 1px `#000000` top rules, `55px`/`64.9px` w500 `#000000` uppercase labels, small counts, right-aligned thin triangle arrow, `0px`); Editorial Image Tile grid; Shipping Utility Strip; low-key close crops of bags, garments, hardware, work surfaces

## DO / DONT
- do: `#ffffff` default canvas, `#000000` full-bleed hero/footer bands; Space Mono `12-15px` for nav/labels/footer/inputs; display `55px`/`64.9px` w500 `#000000` on `#ffffff` for category labels; 1px black/white rules instead of shadows; `0px` radius on cards/images/buttons/inputs; `50px` section gaps, `30px` card padding, `10px` compact gaps; dark near-monochrome photography with color contained in imagery
- dont: no saturated accents, gradients, colored status pills, or tinted button fills; no round commerce controls beyond circular close; no soft drop shadows; no large headings in Space Mono when display scale applies; no lowercase/sentence-case for nav/utility/category/metadata; do not turn every link into a filled button (keep transparent text-and-arrow discovery links); no bright high-key lifestyle photography
