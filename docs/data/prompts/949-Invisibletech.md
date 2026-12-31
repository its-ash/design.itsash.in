# THEME: Invisibletech
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: refined editorial monochrome with Ice Blue panels, categorical monospace eyebrows, and surgical Lime Glow / Cobalt Spark accents
- brand: invent fictional brand, product, and English copy; forbid "Invisibletech", its logo, trademarks, or product names anywhere (including alt text/comments)

## TOKENS
- light: `--color-carbon-ink:#0f0f0f` (deepest tone, never `#000000`); `--color-graphite:#222222`; `--color-iron:#4c4c4c`; `--color-steel:#606060`; `--color-slate:#898989`; `--color-fog:#9d9d9d`; `--color-silver:#b2b2b2`; `--color-pewter:#c6c6c6`; `--color-ash:#dbdbdb`; `--color-mist:#efefef`; `--color-canvas-white:#fefefe` (never `#ffffff`); `--color-ice-blue:#e6f1ff`; `--color-cobalt-spark:#0c76fe` (wayfinding/links/6px eyebrow dot ONLY, never button fill/large surface); `--color-lime-glow:#dcf58f` (single high-intent conversion CTA ONLY, max 1/viewport); map `--bg-primary:var(--color-canvas-white)`, `--text-primary:var(--color-carbon-ink)`, `--border-default:var(--color-ash)` + standard semantic tokens
- dark: `@media (prefers-color-scheme: dark)` and `.dark` tokens preserving light/dark contrast pairings
- shape: base 4px; `--spacing-4`..`--spacing-240` (4,8,12,16,20,24,28,32,40,48,64,72,80,120,160,240); `--radius-sm:12px` (cards/panels), `--radius-lg:9999px` (nav/pills/badges/buttons), inner mock window 8px; max-w 1280px, section gap 80px, card pad 24px, element gap 24px; zero box/drop shadows
- motion: `--spacing-gap`, `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-base` Newsreader (Apk Galeria sub, weights 400, 500, serif fallback, OpenType `"liga" on, "kern" on`); `--font-categorical` Space Mono (Apkpraktikal sub, weights 400, 700, OpenType `"tnum" on`, uppercase); `--font-karla` Karla (400, 16px body case)
- scale: `--text-caption` 12px/1.4; `--text-body-sm` 14px/1.43; `--text-body` 16px/1.5; `--text-subheading` 18px/1.4/-0.16px; `--text-heading-sm` 24px/1.2/-0.24px; `--text-heading` 36px/1.2/-0.5px; `--text-heading-lg` 48px/1.1/-0.86px; `--text-display` 64px/1.0/-1.92px; display ls tightens -0.009em (18-22px) to -0.030em (64px); categorical ls 0.12-0.14em (14-16px), 0.05em (13px), 0.04em (12px) uppercase
- icons: Google Material Symbols/Icons (`↗`, `→` glyphs on ghost links/nav); no inline SVGs or local files

## COMPONENT OVERRIDES
- btn: Primary Lime CTA (9999px pill, `#dcf58f` bg, `#0f0f0f` text, Space Mono 13px 700 uppercase `0.05em` ls, 10px 20px pad, no border/shadow, max 1/viewport); Secondary Black CTA (9999px pill, `#0f0f0f` bg, `#fefefe` text, same type); Ghost Text Link (no bg/border, `#0c76fe` links or `#0f0f0f` actions, Newsreader 14-16px 400 + `↗`/`→` in `#0c76fe`)
- card: Ice Blue Feature Panel (`#e6f1ff` bg, 12px radius, 24px pad, 18-22px Newsreader `#0f0f0f` heading, `#0c76fe` inline link, no border/shadow); Product Card (`#fefefe` or `#e6f1ff`, 12px radius, 1px `#dbdbdb` border, 24px pad, 20-24px 500 title, 14-16px `#4c4c4c` body, nested Mock Window Frame); Mock Window Frame (outer `#fefefe` 12px/1px `#dbdbdb`/24px pad, inner 8px radius, 1px `#e0e0e0` border, header strip with 3 `#dbdbdb` traffic-light circles)
- other: Section Eyebrow (6px `#0c76fe` dot + 12-13px Space Mono uppercase 0.12-0.14em `#0f0f0f`, ~16px bottom gap); Two-Tone Headline (first phrase `#0f0f0f`, second phrase `#898989` or `#4c4c4c`, same weight/size)

## SECTIONS
- header: sticky `#fefefe` bar ~64px tall, full-width; left 12px square mark + 18px Newsreader wordmark; center 5-6 14px Newsreader `#0f0f0f` links with `↗` Material Symbol; right text link + Lime Glow CTA
- hero: left-aligned on `#fefefe` canvas with faint dot-grid bg; two-tone 64px Newsreader 500 headline (`#0f0f0f` + `#898989`, 1.0 lh, -1.92px ls, max-w 900px), `#4c4c4c` body, single high-intent Lime Glow CTA (or Secondary Black CTA, never both in same row); asymmetrical flat CSS/icon-block illustration placeholders (palette `#0c76fe`, `#dcf58f`, warm peach/skin, single ink outline)
- features: eyebrow + two-tone heading; 3 Product Cards (2-col friendly, larger modules) with nested Mock Window Frames
- how_it_works: eyebrow + heading; 3 steps (number, title, body, optional icon)
- testimonials: 2-3 quote cards in Newsreader display font with author name/role
- pricing: 3 tiers (name, price, features, CTA); one tier highlighted with `#e6f1ff` surface
- faq: keyboard-accessible accordion Q&A
- cta: Ice Blue Feature Panel (`#e6f1ff`) or dark surface, strong headline + single Lime Glow CTA
- footer: secondary links, grayscale `#0f0f0f`/`#4c4c4c` client logo strip, copyright; no mega-menu

## DO / DONT
- do: elevation via tonal contrast, 1px hairlines, typography; two-tone headlines; 6px `#0c76fe` eyebrow dot; CSS/glyph flat illustration placeholders (`#0c76fe`, `#dcf58f`, warm peach, single ink outline)
- dont: zero box-shadows/drop-shadows/gradients; never `#000000` (use `#0f0f0f`); never `#dcf58f` as decoration, bg, icon, hover, or >1/viewport (conversion only); never `#0c76fe` as button fill or large surface (wayfinding only); never embed real photos or 3D; never put Lime + Black CTA in same row
