# THEME: Figure-03
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: austere monochrome robotics editorial; edge-to-edge lab white and absolute black photography chapters with zero saturated color
- brand: invent fictional robotics/hardware brand, product, and English copy; never use "FigureAI", its logo, trademarks, or product names

## TOKENS
- light: `--color-lab-white:#fefefe` (use `#fefefe` instead of `#ffffff`), `--color-figure-black:#0c0c0c`, `--color-absolute-black:#000000` (media field), `--color-machine-gray:#6d6d6d`, `--color-calibration-gray:#cecece` (1px dividers); light bg pairs with dark text
- dark: swap under `.dark` & `@media (prefers-color-scheme: dark)` so `--bg-primary:#000000` (Absolute Black), `--text-primary:#fefefe` (Lab White); avoid `--color-machine-gray` long copy on `#000000`
- shape: `--radius-sm:8px`, `--radius-md:12px`, `--radius-lg:24px`, `--radius-pill:9999px`; `--shadow-sm`/`--shadow-md` minimal/none; 4px base `--spacing-4`..`--spacing-96` (4,8,16,20,24,28,32,40,48,56,60,80,96); `--spacing-gap:20px`; section gap 40px, card padding 32px, element gap 20px; square-edged full-bleed photos (0px radius)
- motion: `--transition-fast:150ms ease`, `--transition-normal:250ms ease`, `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts Space Grotesk (400 -> `--font-display`, substitute for PP Neue Machina) + Inter (400,500 -> `--font-base`, substitute for Neue Haas Grotesk); apply OpenType `font-feature-settings:"ss12"` where specified
- scale: `--text-nav` Space Grotesk 400 14px/14px +0.28px uppercase; `--text-button-label` Inter 500 14px/16.8px 0; `--text-body` Inter 400 16px/24px -0.16px; `--text-body-large` Inter 400 17px/27.2px -0.17px; `--text-editorial-heading` Inter 400 22px/24.2px -0.22px sentence case; `--text-media-heading` Space Grotesk 400 28px/31.08px 0 uppercase; `--text-technical-stat` Space Grotesk 400 52px/57.72px 0; `--text-display` Space Grotesk 400 122px/122px -1.22px uppercase
- icons: Google Material Symbols only; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Black Pill (`#0c0c0c` fill/1px border, `#fefefe` Inter 500 14px/16.8px, 24px radius, `0 32px` padding); Underlined Contact Control (transparent bg, `#0c0c0c` Inter 500 14px/16.8px, 0px radius, 0 padding, 1px `#0c0c0c` underline)
- card: Technical Specification Rail (right-aligned `#6d6d6d` labels, Space Grotesk 52px/57.72px values, 16px/24px descriptors, 1px `#cecece` row dividers); Cinematic Image Chapter (full-bleed square-edged photo, no card frame, lower-corner `#fefefe` Space Grotesk 28px/31.08px uppercase heading + Inter 17px/27.2px paragraph); Feature cards flex with subtle border, `--bg-secondary`, 32px padding
- other: Contact Text Input (transparent bg, 0px radius, 0 padding, black Inter 14px/1.5, single 1px black underline; error border, red text, error icon on invalid); Technical Nav Link (Space Grotesk 14px uppercase +0.28px, `#fefefe` on dark media, `#0c0c0c` on light, 1px `#cecece` dividers); Technical Statistic (Space Grotesk 52px/57.72px `#6d6d6d` + smaller `#6d6d6d` descriptor, right-aligned)

## SECTIONS
- header: Transparent Overlay Header, 98px tall, backdrop blur (10px or 16px), transparent over hero; fictional mark + 6 nav labels in `#fefefe` Space Grotesk 14px uppercase +0.28px; mobile nav toggle + theme toggle
- hero: Figure Display Hero style; edge-to-edge `#fefefe` canvas; humanoid/hardware product crop photo (`https://picsum.photos`, square-edged) on left half; right half `#0c0c0c` Space Grotesk 122px/122px -1.22px uppercase title + Inter 16px/24px -0.16px supporting text beneath
- features: 3 feature cards + Technical Specification Rail / Cinematic Image Chapters using full-bleed `picsum.photos` square-edged imagery
- how_it_works: 3 steps in edge-to-edge editorial sequence, Inter 22px/24.2px -0.22px headings
- testimonials: edge-to-edge editorial testimonials with `#0c0c0c`/`#6d6d6d` contrast
- pricing: 3 tiers with Black Pill CTAs and 1px `#cecece` structural dividers
- faq: keyboard-accessible accordion
- cta: final editorial CTA with Black Pill + Underlined Contact Control / minimal Contact Text Input (no JS validation beyond basic submit handling; prompt user if validation requested)
- footer: Footer Navigation Matrix; Space Grotesk 14px uppercase labels, Inter 16px/24px utility links, 16-24px internal gaps, 40px group separation, theme toggle

## DO / DONT
- do: photography as primary graphic system (`picsum.photos`, square edges, full-bleed); edge-to-edge editorial flow; Lab White/Figure Black/Absolute Black surfaces; Material Symbols only
- dont: no saturated accent colors, gradients, or colorful status treatments; no bold 600/700 display weights; no rounded photo frames or card treatment on image chapters; no heavy box shadows or floating elevation; no gray filled inputs; no `#6d6d6d` long copy on `#000000`; no centered card-grid layout
