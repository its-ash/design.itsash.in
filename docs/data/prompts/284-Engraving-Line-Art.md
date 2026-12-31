# THEME: Engraving / Line Art
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: print heritage, etching/woodcut, fine hatching and cross-hatching, monochrome vintage currency/certificate feel, premium editorial; category: Art & Illustration
- brand: premium heritage/engraving editorial voice; English copy only; no lorem ipsum

## TOKENS
- light: `--color-bg:#f2ead9`; `--color-surface:#ece1cb`; `--color-surface-strong:#e4d5b8`; `--color-border:#2b2013`; `--color-text:#1c140b`; `--color-text-muted:#4a3a24`; `--color-primary:#5a2e12`; `--color-accent:#8a6d3b`; `--color-ink:#241a0e`; near-white max `#fefefe` (never `#ffffff`); muted olive-green (`--text-success`, `--border-success`) and oxblood-red (`--text-error`, `--border-error`); `--hatch-fine: repeating-linear-gradient(115deg, rgba(28,20,11,0.09) 0 1px, transparent 1px 4px), repeating-linear-gradient(25deg, rgba(28,20,11,0.05) 0 1px, transparent 1px 6px)`; expose aliases `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--border-default`, `--spacing-gap`
- dark: `@media (prefers-color-scheme: dark)` and `.dark`; `--color-bg:#1c140b`; surfaces `#241a0e`/`#2b2013`; `--color-text:#f2ead9`; muted `#cbb98f`; rebuild `--hatch-fine` with light-on-dark rgba values; keep `var(--border-certificate)` double-rule and distinguishable olive-green/oxblood-red semantic tokens
- shape: `--radius-sm:2px`; `--radius-md:2px`; `--radius-lg:3px`; `--radius-pill:999px`; `--border-certificate:3px double var(--color-ink)`; `--shadow-sm:0 1px 0 rgba(36,26,14,0.3)`; `--shadow-md:0 2px 0 rgba(36,26,14,0.28), 0 4px 8px rgba(36,26,14,0.18)`; `--shadow-lg:0 4px 0 rgba(36,26,14,0.26), 0 10px 20px rgba(36,26,14,0.22)`; `--space-1:4px`, `2:8px`, `3:12px`, `4:16px`, `6:24px`, `8:32px`, `12:48px`, `16:64px`, `24:96px`; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`
- motion: `--ease-standard:cubic-bezier(0.2, 0, 0, 1)`; `--transition-fast:120ms var(--ease-standard)`; `--transition-normal:240ms var(--ease-standard)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` loading `Playfair Display` (`--font-display`, fallback `'Didot', 'Georgia', serif`), `PT Serif` as free stand-in for `'Freight Text'` (`--font-sans`, fallback `'Freight Text', 'Georgia', 'Iowan Old Style', serif`), `Courier Prime` (`--font-mono`, fallback `ui-monospace, monospace`)
- scale: `--text-xs:0.75rem`; `--text-sm:0.875rem`; `--text-base:1rem`; `--text-lg:1.125rem`; `--text-xl:1.375rem`; `--text-2xl:1.75rem`; `--text-3xl:2.25rem`; `--text-4xl:3rem`; `--text-5xl:4rem`
- icons: Google Material Symbols only (no inline SVGs, no local icon files); signature glyphs: `brush`, `draw`, `history_edu`, `verified`, `workspace_premium`

## COMPONENT OVERRIDES
- btn: `.btn--primary` uses `--color-primary` fill with `#f2ead9` text; hover lifts + `--shadow-md`; focus-visible `2px` `--color-primary` outline (`2px` offset); `.btn-danger` distinct in both themes
- card: `.card` uses `--color-surface` + `var(--hatch-fine)`, `var(--border-certificate)` double-rule border, `--shadow-md`, `--radius-lg`, `--space-6` padding; interactive cards hover `translateY(-2px)` + `--shadow-lg`, `:focus-within` border `--color-primary`
- other: `.input` uses hatched `--color-surface-strong` bg, `1.5px` ink border, focus ring `0 0 0 3px rgba(90,46,18,0.25)`; engraved double-rule / ornamental rule section dividers; `.badge` for tier highlight

## SECTIONS
- header: `.nav` with `var(--hatch-fine)` + `var(--border-certificate)` double-rule border; `.nav__link` items; theme toggle button (`aria-pressed`, `aria-label`, `localStorage` persistence)
- hero: monospace eyebrow label; large `--font-display` headline in `--color-ink`; primary + secondary CTA buttons; decorative engraved illustration via layered pure-CSS `repeating-linear-gradient` hatching at multiple angles/densities
- features: 3 `.card` items on hatched double-rule surfaces with Material Symbols engraving glyphs
- how_it_works: 3 steps row (collapses to single column on small viewports)
- testimonials: quote cards with `--font-mono` attribution and engraved quotation ornament
- pricing: 3 `.pricing__tier` cards; middle tier elevated (`--color-surface-strong` + `--shadow-lg` + `.badge` `"Most Popular"`)
- faq: `<details>`/`<summary>` or custom keyboard/ARIA accordion; optional `.input` FAQ search
- cta: Final CTA with email capture `.input` + primary submit button
- footer: secondary links (distinct `.btn-danger` styling if any destructive link)

## DO / DONT
- do: apply `var(--hatch-fine)` under body/nav/cards/inputs and `var(--border-certificate)` on nav/cards/inputs so the page reads as an engraved plate; use pure CSS layered gradients for decorative engraving; separate sections with engraved double/ornamental rules; enforce light-bg/dark-text and dark-bg/light-text pairings
- dont: never use pure white `#ffffff` (use `#fefefe` max); never use inline SVGs or local icon files; never leave surfaces flat/untextured; never ship lorem ipsum
