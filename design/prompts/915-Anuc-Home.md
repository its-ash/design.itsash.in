# THEME: Anuc Home (Editorial Gallery)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: austere magazine-like interior-design editorial gallery on warm stone-white canvas, oversized serif headlines, monumental `9999px` geometric letterforms over hairlined photo grids, strict `0px` UI geometry, zero shadows/blurs/gradients
- brand: fictional brand name, fictional product, and realistic English copy only; never use real brand name "Anuc Home", its logo, trademarks, or product names

## TOKENS
- light: `--bg-primary`/`--color-canvas` `#f3f3f2` (dominant canvas, never clinical `#ffffff`); `--bg-secondary`/`--color-paper` `#ffffff` (elevated card surface; `#fefefe` only if non-card near-white unavoidable); `--color-linen` `#e7e6e4` (subtle step emphasis, e.g. middle pricing tier); `--text-primary`/`--color-ink` `#1a1a1e` (all text, 1px borders, monumental wordmark); `--text-secondary`/`--color-graphite` `#4d4942`; `--color-mist` `#8d8d8f` (dates, attributions); `--border-default`/`--color-ash` `#d1d1d2`; `--color-stone` `#c1c2bd`; `--color-bronze` `#9a682c` (dot punctuation only); `--color-slate` `#4a626f` (dot punctuation only); map to `--primary`, `--secondary`, `--text-success`, `--text-error`, `--border-error`, `--border-success`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` class; warm inverted editorial palette (dark warm canvas, light ink text) keeping contrast pairings; visible toggle with `aria-pressed`/`aria-label`
- shape: `--radius-sm`/`--radius-md`/`--radius-lg` all `0px` (only monumental logo shapes use `9999px`); `--shadow-sm`/`--shadow-md` `none`; max-width `1440px`; section gap `>=96px`; card padding `24px`; `--spacing-gap` `8px` (`8px` base unit); `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Instrument Sans` (`400, 500`; sub `Inter`) bound to `--font-base`/`--font-instrument-sans`, `Instrument Serif` (`400`; sub `Cormorant Garamond`) bound to `--font-instrument-serif`
- scale: `--text-caption` `15px` (min body size), `--text-body-lg` `18px`, `--text-subheading` `32px`, `--text-heading` `52px`, `--text-display` `74px`; lh `1.20` sans, `1.00-1.20` serif
- icons: Google Material Symbols/Icons only; right-arrow `→` after ghost CTA label

## COMPONENT OVERRIDES
- btn: Outlined Ghost rectangle (`0px` radius), `1px solid` `#1a1a1e` border, transparent fill, `12px 24px` padding, `Instrument Sans 500` `15px` uppercase `#1a1a1e` ls `0.5px` + `→` icon; hover thickens border or fills `#1a1a1e` inverting text to white
- card: `#ffffff` Paper (or `#e7e6e4` Linen), `0px` radius, `24px` padding, zero shadow; hover background/border shift (never box-shadow)
- other: Hairline Divider (`1px` Ink/Ash); Monumental Wordmark (`9999px` full-radius arches & circles in `#1a1a1e`, `250-300px` tall)

## SECTIONS
- header: minimal horizontal bar (no bg fill, no border, no shadow, non-sticky); brand mark left (`Instrument Sans 500` `15-16px` `#1a1a1e`), right-aligned nav (`Instrument Sans 400` `15-16px` uppercase separated by `·` bullet dots) + theme toggle
- hero: full-viewport `4-5` column interior photo grid separated by `1-2px` `#1a1a1e` hairline borders; overlaid monumental geometric wordmark (`9999px` arches/circles in `#1a1a1e`, `250-300px` tall, nearly full viewport width); no captions or overlays on photos
- features: preceded by uppercase `Instrument Sans 500` `15px` label + `Instrument Serif 400` `52-74px` (lh `1.0-1.05`) display headline; 3 vertical stacked `#ffffff` cards (`24px` padding, `8-16px` gaps, `0px` radius, no border/shadow): `15px` Mist date, `32px` Serif Ink title, uppercase `15px` Sans 500 category tag with `#9a682c` or `#4a626f` leading dot
- how_it_works: 2-column editorial layout; wide left column (uppercase label + oversized serif headline), right compact 3-step numbered list in `Instrument Sans` separated by whitespace (no dividers); hairline divider between sections
- testimonials: left uppercase label + serif headline; right 2-3 `#ffffff` blocks (`24px` padding, `0px` radius, zero shadow): `32px` Serif Ink quote, `15px` Sans 400 Mist attribution
- pricing: 3 `#ffffff` cards (`24px` padding, `0px` radius, zero shadow; middle tier optional `#e7e6e4` Linen fill); `15px` uppercase Sans 500 tier name, `52px` Serif Ink price, `15px` Sans 400 Graphite features, ghost CTA button; no chromatic fills
- faq: 2-column layout; left label + headline; right CSS-animated accordion (`15px` Sans 500 Ink question, `15px` Sans 400 Graphite answer) with hairline dividers
- cta: centered on `#f3f3f2` Canvas; uppercase label, `52-74px` Serif Ink headline, `18px` Sans 400 Graphite supporting line, ghost CTA button
- footer: minimal on `#f3f3f2` Canvas with hairline divider above; secondary links in `15px` Sans 400 Graphite separated by `·` bullet dots

## DO / DONT
- do: precede every display headline with `15px` uppercase `Instrument Sans 500` label; use `Instrument Serif 400` (`52-74px`) for all display headlines; enforce `0px` radius on all UI elements (`9999px` logo shapes only); separate photo grid tiles with `1-2px` `#1a1a1e` borders; enforce `>=96px` section gaps; use Canvas->Paper->Linen stepping
- dont: no shadows, glows, or blur effects; no radius >`0px` on UI elements; no chromatic fills on buttons/backgrounds/surfaces (`#9a682c`/`#4a626f` dot punctuation only); no `Instrument Sans` for display headlines; no body copy <`15px`; no dense info without `96px` section gaps; no decorative gradients, textures, or background imagery behind text
