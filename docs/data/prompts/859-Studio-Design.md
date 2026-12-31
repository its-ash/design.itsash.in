# THEME: Studio.Design
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: monochrome gallery studio canvas (`#eeeeee`) where vivid creator artwork supplies all color; oversized tight-tracked display headlines and raw overlapping collage tiles
- brand: invent fictional creative-platform brand name and English copy; never use "Studio.Design", its logo, trademarks, or product names

## TOKENS
- light: `--color-studio-canvas:#eeeeee` (uninterrupted page field), `--color-paper-white:#fefefe` (inverse controls), `--color-charcoal-ink:#222222` (display, buttons, dark nav), `--color-graphite:#333333`, `--color-soft-ash:#555555` (legal/muted), `--color-absolute-black:#000000` (black showcase cards); UI chrome strictly `#eeeeee`, `#ffffff`, `#222222`, `#333333`, `#000000`
- dark: canvas `#1a1a1a`, paper white `#2a2a2a`, charcoal ink `#f7f7f7`, graphite `#cccccc`, soft ash `#999999`; maintain contrast pairing + `--text-success`/`--text-error` in both themes
- shape: 4px base `--spacing-4`..`--spacing-140` (4,8,12,16,20,24,28,32,48,56,60,64,100,140); section gap 60px, card padding 24px, element gap 16px, control padding `12px 24px`; `--radius-sm:4px` (compact buttons, image tiles), `--radius-md:8px` (standard buttons, dark cards), `--radius-lg:12px` (utility surfaces); no pill (9999px) controls; `--shadow-md:0px 2px 15px 0px rgba(0,0,0,0.1)` (prominent button hover only)
- motion: `--transition-fast:150ms ease`, `--transition-normal:250ms ease`, `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts Inter (`--font-base`, 400,600,700) + Inter Tight (`--font-tight`, 500)
- scale: hero statement Inter 600 80px/80px -3.2px left-aligned; section heading Inter 700 48px/52.8px -1.92px; public nav Inter Tight 500 15px/21px; body Inter 400 16px; body-strong Inter 700 16px/1.4 -0.64px; dark nav heading Inter 700 16px/26.56px
- icons: Google Material Symbols only (sparse, compact, monochrome; Font Awesome forbidden; replace any brand/social glyphs with Material Symbols)

## COMPONENT OVERRIDES
- btn: Filled (`#222222` fill, white text, 8px radius, `12px 24px` padding, Inter 600 16px -0.64px); Compact Dark Arrow (`#222222` fill, 4px radius, `12px 20px 12px 24px` padding, trailing Material arrow); White Inverse (`#fefefe` fill, `#333333` text, 1px `#222222` border, 8px radius); Bare Text (transparent, black text/border, 0px radius, 0 padding); only prominent buttons gain `--shadow-md` on hover
- card: Black Showcase Card (`#000000` bg, 8px radius, no shadow, 0 padding when visual fills edge-to-edge); Portfolio Tile (raw vivid artwork, overlapping mismatched sizes, alternating 4px/8px corners, 0 padding, no shadow)
- other: Tailwind CSS / `@layer`/`@apply` mapped to CSS vars; Dark Expanded Nav Panel (`#222222` bg, `#ffffff` Inter 700 16px/26.56px headings, `#f7f7f7` Inter 400 16px child links, 16px gaps)

## SECTIONS
- header: public nav on `#eeeeee` canvas, Inter Tight 500 15px/21px, optional `#222222` Dark Expanded Nav Panel, theme toggle
- hero: asymmetric layout on `#eeeeee`; oversized left-aligned Inter 600 80px/80px -3.2px headline; overlapping center-right collage of vivid portfolio tiles (mismatched sizes, 4px/8px corners, zero padding/shadow); compact right-side description + 8px `#222222` Filled button
- features: 3 feature blocks with Inter 700 48px/52.8px -1.92px headings + edge-to-edge creative visuals (no padded white card) and Black Showcase Cards (`#000000`, 8px radius)
- how_it_works: 3 steps on `#eeeeee` canvas
- testimonials: creator testimonials in monochrome UI chrome
- pricing: 3 tiers in monochrome `#eeeeee`/`#fefefe`/`#222222` chrome
- faq: keyboard-accessible flex accordion
- cta: final editorial CTA on large uninterrupted `#eeeeee` field
- footer: `#eeeeee` canvas bg, Inter Tight 500 15px `#222222` links, `#555555` legal text, 15-16px grid gaps, 4px micro-gaps, theme toggle

## DO / DONT
- do: large uninterrupted `#eeeeee` canvas fields; creator artwork (vivid editorial graphics, illustrated scenes, bold typography, poster crops) provides color while UI chrome stays monochrome
- dont: no pill (9999px) controls; no saturated UI accents, semantic-color badges, or colored primary buttons; no white cards wrapping every section; no broad card shadows or shadows on portfolio tiles/black showcase cards; no uniform grid or inner padding on portfolio collage tiles
