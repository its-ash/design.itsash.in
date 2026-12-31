# THEME: Discover
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Near-monochrome typographic specimen editorial; `#121212` ink on `#fefefe`/`#ffffff` paper with surgical `#ee585a` Signal Coral accents, soft `32px` pill-curved cards/buttons, single ambient shadow, monumental `120px` wordmark hero
- brand: Fictional brand, product, and English copy; never use "Fonts Ninja", "Aeonik", or any real brand/trademark; strict BEM naming

## TOKENS
- light: `--color-ink:#121212` (`--text-primary`, `--border-default`); `--color-canvas:#ffffff` (use `#fefefe` for `--bg-primary` near-white surface tokens); `--color-fog:#dbdada`; `--color-slate:#8e8e93` (`--text-secondary`); `--color-obsidian:#000000`; `--color-signal-coral:#ee585a` (`--primary`, `--text-error`); map generic tokens (`--secondary`, `--bg-secondary`, `--text-success`, `--border-error`, `--border-success`)
- dark: `@media (prefers-color-scheme: dark)` + `.dark` mandatory tokens re-pairing dark bg with light text and light bg with dark text
- shape: `--radius-sm`, `--radius-md`, `--radius-lg:32px` (cards, buttons, containers; sharp corners forbidden); `--shadow-sm`, `--shadow-md:rgba(72,72,74,0.16) 0px 2px 32px 0px` (single shadow token on cards and floating elements only); max-width `1320px` centered; `--spacing-gap` (`10px` element gap); spacing scale `6/8/10/16/24/32/48/56/66px`; section gap `48px`; card padding `24px`; 3-col grid with `24px` gutters
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter', sans-serif` (Google Fonts, substitute for Aeonik; weights `400`, `500`, `700`); letter-spacing `-0.011em` globally
- scale: `--text-caption:12px`; `--text-body-sm:14px`; `--text-body:16px`; `--text-subheading:24px`; `--text-heading-sm:32px`; `--text-heading:44px`; `--text-display:120px`; line-heights `1.0-1.5`
- icons: Google Material Symbols only; `#ee585a` coral notification dot in hero; `#ee585a` floating filter pill

## COMPONENT OVERRIDES
- btn: `32px` radius (`--radius-lg`); `#ee585a` Signal Coral fill for primary CTAs; success/error temporary states in coral/ink
- card: `32px` radius, `24px` padding, subtle `#121212`/`#dbdada` border + single `--shadow-md` (`rgba(72,72,74,0.16) 0px 2px 32px 0px`), hover `translateY(-2px)`
- other: inline text links and floating filter pill in `#ee585a`; typographic specimens replace decorative visuals

## SECTIONS
- header: minimal `#121212` ink-on-paper nav with theme toggle; zero nav shadows
- hero: monumental ~`120px` wordmark display, `#ee585a` notification dot, body paragraph with `#ee585a` inline text link
- features: 3-column responsive grid (`24px` gutters, `32px` card radius, `24px` padding)
- how_it_works: 3 steps using `10px` element gaps and `-0.011em` typographic hierarchy
- testimonials: 3-column card grid (`32px` radius, `24px` padding, `--shadow-md`)
- pricing: 3-tier card grid (`32px` radius, `24px` padding) with `#ee585a` primary CTA
- faq: expandable rows with `#121212` ink / `#8e8e93` slate contrast
- cta: centered typographic CTA block with `#ee585a` filled button
- footer: secondary links grid in `#121212` ink / `#8e8e93` slate, zero shadows

## DO / DONT
- do: use `#121212` ink for all text and borders; apply `-0.011em` tracking across all type; enforce `32px` radius on cards, buttons, and containers; restrict `#ee585a` Signal Coral to filled CTAs, inline text links, notification dot, and floating filter pill; let typographic specimens dominate
- dont: never use pure `#000000` for body text; never use pure `#ffffff` where near-white (`#fefefe`) surface is needed; never use `#ee585a` as a background wash or large surface; no sharp corners; no text, nav, or inline shadows; no gradients, textures, or decorative imagery
