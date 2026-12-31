# THEME: Getburnt
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: editorial monochrome on warm paper; hairline-bordered flat surfaces, ink-plate `#1a1a17` contrast panels, zero saturated brand color
- brand: invent fictional B2B product brand name, product, and English copy; never use "Getburnt", its logo, trademarks, or product names

## TOKENS
- light: `--color-ink: #1a1a17` (warm near-black primary text, filled buttons, dark surfaces, heading strokes; never pure `#000`); `--color-paper: #ffffff` (page canvas, card surfaces, light sections, dark-context btn borders; `#fefefe` for near-white exception); `--color-ash: #5f5f5d` (secondary/helper text, muted borders, metadata); `--text-success`/`--text-error`/`--border-success`/`--border-error` use warm-monochrome ink/ash tints only (no saturated green/red)
- dark: dark tokens under `@media (prefers-color-scheme: dark)` and `.dark` pairing `#1a1a17` panels with `#ffffff` light text
- shape: base unit `8px`; spacing tokens `8, 16, 24, 32, 40, 48, 64, 96, 120px`; `--radius-sm`/`md: 6px` (cards, mockups, rectangular surfaces); `--radius-lg: 1440px` (buttons, tags, active nav pills); `0px` radius on hero right photo; `--shadow-sm`/`md: none` (flat elevation via `1px` `#5f5f5d` hairlines and surface contrast); max-width `1200px` centered; section gaps `48-64px`; card padding `24px`; element gap `8px`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-nyght-serif: "Fraunces", serif` weight `300` only (Nyght Serif substitute) for display/headings; `--font-switzer: "Inter", sans-serif` weights `400, 500, 600` (Switzer substitute) bound to `--font-base` for body/nav/buttons
- scale: `--text-caption: 14px`; `--text-body: 16px` (lh `1.5`); `--text-subheading: 20px`; `--text-heading-sm: 26px`; `--text-heading: 48px`; `--text-heading-lg: 62px`; `--text-display: 72px`; display lh `1.0-1.2`; tracking `0.03em` uniform on Inter, `0.01em` at `62-72px` and `0.03em` at `26-48px` on Fraunces
- icons: Google Material Symbols only (`16-18px` monochrome, `1.5px` stroke, `#1a1a17`); no illustration system

## COMPONENT OVERRIDES
- btn: `1440px` pill radius, `28px` horizontal padding, Inter `15px` `500`; `.btn--primary` `#1a1a17` bg / `#ffffff` text; `.btn--ghost` transparent bg / `1px solid #1a1a17` (`#ffffff` on dark)
- card: `#ffffff` bg, `6px` radius, `24px` padding, `1px solid #5f5f5d` border, no drop shadows
- other: use placeholder photography URLs (e.g., `https://picsum.photos`) for hero photo and mockup areas

## SECTIONS
- header: clean nav bar with pill active states (`1440px`) and theme toggle
- hero: 50/50 split; left Fraunces `300` `62-72px` `#1a1a17` (`0.01em`, lh `1.0`), Inter `16px` `400` `#5f5f5d` subtext, pill CTA; right full-bleed photo with `0px` radius
- features: 3-column workflow cards (`6px` radius, `24px` pad, `1px #5f5f5d` border): product mockup on `#1a1a17` dark panel at top, Inter `14px` `500` `#1a1a17` (`0.06em` tracking) eyebrow, Fraunces `26px` `300` heading, Inter `16px` `400` `#5f5f5d` body
- how_it_works: 3 steps with `16-18px` `1.5px`-stroke monochrome icons (`#1a1a17`), Inter `20px` `500` labels, `#5f5f5d` body
- testimonials: `#ffffff` cards, `6px` radius, hairline border, Fraunces `26px` quote, Inter attribution
- pricing: 3 tiers (`6px` radius, hairline border); 1 tier emphasized via `#1a1a17` inverted surface with `#ffffff` text
- faq: keyboard-accessible accordion with `aria-expanded`
- cta: centered Fraunces heading + pill button
- footer: secondary links, Inter `14px`, `#5f5f5d` text

## DO / DONT
- do: stay strictly within `#1a1a17`/`#ffffff`/`#5f5f5d`; use Fraunces `300` for all headings; enforce `0.03em` tracking on Inter, `1440px` pill on buttons/tags/active nav, `6px` on cards/mockups, `#1a1a17` panels behind mockups, `48-64px` section gaps
- dont: no saturated colors (including status states); no Fraunces weights other than `300`; no pure `#000000` text; no square or `12px+` radii on buttons/tags; no heavy drop shadows; no Fraunces display line-height > `1.2`; no gradients on text, buttons, or text containers
