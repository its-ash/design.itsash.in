# THEME: GitButler
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: editorial developer-tool aesthetic; Paper canvas, Ink serif display type, restrained teal punctuation, warm graphite surfaces, technical rule grids
- brand: fictional brand name, product, and English copy; NEVER use "GitButler", its logo, trademarks, or product names

## TOKENS
- light: `--color-paper:#f3f2f1` (default canvas, not pure white); `#fefefe` where near-white needed; `--color-white:#ffffff`; `--color-ink:#1c1917`; `--color-charcoal:#272321`; `--color-deep-graphite:#3a3532`; `--color-warm-gray:#7c716a`; `--color-steel:#aaa29d`; `--color-rule-gray:#cac6c3`; `--color-aqua-mist:#d3f3f3`; `--color-aqua-midtone:#8dd9d9`; `--color-outline-aqua:#9fe4e4`; `--color-butler-teal:#25b1b1`; `--color-deep-teal:#1d8a8a`
- dark: `.dark` and `@media (prefers-color-scheme: dark)` map semantic tokens (`--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`) preserving light-bg/dark-text and dark-bg/light-text contrast pairing
- shape: base 4px; scale `4,8,12,16,20,24,32,36,40,48,60,80px`; section gap 32px; card pad 20px; element gap 20px; radii: square buttons `0px`, teal login/tab/grid outer corners `8px`, images/terminal `16px`, links/conversion cards `20px`, pills/toggle/doc btn `60px`, badges/carousel arrows `100px`; shadows: `--shadow-sm:0px 1px 6px 0px rgba(0,0,0,0.1), 0px 24px 44px 3px rgba(0,0,0,0.2)` (terminal), `--shadow-xl:inset 0px 4px 100px 0px rgb(58,53,50)` (command panel)
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts only; `--font-but-head:'Bodoni Moda',serif` (But Head substitute); `--font-inter:'Inter',sans-serif`; `--font-geist-mono:'JetBrains Mono',monospace` (Geist Mono substitute); `--font-source-code-pro:'Source Code Pro',monospace`
- scale: `--text-caption:400 12px/1.5 var(--font-inter)`; `--text-nav:500 12px/1.2 var(--font-inter)` (header links `14px/16.8px` w500); `--text-body-small:400 14px/1.2 var(--font-inter)`; `--text-code:400 14px/1.5 var(--font-geist-mono)`; `--text-body:400 16px/1.5 var(--font-inter)`; `--text-feature-title:600 18px/1.2 var(--font-inter)`; `--text-wordmark:400 40px/1.5 var(--font-but-head)`; `--text-command-panel-heading:400 48px/1 var(--font-but-head)`; `--text-section-heading:400 60px/1 var(--font-but-head)`; `--text-display:400 82px/1 var(--font-but-head)`
- icons: Google Material Symbols/Icons only; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Square Outline (`transparent`, `1px solid` Ink, Ink label, `0px` radius, `12px 20px` pad); Teal Login (`Butler Teal` fill, White text, `8px` radius, `12px 20px` pad, conversion controls only); Pill Documentation (`transparent`, `1px` Rule Gray border, `60px` radius, `10px 14px 10px 16px` pad, Ink icon, Warm Gray `16px/24px` text)
- card: Feature Grid Tile (2-row 3-col grid, `1px` Rule Gray dividers, `8px` outer corners on Paper, `20px` pad, Ink icon, Inter `18px/21.6px` w600 title, Inter `16px/24px` Warm Gray body); Teal Conversion Card (`Butler Teal` or `Aqua Mist` fill, `20px` radius, `58px 32px` pad, But Head `60px/60px` headline: White + pale copy on teal, Ink headline on aqua)
- other: Hero Platform Toggle (`60px` radius, `1px` Rule Gray outline, But Head `40px/40px` segments; active CLI `Deep Graphite` fill + White text, inactive Desktop `transparent` + Ink text); Dark Install Command Panel (`Deep Graphite` fill, `0px` radius, `16px` pad, But Head `48px/48px` White title, Geist Mono `14px/21px` command with Deep Teal & Outline Aqua accents, `--shadow-xl`); Terminal Product Demo (White `16px`-radius frame, narrow light chrome strip, Charcoal code area, Geist Mono `14px/21px` White code with Deep Teal/Outline Aqua fragments, `--shadow-sm`); Feature Tab Strip (contiguous White tab row, `1px` Rule Gray borders, `8px` outer corners, Ink labels, `12px` pad, muted line icon, selected `4px` Butler Teal top rule); Open Source Badge (White fill, `100px` radius, `8px 12px` pad, Deep Teal Inter `15px/18px` w500 over Aqua Mist or Butler Teal)

## SECTIONS
- header: Ink wordmark in But Head `40px/60px`; Inter `14px/16.8px` w500 Ink nav links (`20px` gaps); square-corner transparent sign-up + small Butler Teal login button + theme toggle
- hero: Ink display headline (`82px`), Hero Platform Toggle, Dark Install Command Panel, Pill Documentation Button, Terminal Product Demo
- features: Feature Tab Strip + 3 cards / 2x3 Feature Grid Tile with Rule Gray dividers
- how_it_works: 3 steps
- testimonials: Community Quote (2-col, `32px` gaps; Inter `16px/24px` Ink quote, small circular avatar, Inter identity line; `100px`-radius outline circle carousel arrows with `1px` Rule Gray borders)
- pricing: 3 tiers
- faq: accordion items
- cta: Teal Conversion Card (with Open Source Badge over Aqua Mist or Butler Teal)
- footer: secondary links

## DO / DONT
- do: use Paper `#f3f2f1` canvas and `#fefefe` near-white; pair square `0px` outline buttons as hard-edged counterweight to `60px`/`100px` pills; reserve Butler Teal buttons for conversions
- dont: never use pure `#ffffff` as light canvas; never use real "GitButler" name, logo, or trademarks
