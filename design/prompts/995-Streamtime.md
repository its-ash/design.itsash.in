# THEME: Streamtime
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Tactile, editorial collage creative-agency SaaS aesthetic on warm linen (`#f1e8de`); weight-400-only Inter typography scaled by size/tracking, bright pop card fills, hand-drawn CSS/icon collage shapes, and one dark charcoal editorial section.
- brand: Fictional brand name, product name, and English copy; never use "Streamtime", its logo, trademarks, or product names.

## TOKENS
- light: `--color-sun-yellow:#ffde3b` (`--primary`, only filled CTA); `--color-hot-pink:#ff4dd5` (decorative borders/shapes only, never fill); `--color-lime-burst:#c1f32b` (decorative strokes/secondary highlight); `--color-periwinkle:#6483ff` (`--secondary`, card bg/secondary action); `--color-spring-green:#c6dc3c` (card bg/nav highlight); `--color-bubblegum:#ee84d5` (secondary nav/tag pills); `--color-warm-linen:#f1e8de` (`--bg-primary`); `--color-paper-white:#fbf8f5` (`--bg-secondary`); `--color-pure-white:#ffffff` (hairlines/dividers/input outlines; use `#fefefe` where near-white needed); `--color-charcoal:#2f2c29` (dark editorial section bg); `--color-stone:#c3b7ac` (muted card/neutral); `--color-sand:#eadcce` (warm neutral); `--color-ink:#000000` (`--text-primary`, `--border-default`); `--color-fog:#999999` (`--text-secondary`); `--text-success`, `--text-error`, `--border-error`, `--border-success`.
- dark: Invert canvas to warm dark (e.g. `#1a1714`), cards `#24211e`, text `#f1e8de`, lighten Charcoal panel, keep `#ffde3b` primary CTA, maintain contrast under `@media (prefers-color-scheme: dark)` and `.dark`.
- shape: `--radius-sm:5px` (cards/tags/images/menu btn); `--radius-md:96px` (ghost pill); `--radius-lg:160px` (primary CTA pill); `--shadow-sm`, `--shadow-md`, `--shadow-sm-2` (warm-tinted on nav/floating panels only, zero shadows on cards/content blocks); max-width `1200px`, section gap `64px`, card pad `20-30px`, element gap `16-24px`, base `4px`; `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; card hover `translateY(-2px)` or shadow shift; active `scale(0.97)`.

## TYPOGRAPHY & ICONS
- fonts: `--font-ease-standard:'Inter', sans-serif`, `--font-ease-display:'Inter', sans-serif` (substitutes for Ease Standard & Ease Display; weight 400 ONLY, zero bold/semibold).
- scale: `--text-caption:12px/1.2/-0.96px`; `--text-body:16px/1.2/-1.28px`; `--text-body-lg:18px/1.2/-1.44px`; `--text-subheading:28px/1.1/-1.6px`; `--text-heading:30px/1.1/-1.02px`; `--text-heading-lg:68px/1.0/-2.31px`; `--text-display:100px/1.0/-1.4px` (wordmark only, tracking `-0.014em` to `-0.060em`).
- icons: Google Material Symbols/Icons; collage shapes (zigzag, triangle, circle, starburst, textured paper swatches) built with CSS shapes or Material Symbols (no inline SVGs).

## COMPONENT OVERRIDES
- btn: Primary CTA pill: `#ffde3b` fill, `#000000` 16px/400 text, `160px` radius, `~16px 24px` pad, no shadow. Ghost pill: `#ffffff` fill, `1px #000000` border, `96px` radius, `~8px 20px` pad. Menu button: `#000000` fill, white `'Menu'` text, `5px` radius, yellow circular logo badge left.
- card: Article card: colored fill (`#c6dc3c`/`#c1f32b`, `#ffde3b`, `#6483ff`, `#eadcce`), `5px` image radius, `20-30px` pad, `#000000` `16-18px` body below, no shadow/border. White content card: `#fbf8f5` or `#ffffff` fill, `5px` radius, `20-30px` pad, no visible border.
- other: Placeholder collage photography via `https://picsum.photos` (seeded) inside `5px`-radius containers or raw editorial/circular crops.

## SECTIONS
- header: Menu button (black fill, white `'Menu'`, `5px` radius, yellow circle badge left), `96px`-radius nav pills, `#ee84d5`/`#c6dc3c` highlights.
- hero: Full-width `#f1e8de` warm linen canvas; centered tagline `30px/400` `#000000` (`-1.02px` tracking); `100px/400` `#000000` (`-1.4px` tracking, lh `1.0`) brand wordmark with each letter decorated by a different accent shape (yellow circle, pink triangle, lime starburst, periwinkle rectangle, textured paper swatch) via CSS/Material Symbols; primary `#ffde3b` CTA pill + ghost pill.
- features: 3 Article Cards with colored fills (lime, sun yellow, periwinkle), `5px`-radius `picsum.photos` image, headline + byline below, zero borders/shadows.
- how_it_works: 3 numbered steps, Inter 400 body text, Material Symbols icons.
- testimonials: White content cards (`#fbf8f5`, `5px` radius) with quote + author.
- pricing: 3 tiers on `#fbf8f5` cards (`5px` radius), one highlighted with `#ffde3b` border/accent + pill CTA.
- faq: Accordion via `<details>/<summary>` or divs with CSS transitions and hairline dividers.
- cta: Single Charcoal (`#2f2c29`) dark editorial section: white `18px/400` (`-1.44px` tracking, lh `1.2`) text, primary `#ffde3b` CTA pill, scattered collage elements (`120px` yellow circle, pink triangle, blue textured rectangle, white zigzag, two circular `picsum.photos` crops overlapping shapes).
- footer: `#f1e8de` warm canvas, secondary links, hairline divider, small text.

## DO / DONT
- do: Use `#ffde3b` as the only filled primary CTA; build hierarchy via size and negative tracking (`-0.014em` to `-0.060em`) at weight 400; use `5px` radius on cards/tags/rectangles and `96-160px` pills for buttons/nav only; include one `#2f2c29` dark collage section.
- dont: No bold/semibold weights anywhere; no pink/lime/periwinkle as CTA fills; no drop shadows on cards/content blocks; no pure `#ffffff` card surfaces on warm canvas (use `#fbf8f5`); no large radii on cards/images; no consecutive dark sections; no cool tones for body text/large surfaces; no inline SVGs.
