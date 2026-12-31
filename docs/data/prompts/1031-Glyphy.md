# THEME: Glyphy
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Warm-cream canvas cut by horizontal sunset bands (yellow to orange to red to burgundy to plum); achromatic ink-on-buttercream typography; monumental neo-grotesque display type; pixel Japanese eyebrows; pill buttons; flat 14px-radius cards; dense 1px hairline grid aesthetic.
- brand: Invent a fictional brand name, product name, tagline, and all copy; NEVER use "Glyphy", its logo, trademarks, or product names anywhere in markup, copy, or assets.

## TOKENS
- light: `--color-buttercream:#fef9e6` (canvas, light text on dark; near-white fallback `#fefefe`, never pure white canvas); `--color-ink:#000000` (primary text, hairlines, borders); `--color-carbon:#060606` (dark cards, filled buttons, nav); `--color-driftwood:#c7c3b4` (muted hairline borders); `--color-stone:#8d8b80` (secondary text, tertiary borders); sunset bands `--color-amber-pulse:#fdc331` (band 1), `--color-ember-glow:#fe5722` (band 2), `--color-signal-red:#f0353c` (band 3), `--color-merlot-depth:#b4213d` (band 4), `--color-plum-shadow:#671c3b` (band 5); map semantic tokens (`--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`) with strict light/dark contrast pairing.
- dark: Mirror all tokens under `@media (prefers-color-scheme: dark)` and `.dark` class with inverted light/dark contrast pairing.
- shape: `--radius-sm:14px`; `--radius-md:14px`; `--radius-lg:28px`; `--shadow-sm:none`, `--shadow-md:none` (strictly flat, zero shadows); 4px base spacing scale `4,8,12,16,24,32,40,80` (`--spacing-gap`); `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts Space Grotesk (700, Neue Machina sub), Inter (`--font-base`, System85 sub), JetBrains Mono (System85 Mono sub), Press Start 2P (Pixel M Plus 10 sub).
- scale: `--text-caption:12px`; `--text-body-sm:14px`; `--text-body:16px`; `--text-subheading:18px`; `--text-heading-sm:24px`; `--text-heading:32px`; `--text-heading-lg:40px`; `--text-display:64px`; `--text-hero:120px` (line-height 0.75). Section headers: pixel Japanese eyebrow 14-18px positioned 4-8px above 40px left-aligned English headline.
- icons: Google Material Symbols only; no inline SVGs or local icon files.

## COMPONENT OVERRIDES
- btn: Pill variant 28px radius, 1px ink `#000000` border, `#fef9e6` fill, 24px/27px padding; Ghost variant transparent fill on colored bands; Carbon `#060606` filled variant supported.
- card: Flat 14px radius, 27px padding, zero shadows; dark variant Carbon `#060606` with Buttercream `#fef9e6` text; light variant Buttercream `#fef9e6` with Ink `#000000` text and Driftwood `#c7c3b4` or Ink `#000000` border.
- other: Dense continuous symbol grid with 1px Driftwood `#c7c3b4` hairlines; nested nav containers 14px radius; BEM class naming.

## SECTIONS
- header: Carbon `#060606` nav bar; Glyphy-style fictional wordmark, links, language toggle, 14px radius on nested containers.
- hero: Buttercream `#fef9e6` canvas; pixel Japanese eyebrow (14-18px); monumental 120px wordmark (lh 0.75) in Ink `#000000`; right-aligned tagline; 40-80px padding.
- features: 3 flat 14px-radius cards (27px pad) or full-width sunset category strips; left-aligned pixel Japanese eyebrow + 40px English headline.
- how_it_works: 3 steps in flat card/hairline-grid rhythm with left-aligned eyebrow + 40px headline.
- testimonials: Flat 14px Carbon/Buttercream cards with 1px Driftwood/Ink borders.
- pricing: 3 tier cards (14px radius, 27px pad, flat) with 28px pill CTAs.
- faq: Accordion Q&A on Buttercream canvas with 1px hairlines.
- cta: Full-width stacked sunset bands (Amber Pulse `#fdc331` -> Ember Glow `#fe5722` -> Signal Red `#f0353c` -> Merlot Depth `#b4213d` -> Plum Shadow `#671c3b`), ~40px vertical padding, square corners (no band radius), left-aligned label + right-aligned 28px pill/ghost button.
- footer: Secondary links on Buttercream/Carbon surface with 1px hairlines.

## DO / DONT
- do: Use `#fef9e6` canvas (`#fefefe` only where near-white needed); stack sunset bands in exact Amber->Ember->Red->Merlot->Plum order with unrounded band edges; place 14-18px Press Start 2P Japanese eyebrows 4-8px above 40px headlines; use 28px pill buttons and 14px flat cards.
- dont: Never use pure `#ffffff` canvas; never add shadows; never round sunset band corners; never use "Glyphy" trademarks or real copy.
