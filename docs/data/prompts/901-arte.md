# THEME: arte* Harvest Editorial
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: harvest editorial; warm wheat-cream canvas, copper ink, forest photography with citron beam type overlays
- brand: invent fictional brand name, product, and English copy; never use "arte*", its logo, trademarks, or product names

## TOKENS
- light: `--color-wheat-cream:#e5dccd` (sole page canvas, card surfaces); `--color-harvest-copper:#ab5700` (default body/list text, hairline borders); `--color-citron-beam:#e8e359` (logo, hero/CTA overlays, accent borders, highlighted tier btn); `--color-morning-glory:#7997ff` (inline highlights, links, focus, step numerals, testimonial authors); `--color-amber-glow:#d99623`; `--color-forest-floor:#214534` (btn borders, deep contrast); `--color-deep-moss:#103d26`; `--color-olive-branch:#568037`; `--color-slate-bloom:#3d549c`; `--color-coral-petal:#e99686`; `#fefefe` where near-white needed
- dark: define dark mode tokens under `@media (prefers-color-scheme: dark)` and `.dark` with paired contrast
- shape: max-width `1200px`; spacing base `4px`; section-gap `80-120px`; card-padding `24px`; element-gap `24px`; radius tags `9999px`, cards `20px`, buttons/interactive `31px`, other `64px`; zero shadows (depth via photography, whitespace, `1px` hairline borders)
- motion: `transition: var(--transition-normal)` respecting `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-poppins` (`Poppins` 400/500, lh `1.40`) body/UI bound to `--font-base`; `--font-parafina` (`Bricolage Grotesque` 500 substitute) display/headings; display weight strictly `500` (never bold >500), lh `0.80-0.90`
- scale: caption `12px/1.4`; body `16px/1.4`; subheading `20px/1.0`; heading-sm `30px/0.9`; heading `56px/0.9`; heading-lg `70px/0.85`; display `104px/0.85`; display-xl `173px/0.80`
- icons: Google Material Symbols/Icons only; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `31px` radius on all interactive elements (never `9999px` or `8px`); `--color-forest-floor` contrast border; highlighted pricing CTA uses `#e8e359` Citron Beam fill
- card: Wheat Cream `#e5dccd` surface; `20px` radius; `1px` Harvest Copper `#ab5700` border; `24px` padding; no shadow, blur, or elevation (outline-only)
- other: inline emphasis switches to `#7997ff` Morning Glory without weight/style change

## SECTIONS
- header: top-right ghost "MENU" pill (transparent, `1px` `#e8e359` border, `31px` radius, `6px 24px` padding, Poppins `13px` uppercase)
- hero: full-bleed forest canopy photo; centered overlaid display brand name (`120px`, lh `0.85`, `#e8e359`); `28px` subheadline below (`24px` gap); bottom `[scroll down]` indicator `12px` `#e8e359`
- features: 3 cards on Wheat Cream canvas (`20px` radius, `1px` `#ab5700` border, `24px` padding, no shadow); Google Icon + Parafina-sub `30px` heading + Poppins `16px` `#ab5700` body
- how_it_works: 3 single-column editorial steps; large display numerals (Parafina-sub `56px` `#7997ff`) + heading + body; `80-120px` vertical gaps
- testimonials: editorial blocks (no card grid); quote Poppins `16px` `#ab5700`, author `#7997ff`
- pricing: 3 tier cards (`20px` radius, hairline border); tier name Parafina-sub `30px`, price `56px`, feature list Poppins `16px`, `31px` pill CTA (highlighted tier filled `#e8e359`)
- faq: accordion using existing elements only (no extra markup beyond structure); questions Poppins `16px` `#ab5700`, answers below
- cta: full-bleed photo with overlaid display headline (Parafina-sub `70-104px` `#e8e359`) + pill btn
- footer: minimal secondary links in Poppins `13px` uppercase `#ab5700` on Wheat Cream canvas

## DO / DONT
- do: keep `#e5dccd` Wheat Cream as the sole canvas bg; overlay type directly on full-bleed photos; edit-mode rule: apply CSS classes to existing elements only and stop/ask if new markup or JS utilities are needed
- dont: never use black/gray for body text; never bold display fonts above 500; never add drop shadows, blurs, elevation, or text-box/gradient scrims over photos; never use `9999px` or `8px` radius on interactive elements
