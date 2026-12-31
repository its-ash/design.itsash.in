# THEME: fastht.ml Sticker-Pack Style
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: playful tactile sticker-pack aesthetic; ultra-round `9999px` embossed pills, pastel tinted cards, oversized scattered off-canvas confetti shapes, alternating full-bleed color bands (light canvas -> `#3a2234` Deep Aubergine -> `#7575f0` Periwinkle Violet)
- brand: fictional product/brand in English; never use real brand name, logo, trademarks, or product names

## TOKENS
- light: `--color-paper-white: #ffffff` (`#fefefe` where near-white needed); `--color-fog: #f3f3f3`; `--color-silver: #e5e7eb`; `--color-ash: #cccccc`; `--color-graphite: #999999`; `--color-slate: #333333`; `--color-carbon: #000000`; sticker accents: `--color-sticker-green: #3cdd8c`, `--color-sticker-yellow: #ffc435`, `--color-sticker-pink: #e699d9`, `--color-periwinkle-violet: #7575f0`, `--color-soft-periwinkle: #939eeb`, `--color-deep-aubergine: #3a2234`; pastel card tints: `--color-mint-cream: #d4f7e6`, `--color-cotton-candy: #ffccf7`, `--color-butter-cream: #ffeecc`, `--color-lavender-mist: #e8e8fc`, `--color-dusty-mauve: #eddee9`
- dark: `@media (prefers-color-scheme: dark)` and `.dark` swap bg/text CSS variables cleanly with contrast pairing; `--color-deep-aubergine: #3a2234` pairs with `#ffffff` text
- shape: `--radius-sm: 16px` (FAQ/code cards); `--radius-md: 24px` (feature cards; `20px` for dark-band demo card); `--radius-lg: 40px`; `9999px` on every button/nav/tag/pill; `--shadow-sm: rgba(255,255,255,0.1) 0px 2px 4px 0px inset, rgba(0,0,0,0.5) 0px 4px 8px 0px`; `--shadow-md: rgba(255,255,255,0.5) 0px 2px 2px 0px, rgba(0,0,0,0.2) 0px 3px 3px 0px` (two-layer embossed sticker shadow); `--spacing-gap: 16px`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4,0,0.2,1)`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Geist', sans-serif` (Google Fonts w400 body, w500 UI, never >500); `--font-mono: 'Geist Mono', monospace` (Google Fonts w500); Geist + Geist Mono only
- scale: `--text-display: 72px` (`tracking: -0.015em`, scaling to `0` at body); `--text-heading-lg: 60px`; `--text-heading: 32px`; `--text-heading-sm: 24px`; `--text-subheading: 20px`; `--text-body-sm: 16px`; `--text-caption: 14px` (body `lh >= 1.4`; code blocks Geist Mono `14px` `lh 1.8`, `>= 1.6` min, keywords colored with site accents)
- icons: Google Material Symbols/Icons only (plus icon right-aligned on FAQ cards); no raw inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `9999px` pill radius always; embossed `--shadow-md` on interactive sticker elements; primary CTA always `#000000` (Carbon) filled, never colored
- card: feature cards use flat pastel tints (`#d4f7e6`, `#ffccf7`, `#ffeecc`), `24px` radius, `32px` padding, no border/shadow; FAQ cards `#ffffff`, `16px` radius, no drop shadow; cards sit on hard color blocks or flat white canvas, not layered neutrals
- other: Floating Nav Pill: `9999px` radius, `#e8e8fc` Lavender Mist fill, `--shadow-md`, left logo badge, right `#000000` `'Read docs'` pill button + theme toggle

## SECTIONS
- header: centered floating `#e8e8fc` Lavender Mist pill nav inside hero stack (`9999px` radius, `--shadow-md`, logo badge left, `#000000` `'Read docs'` button right)
- hero: centered single-column stack (nav pill, `72px` display headline, subtext, CTA row) + 3-5 oversized absolute confetti shapes (circles, rounded squares, capsule pills) in `#3cdd8c`, `#ffc435`, `#e699d9`, `#7575f0` partially off-canvas
- features: 3 pastel-tinted cards (`#d4f7e6`, `#ffccf7`, `#ffeecc`), `24px` radius, `32px` padding, no border/shadow
- how_it_works: 3 steps with `9999px` numbered pills and Geist text
- testimonials: cards with quotes and avatars
- pricing: 3 tiers with `9999px` pill buttons
- faq: full-bleed `#7575f0` Periwinkle Violet band, 2-col: left `#000000` eyebrow/heading/subtext, right 6-8 `#ffffff` accordion cards (`16px` radius, no shadow, right-aligned Material plus icon)
- cta: centered headline + `#000000` pill button
- footer: secondary links
- extra: optional Dark Code-Demo band: full-bleed `#3a2234` Deep Aubergine, `96px` vertical padding, centered `#ffffff` `60px` heading, 2-col grid (left code block `16px` radius near-black fill Geist Mono `14px` lh `1.8` + accent keyword syntax; right demo card `#ffffff`, `20px` radius, `32px` padding, rounded image, no drop shadow)

## DO / DONT
- do: use `9999px` radius on every button/nav/tag/pill; alternate full-bleed bands vertically (light -> `#3a2234` -> `#7575f0`); use Geist `400`/`500` only; keep `#7575f0` as section-level full-bleed background
- dont: use colored primary CTAs (always `#000000`); use square or `4px`-radius buttons; layer neutral grays under cards; use serif/script/display fonts or weights >500; add drop shadows to FAQ or demo cards; use `#7575f0` as a small accent
