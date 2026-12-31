# THEME: Adnaut
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Nocturnal mission-control aesthetic lit by a single warm-yellow lamp; near-black warm Carbon canvas, Sodium Yellow single saturated UI accent, ultra-light display typography, bordered Graphite panels, low visual density with dark isometric 3D CSS/icon vignettes.
- brand: Invent fictional brand name, product, and English copy; never use "Adnaut", its logo, trademarks, or product names.

## TOKENS
- dark: `--bg-primary:#1f1d01` (Carbon canvas, never pure black); `--bg-secondary:#282828` (Graphite cards, nav, outlined borders); `--text-primary:#d7d7d7` (Frost body/UI); `--text-secondary:#f2f2f2` (Cloud headlines/display); `--primary:#ffe900` (Sodium Yellow primary CTA fills, active nav, accent cards, wordmark; max ~20% viewport); `--secondary:#00ff1a` (Lime Pulse editorial emphasis, max 1-2 keywords/page); `--color-slate:#707070` (1px hairline borders, dividers); `--color-ash:#8d8d8d` (muted helper text, metadata); `--color-charcoal:#333333` (deep illustration accents); `--color-pure-white:#fefefe` (near-white; `#ffffff` only on yellow fills). Inverted card variants may use `#f2f2f2` or `#1f1d01` interior fill.
- light: Define light canvas paired with dark text and Sodium Yellow accent; maintain contrast pairings across seamless CSS variable switching.
- shape: base `8px`; spacing scale `8,16,24,32,40,48,64,80,96px`; max-width `1280px`; section gap `64px`; card padding `24-32px`; element gap `24px`; radii: tags `4px`, nav `8px`, cards `16px`, buttons `16px`, large panels `24px` (no 0px sharp corners on interactive controls). Elevation: zero drop shadows; `1px solid #707070` on `#282828` over `#1f1d01`; accent cards elevated by `#ffe900` fill alone.
- motion: `transition: var(--transition-normal)` respecting `prefers-reduced-motion`.

## TYPOGRAPHY & ICONS
- fonts: `--font-display`: `Archivo` (`100,300,400`, lh `1.00` large / `1.50`); `--font-base`: `Geist` (`300,400,500,600`, lh `1.00,1.10,1.50`); `--font-mono`: `Geist Mono` (`400,600`, lh `1.00,1.50`). Never mix Archivo and Geist at the same size; display headlines ultra-light `100-300`, never `600+`.
- scale: `--text-caption` `14px/1.5`; `--text-body-sm` `16px/1.5`; `--text-subheading` `20px/1.5`; `--text-heading-sm` `24px/1.1`; `--text-heading` `32px/1.1`; `--text-heading-lg` `56px/1.0`; `--text-display` `64px/1.0` (Archivo `16,18,24,32,56,64px`; Geist `14,16,20px`; Geist Mono `14,16,24,56px`).
- icons: Google Material Symbols/Icons only; no raw inline SVGs or local icon files. 3D isometric vignettes built with CSS gradients/shapes + Google Icons only (no embedded raster images).

## COMPONENT OVERRIDES
- btn: Primary CTA: `#ffe900` fill, black/`#ffffff` contrast text (spec notes black text on primary CTA and `#ffffff` on yellow fills), `16px` radius, pad `20px 24px`, Geist `500-600` `16px`; often paired with flush-right separate square yellow arrow button (compound control). Outlined Nav/Action Button: transparent bg, `1px solid #ffe900`, `#ffe900` text, `8px` radius, pad `12px 16px`; fills yellow on active/hover.
- card: Large Content Card: `#282828` bg, `1px solid #707070`, `16px` radius, `32px` pad, wide (`60-70%` viewport), tall w/ generous whitespace (optional `#f2f2f2`/`#1f1d01` inverted interior). Accent Card: `#ffe900` bg, dark text, `16px` radius, `24-32px` pad, max 1-2/viewport.
- other: Sticky Bottom Nav: `#282828` bg, `1px #707070` top border, floats at viewport bottom, centered items (`HOME` active yellow, `SERVICES`, `TECHNOLOGY`, `ABOUT US`, `LIFE AT [BRAND]`, `CONTACT US`, `RESOURCES` w/ dropdown carets), `8px` radius. Keyword Emphasis: Archivo `300` in `#00ff1a` (max 1-2/page). Contact Info Block: yellow phone icon + white `Contact Us` + `#d7d7d7` `16px` email inside Large Content Card. Color Dot Indicator: decorative row of `6-8px` squares in distinct accent colors. Section Headline w/ Caret: Archivo `100-300` `48-64px`, optional small yellow caret/arrow, no underline.

## SECTIONS
- header: Sticky bottom floating nav bar (`#282828`, `1px #707070` top border, active yellow item, dropdown carets, theme toggle).
- hero: Archivo `300` `56-64px` `#f2f2f2` headline (lh `1.00`, `40-50%` width left, optional 1-2 `#00ff1a` words); `#d7d7d7` `16-18px` `400` subtext (`40-50%` width right/below); yellow outlined `'WATCH US IN ACTION'` tag button (`8px` radius, `12px 16px` pad) + compound CTA + dark CSS/icon 3D isometric vignette.
- features: 3 cards (`#282828` w/ `1px #707070` border or max 1 `#ffe900` Accent Card, `16px` radius).
- how_it_works: 3 steps on `#1f1d01` canvas with Archivo `100-300` headings + caret/dot markers.
- testimonials: Quotes inside `#282828` bordered cards, `#d7d7d7`/`#8d8d8d` attribution.
- pricing: 3 tiers in flex row; highlighted tier via `#ffe900` border or Accent Card; compound CTA.
- faq: Accordion with `1px #707070` dividers and Material chevron.
- cta: Archivo `100-300` `48-64px` headline w/ yellow caret + Contact Info Block / compound `#ffe900` CTA.
- footer: Secondary links, decorative Color Dot Indicator, `#8d8d8d` copyright/metadata.

## DO / DONT
- do: Use `#1f1d01` canvas; ration `#ffe900` to `<=20%` viewport and `#00ff1a` to 1-2 words/page; keep display headlines Archivo `100-300`; use `1px #707070` borders; keep low density (1 vignette + 1-2 yellow accents/viewport).
- dont: Never use `#000000` canvas; never use `0px` corners on interactive controls; never use drop shadows on cards; never set display headlines at `600+`; never mix Archivo and Geist at the same size; never embed raster 3D images or inline SVGs.
