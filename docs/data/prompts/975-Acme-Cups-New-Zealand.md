# THEME: Editorial Gallery Ceramics (Acme Cups NZ Inspired)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Austere editorial gallery for ceramics/cups; Concrete `#e3e2e2` canvas, `1px` borders, universal `3px` radius, achromatic UI where product photography is the sole color source, oversized `148px` wordmark.
- brand: Invent fictional ceramics/cups brand, product names, and English copy. Never use "Acme Cups New Zealand", its logo, trademarks, or product names (e.g. Roman Cup Mini, Kokako 002).

## TOKENS
- light: `--color-ink-black: #000000` (primary `1px` borders, text, CTA border/text); `--color-gallery-white: #fefefe` (card/image surfaces, hero text, CTA fill, near-white); `--color-concrete-canvas: #e3e2e2` (page canvas, final CTA, footer; never pure white); `--color-ash-border: #c3c3c3` (secondary `1px` borders, dividers, input borders); `--color-steel-mute: #aeaaaa`; `--color-pewter-caption: #666666`; `--color-terracotta-alert: #9b1b01` (error border/state). Contrast pairing enforced.
- dark: `.dark` and `@media (prefers-color-scheme: dark)` maintaining contrast pairing.
- shape: Page max-width `1440px`; 3-col layout (left sidebar wordmark + category list, center content, right utility col); `--spacing-gap: 8px`; section gap `64px`; card pad `24px`; element gap `8px`. Single `--radius-sm: 3px` for everything (buttons, cards, inputs). `--shadow-sm: none`; `--shadow-md: none`.
- motion: `--transition-fast: 150ms ease`; `--transition-normal: 250ms ease`; `--ease-standard: ease`.

## TYPOGRAPHY & ICONS
- fonts: `"Helvetica Neue", Inter, Arial, Helvetica, sans-serif` (Google Font `Inter` weights 400, 500, 700 as `--font-base`); OpenType `"kern" 0, "liga" 0`; tracking `-0.009em` at `30px+`, `+0.015em` to `+0.020em` on all uppercase UI labels `<14px`.
- scale: `--text-caption: 10px` (`10-13px` uppercase `+0.015-0.020em`); `--text-body: 14px`; `--text-heading-sm: 20px`; `--text-heading: 26px`; `--text-heading-lg: 30px`; `--text-display: 48px`; `--text-wordmark: 148px` (weight 700 display moment; never `<48px` or weight change).
- icons: ONLY `"→"` and `"←"` text glyphs as interactive/navigation cues (appended to button labels, rotated in FAQ); no other iconography (Google Icon permitted for modal close per `common.md` only).

## COMPONENT OVERRIDES
- btn: Ghost Button: transparent or `#fefefe` fill, `1px solid #000000` border, `3px` radius, `7-9px` v-pad x `12-16px` h-pad, `12-13px` uppercase weight 500 `+0.015em` ls, label + `"→"`; no fill state, no shadow.
- card: `#fefefe` surface, `1px solid #c3c3c3` border, `3px` radius, `24px` pad, no shadow; product images on `#fefefe` with generous whitespace framed by `1px` border.
- other: Inputs `1px solid #c3c3c3` border, `3px` radius, `9-12px` pad, `14px` 400; focus border `#000000`; error border `#9b1b01`.

## SECTIONS
- header: 3-column layout anchor with left sidebar (wordmark + category list), center content, right utility column.
- hero: Full-bleed dark product photograph bg; left-aligned fictional wordmark `148px` weight 700 `#fefefe`; right-aligned tagline `20px` weight 400 `#fefefe` (lh `1.30`); Ghost CTA `"SHOP NOW →"` (`#fefefe` fill, `#000000` border & text).
- features: 3-card grid (`#fefefe` surface, `1px #c3c3c3` border, `3px` radius, uppercase 700 title, `14px` body, no icons beyond arrow glyphs).
- how_it_works: 3 steps separated by `1px` borders; numbered `48px` 700, step title `20px` 700 uppercase, `14px` description.
- testimonials: 2-3 left-aligned quote blocks separated by `1px #c3c3c3` borders; uppercase `12px` 500 author name, `16-20px` 400 quote.
- pricing: 3 tiers (`1px` border, `3px` radius, uppercase `13px` 700 tier name, `30px` 700 price, `14px` features, ghost CTA); middle tier highlighted with `1px solid #000000` border vs `#c3c3c3` others.
- faq: Accordion with `1px` border separators, `16px` 500 question, `14px` answer, `"→"` indicator rotation.
- cta: Centered block on `#e3e2e2`, `30-48px` 700 headline, ghost CTA.
- footer: `#e3e2e2` bg, `1px solid #c3c3c3` top border, multi-col uppercase `12px` links, secondary links, wordmark `26-30px`.

## DO / DONT
- do: `3px` radius everywhere; `1px #000000` primary and `1px #c3c3c3` secondary borders; uppercase `+0.015-0.020em` tracking `<14px`; `"→"` appended to button labels; left-align long-form body copy; Helvetica Neue / Inter fallback only.
- dont: No shadows ever; no chromatic UI colors (product photography is sole color source); never drop wordmark below `48px` or change its 700 weight; no other icons beyond `"→"`/`"←"`; never center long-form body copy.
