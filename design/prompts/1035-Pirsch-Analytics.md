# THEME: Pirsch Analytics
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Unbroken warm cream paper canvas; crisp 1px ink-black hairline borders; sunshine-yellow highlighter accent; sticky-note 24px rounded cards; flat ink-on-paper aesthetic with zero shadows, blurs, gradients, or overlays.
- brand: Invent a fictional analytics SaaS brand name, product name, tagline, and all English copy; NEVER use "Pirsch", its logo, trademarks, or product names anywhere.

## TOKENS
- light: `--color-cream-paper:#f8f5ed` (unbroken canvas, card/avatar fills; `#fefefe` only if near-white genuinely needed, never `#ffffff` canvas); `--color-ink:#000000` (headings, emphasis, 1px hairline borders on cards/images/inputs/grouped elements); `--color-graphite:#707070` (body/captions, footer text, 1px subtle dividers); `--color-sunshine-highlight:#ffda6e` (rationed to 1 filled CTA per view + small callout fills, never large surfaces); `--color-mint-signal:#6ece9d` (status dots, positive chips only, never CTA backgrounds).
- dark: Provide `@media (prefers-color-scheme: dark)` and `.dark`; invert to dark canvas with light text while keeping two-accent discipline (`#ffda6e` and `#6ece9d` accent-only).
- shape: `--radius-sm:6px` (inputs); `--radius-md:12px` (images, smaller tiles, avatar tiles); `--radius-lg:24px` (cards, buttons, large tiles); `--radius-pill:9999px` (tags, step badges); `--shadow-sm:none`, `--shadow-md:none` (strictly flat); `--spacing-gap:16px`, scale `--spacing-8,16,24,32,48,64,128,192`; max-width 1200px centered; section gap 64px; card padding 32px; `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts DM Sans (`--font-base`, weights 400, 500); activate OpenType features `"ss03", "ss04"` globally.
- scale: Display 64px weight 500, ls -0.016em, lh 1.25; Card heading 24px `#000000`; Body/subtext 18px `#707070`; Step badges uppercase 14px weight 500, ls +0.286em.
- icons: Google Material Symbols only; no inline SVGs or local icon files.

## COMPONENT OVERRIDES
- btn: Primary CTA `#ffda6e` sunshine highlight fill, 24px radius, 1px `#000000` border/ink styling, rationed to one filled CTA per view.
- card: `#f8f5ed` cream fill, 24px radius, 1px solid `#000000` hairline border, 32px padding, zero shadow; 24px `#000000` heading, 18px `#707070` body.
- other: Split-zone Pill Step Badge (9999px radius, 24x24 left numeral cell + uppercase step name 14px 500 ls +0.286em); Avatar Tile (12px radius, `#f8f5ed` fill, 1px `#000000` border); Inputs (6px radius, 1px `#000000` border); BEM class naming.

## SECTIONS
- header: Minimal nav on `#f8f5ed` canvas with 1px ink/graphite hairlines and fictional wordmark.
- hero: Centered stack with 64px padding: pill step badge (24x24 numeral cell + uppercase name) -> 64px DM Sans 500 headline -> 18px `#707070` subtext (~640px max-width) -> `#ffda6e` sunshine filled CTA.
- features: 2-column grid (3 cards, 32px gap), `#f8f5ed` fill, 24px radius, 1px `#000000` border, 32px pad, 24px ink heading, 18px graphite body.
- how_it_works: 3 numbered split-zone pill step badges (9999px radius) with display headline and subtext per step.
- testimonials: Cards with quote, author name, role, and 12px-radius `#f8f5ed` avatar tile (1px `#000000` border).
- pricing: 3 tier cards (name, price, feature list, CTA); middle tier may use `#ffda6e` sunshine highlight for its CTA only.
- faq: Keyboard-accessible accordion Q&A with 1px hairlines and smooth CSS transitions.
- cta: Centered stack with 64px top/bottom padding: avatar tile -> 64px display question -> 18px `#707070` subtext -> `#ffda6e` sunshine button.
- footer: Minimal secondary links, `#707070` graphite text, 1px `#707070` graphite dividers.

## DO / DONT
- do: Keep `#f8f5ed` cream paper unbroken across all sections; enable `"ss03", "ss04"` OpenType features on DM Sans globally; ration `#ffda6e` to one filled CTA per view + small callouts; use `#6ece9d` strictly for status dots/positive chips.
- dont: No shadows, blurs, gradients, overlays, or decorative fills; no `#ffffff` canvas; no `#ffda6e` on large surfaces; no `#6ece9d` on CTA backgrounds; no real "Pirsch" branding.
