# THEME: Modern Treasury
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: editorial fintech ledger aesthetic; crisp graph-paper infrastructure diagrams, ice panels, forest and plum ledger accents
- brand: invent fictional fintech brand, product, and realistic English copy; never use "Modern Treasury", its logo, trademarks, or product names; no lorem-ipsum-only

## TOKENS
- light: `--color-paper`: `#ffffff` (explicit canvas override over `#fefefe`); `--color-ink`: `#151515`; `--color-graphite`: `#424242`; `--color-steel`: `#706f6f`; `--color-rule-gray`: `#dcdcdc`; `--color-edge-gray`: `#cbcac8`; `--color-ice-panel`: `#f0f8f9`; `--color-forest-ledger`: `#0c221d`; `--color-plum-ledger`: `#543b4e`; `--color-network-green`: `#29735c`; `--color-mint-subscription`: `#bae0cf`; `--color-ledger-brown`: `#7b5953`; hero body `rgba(21,21,21,0.8)`
- dark: deep ink background with light text contrast pairing under `@media (prefers-color-scheme: dark)` and `.dark`
- shape: base `4px`; max-width `1200px`; section gap `48px`; card padding `24px`; element gap `8px`; radii: cards `8px`, links `2px`, pills `16777200px`, inputs `0px`, buttons `2px`, nav controls `4px`; shadows: subtle inset, xl soft
- motion: inherit `common.md` (`--transition-fast`, `--transition-normal`, `--ease-standard`)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Manrope` (display/text), `Inter` (sans), `IBM Plex Mono` (mono); OpenType features `"cv10" 1, "ss07" 1, "ss08" 1` on all text
- scale: `--text-footer-link` mt-sans 330 `14px/1.5`; `--text-technical-label` mt-mono 500 `14px/1.2`; `--text-control-label` mt-sans 600 `14px/1.5`; `--text-nav` mt-sans 500 `14px/1.5`; `--text-body` mt-sans 360 `16px/1.5`; `--text-body-strong` mt-sans 600 `16px/1.5`; `--text-feature-heading` mt-neue-text 400 `21px/1.3`; `--text-section-heading` mt-neue-text 400 `32px/1.25`; `--text-major-heading` mt-neue-display 450 `47px/1.25`; `--text-hero-display` mt-neue-display 450 `71px/1.1`
- icons: Google Material Symbols; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Dark Standard Button (`2px` radius); Dark Compact Button (`2px` radius); outlined nav button; circular Ink carousel controls (`16777200px` radius); Mint Subscribe button (`#bae0cf`)
- card: Ice Narrative Card (`#f0f8f9`, `8px` radius, `24px` padding); Paper/Ink pricing cards; highlighted tier on Plum Ledger (`#543b4e`) or Ice Panel (`#f0f8f9`)
- other: square Paper email field (`0px` radius); nav controls (`4px` radius) with Ink inset outlines and shadow

## SECTIONS
- header: Paper (`#ffffff`) bar, Ink (`#151515`) nav `14px/500`, `8px` gaps, Ink inset outlines, shadow; dropdown trigger with chevron; outlined nav button; Dark Compact Button CTA; theme toggle
- hero: centered stack: `71px/450` Ink display headline, `16px/360` `rgba(21,21,21,0.8)` paragraph, Dark Standard Button; broad graph-paper payment-rail diagram below using Rule Gray (`#dcdcdc`) and Network Green (`#29735c`) lines, monospace labels, centered dark logo node
- features: 3 Ice Narrative Cards (`#f0f8f9`, `8px` radius, `24px` padding); Ledger Brown (`#7b5953`) mono eyebrow, `32px/400` heading, `16px/360` Graphite (`#424242`) body, contained product artwork
- how_it_works: 3 steps with technical labels, Network Green (`#29735c`) connectors, numbered nodes
- testimonials: wide Ice Panel (`#f0f8f9`) card; oversized monochrome wordmark left, `16px/360` Graphite (`#424242`) quote, Dark Compact Button right; two Ink circular carousel controls (`16777200px` radius) above
- pricing: 3 tiers; Paper/Ink cards with feature lists, highlighted tier on Plum Ledger (`#543b4e`) or Ice Panel (`#f0f8f9`); Dark Standard Button CTAs
- faq: accordion items with Ink (`#151515`) headings, Graphite (`#424242`) answers, smooth transitions, keyboard accessible
- cta: Plum Ledger (`#543b4e`) or Forest Ledger (`#0c221d`) band with Paper (`#ffffff`) heading and Dark Standard Button
- footer: Forest Ledger (`#0c221d`) full-width; newsletter row (Paper `16px/600` heading, square Paper email field `0px` radius, Mint `#bae0cf` Subscribe button); translucent white divider; 6 columns of `14px/330` 60%-white links; Paper `14px/600` group titles

## DO / DONT
- do: enforce Ink/Graphite on Paper/Ice Panel and Paper/Mint on Forest/Plum Ledger; keep sharp `0px` input and `2px` button geometry
- dont: no rounded dashboard cards in hero diagram; no "Modern Treasury" brand/logo/trademarks/product names; no inline CSS
