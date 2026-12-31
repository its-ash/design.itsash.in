# THEME: Glyphs Type Workshop
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Swiss-editorial type-design workshop; flat color slabs, exposed Bézier paths/nodes/rulers, hairline cyan blueprint borders, zero drop shadows, raw B&W portrait crops, and extreme scale contrast (14px to 480px at single weight 400)
- brand: Fictional brand, product, and English copy; never use "Glyphs", its logo, trademarks, or product names; BEM naming

## TOKENS
- light: `--color-paper:#ffffff` (`--bg-primary`); `--color-blush-paper:#f7eef1` (`--bg-secondary`); `--color-control-gray:#eeeeee`; `--color-mint-wash:#e9f3eb`; `--color-ink:#000000` (`--text-secondary`); `--color-cherry-ink:#42242e` (`--text-error`/`--border-error`, dark card slab); `--color-workshop-green:#1e3219` (`--text-primary`/`--text-success`/`--border-success`); `--color-acid-glyph:#9aff00` (`--primary`, highlighter CTA & testimonial/CTA slabs); `--color-signal-orange:#f66a06` (circular control & continuation links); `--color-mustard-proof:#f2ad0d` (card slab); `--color-cyan-blueprint:#1ad1e6` (`--secondary`/`--border-default`, blueprint outlines & card slab); `--color-ochre-ink:#604900` (text on cyan card); `--color-burnt-ink:#4d2f1a` (text/borders on mustard card); `--color-blueprint-ink:#243f42`
- dark: Mandatory `.dark` and `@media (prefers-color-scheme: dark)` inverting paper/ink relationships while keeping colored accent slabs (`#9aff00`, `#1ad1e6`, `#f2ad0d`, `#f66a06`, `#42242e`) intact
- shape: spacing `--spacing-4/20/24/36/40/60/80/100/140`px; `--spacing-gap:40px` between content groups, 20px between related controls/text; radius: `--radius-sm:5px` (rectangular buttons), `--radius-md:10px` / `--radius-lg:10px` (feature cards, canvases, testimonial panel), `9999px` (language pill only), `50%` (orange circular control); `--shadow-sm:none`, `--shadow-md:none` (zero drop shadows anywhere; separate via flat color, 1px outlines, raw cropping, overlap)
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:ease`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Cormorant Garamond` weight `400` only (`--font-base`, Symbol Helper substitute); OpenType `"calt", "clig", "kern", "liga"` on all text; never use bold/semibold weights
- scale: `--text-nav` 400 14px/1.43 (20.02px); `--text-body` 400 18px/1.4 (25.2px text links); `--text-label` 400 20px/1.25 (FAQ questions); `--text-kicker` 400 24px/1.25; `--text-intro` 400 34px/1.18 (40px lh in hero); `--text-testimonial` 400 50px/1.1 (54.968px); `--text-display` 400 80px/1 (80px); `--text-decorative-glyph` 400 480px/1 (480px)
- icons: Google Material Symbols only; sparse monochrome technical marks

## COMPONENT OVERRIDES
- btn: Lime Purchase Button: `--color-acid-glyph` fill, `--color-workshop-green` 14px text, 5px square-ish corners, flat highlighter-block silhouette; Orange Circular Control: `--color-signal-orange` fill, 50% radius, `--color-cherry-ink` icon/arrow, 0px internal padding; Language Pill: 9999px radius, `1px solid var(--color-workshop-green)`, 4px vertical padding
- card: Zero shadows; Cyan Feature Annotation Card: `--color-cyan-blueprint` fill, 10px radius, padding `36px 99.896px 40px 40px`, `--color-ochre-ink` 24px kicker, `--color-signal-orange` 18px continuation link; Mustard Feature Annotation Card: `--color-mustard-proof` fill, 10px radius, padding `36px 40px 40px 99.896px`, `--color-burnt-ink` text/borders; Cherry Feature Annotation Card: `--color-cherry-ink` fill, 10px radius, padding `36px 40px 40px 99.896px`, `--color-paper` body copy, `--color-signal-orange` 18px link
- other: Flat sharply bounded color fields; exposed Bézier paths, circular node circles, pen handles, rulers, small toolbars, and `1px solid var(--color-cyan-blueprint)` guide lines/canvases

## SECTIONS
- header: Paper `#ffffff` bg, Workshop Green logo, 14px/20.02px nav links, fluorescent Lime Purchase Button, Language Pill (9999px, 1px Workshop Green border, 4px V-padding), theme toggle
- hero: Left-aligned Workshop Green 80px/80px headline on Paper; oversized 480px/480px translucent/clipped decorative glyph; exposed black Bézier paths, circular handles, and Cyan Blueprint guide lines; 34px/40px intro statement spaced 40px below display type with generous Paper whitespace
- features: 3 asymmetric annotation cards (Cyan, Mustard, Cherry) framed over/inside a Paper editor canvas with `1px solid var(--color-cyan-blueprint)` outline
- how_it_works: 3 numbered steps on Paper with Workshop Green text, 24px kickers, 18px body, colored accent markers, 20px element gaps, 40px section gaps
- testimonials: `--color-acid-glyph` panel (10px radius) with Workshop Green 50px/54.968px quote, flanked by raw rectangular high-contrast B&W close portrait crops; 50px/54.968px Workshop Green navigation arrows
- pricing: 3 cards on Paper/Blush Paper surfaces, 10px radius, no shadows, 40px gaps; Lime Purchase Button CTA on featured tier
- faq: Flex accordion, Workshop Green 20px questions, 18px body answers
- cta: Large saturated `--color-acid-glyph` field with Workshop Green headline and Lime Purchase Button
- footer: Paper bg, 14px Workshop Green secondary links, 20px gaps, theme toggle

## DO / DONT
- do: Keep Paper `#ffffff` dominant and reserve colored slabs for feature moments; keep weight 400 across the 14px to 480px scale; keep 10px radius on cards/canvases, 5px on rectangular buttons, 9999px solely on language pill; apply 36px top / 40px bottom and asymmetric side padding (`99.896px` / `40px`) on annotation cards; keep vector nodes, handles, rulers, and Cyan Blueprint outlines visible in product visuals; use flat, sharply bounded color fields
- dont: Never use real "Glyphs" brand/logo/trademarks; never use bold/semibold weights; never round rectangular buttons into pills; never use drop shadows anywhere; never replace Cyan Blueprint outlines with neutral gray borders; never use Mustard/Cyan/Orange as default purchase button fill; never use gradients
