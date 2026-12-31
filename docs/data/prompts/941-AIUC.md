# THEME: AIUC
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: stark achromatic precision; hairline 1px borders; flat shadow-free surfaces; pale alpine glacier atmospheric hero wash
- brand: invent fictional brand name, product, and English copy; never use "AIUC", its logo, trademarks, or product names

## TOKENS
- light: `--color-canvas: #ffffff` (`#fefefe` where near-white needed); `--color-ink: #000000`; `--color-obsidian: #1a1a1a` (dark plates, announcement strip, primary CTA); `--color-graphite: #323232` (body, nav, connectors); `--color-smoke: #5f5f5f`; `--color-ash: #707070` (attributions); `--color-fog: #8d8d8d`; `--color-mist: #979595`; `--color-glacier-tint: #d3dfeb` (sole chromatic atmospheric wash)
- dark: define under `@media (prefers-color-scheme: dark)` and `.dark`; invert canvas/ink seamlessly; light backgrounds pair with dark text, obsidian `#1a1a1a` plates pair with light text
- shape: `--radius-sm: 4px; --radius-md: 4px; --radius-lg: 4px` (4px everywhere); `--shadow-sm: none; --shadow-md: none`; 1px `#000000`/`#323232` borders; spacing `--spacing-4`..`--spacing-120` (4,6,7,8,10,12,16,20,24,32,40,42,64,72,100,120px); max-width 1200px; section gap 80px; card padding 24px; `--spacing-gap: 10px`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-almarai` Almarai (300 only, headlines, -0.02em tracking); `--font-abc-diatype` ABC Diatype (400, body 14/16/18/20px, lh 1.40-1.50); `--font-abc-diatype-semi-mono` ABC Diatype Semi-Mono (400, labels/links 12/14/16/18px, lh 1.10-1.30); `--font-system-sans-serif` System sans-serif (12px fallback/announcement bar only)
- scale: `--text-caption` 12px/1.2/0; `--text-body-sm` 14px/1.4/0; `--text-body` 16px/1.5/0 (max-width 400-480px); `--text-subheading` 18px/1.5/0; `--text-small-heading` 20px/1.4/0; `--text-heading` 24px/1.3/-0.48px; `--text-display` 40px/1.2/-0.80px
- icons: Google Material Symbols only; small line icons in dark cards; no inline SVGs or local icons

## COMPONENT OVERRIDES
- btn: primary CTA is the only filled button (`#1a1a1a` bg, white text, 4px radius, 6px 16px padding, Semi-Mono 12-14px); all others ghost/text (no pill buttons)
- card: white bg, 4px radius, 1px `#000000` border, 24px padding, flat (no shadows); dark variant `#1a1a1a` square 4px radius
- other: post-hero single-column rhythm: section header + hairline rule, then two-zone (narrow text ~400px left, wider visual right)

## SECTIONS
- header: white bg, no border, 24px vertical padding, non-sticky; stacked 2-line serif-feeling wordmark left; vertical nav stack below in Semi-Mono 12-14px `#323232`; filled CTA right-aligned
- hero: full-bleed breaking 1200px column; pale-blue alpine mountain photo (icy blues/whites) + `#d3dfeb` cool wash; left-aligned ~5% viewport margin; headline Almarai 300 40px `#1a1a1a` -0.80px tracking; subtext 16px ABC Diatype 400 `#323232` lh 1.50 max-width 480px
- features: 3 white cards, 4px radius, 1px `#000000` border, 24px padding, flat; icon + Almarai 24px 300 title + ABC Diatype 16px 400 `#323232` body
- how_it_works: 3 steps; section header + hairline rule; dark `#1a1a1a` square cards (4px radius, white icon upper third, Semi-Mono 12px uppercase label) connected by thin `#323232` line with circular icon center; origin left, destination right with radial blue glow on right edge (sole decorative element)
- testimonials: white cards, 4px radius, 1px border; quote ABC Diatype 16px `#323232`; attribution Semi-Mono 12px `#707070`
- pricing: 3 white tier cards, 4px radius, 1px border; tier Almarai 24px; price display 40px; features ABC Diatype 16px; filled CTA on recommended, ghost on others
- faq: accordion; question Almarai 20px `#1a1a1a`; answer ABC Diatype 16px `#323232` max-width 400px; `#000000` hairline dividers
- cta: centered; headline Almarai 40px; subtext ABC Diatype 16px; filled CTA
- footer: white bg, hairline top border; Semi-Mono 12px `#323232` links; grouped secondary links; no shadows
- extra: announcement bar (full-bleed `#1a1a1a` strip, 12px system sans white centered text); 5-column grayscale tightly cropped partner logo grid; no lifestyle/product/people photos

## DO / DONT
- do: Almarai 300 exclusively for headlines; -0.02em tracking; 4px radius everywhere; achromatic palette with `#d3dfeb` only atmospheric wash; 1px `#000000`/`#323232` borders instead of shadows; Semi-Mono for labels, Regular for body (lh 1.50, max-width ~400px)
- dont: drop shadows, glows (beyond diagram/hero wash), elevated cards; saturated colors or gradients beyond `#d3dfeb`; bold/semibold Almarai; radius >4px; system font for visible UI; pill buttons; mixing typography systems
