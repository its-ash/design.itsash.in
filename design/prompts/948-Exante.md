# THEME: Exante
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: sharp architectural contrast pairing Obsidian dark bands, crisp white surfaces, and a single Neon Mint data band
- brand: invent fictional brand, product, and copy in English; forbid "Exante", its logo, trademarks, or product names

## TOKENS
- light: `--color-obsidian:#1e211e`; `--color-paper:#ffffff` (cards/nav only, `#fefefe` near-white surface fallback); `--color-pure-black:#000000`; `--color-graphite:#4b4d4b`; `--color-ash:#d2d3d2`; `--color-neon-mint:#90fc95` (full-bleed section bg/large surface ONLY, never small elements); map semantic `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: `@media (prefers-color-scheme: dark)` and `.dark` tokens preserving light/dark contrast pairing
- shape: `--radius-sm:2px`; `--radius-md:2px` (buttons, cards, inputs, tags); `--radius-lg:8px` (images ONLY); `--shadow-sm:none`, `--shadow-md:none` (elevation via color contrast only)
- motion: `--spacing-gap`, `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-base` Geist Variable (Google Fonts substitute `Inter`, OpenType `"ss03" on, "cv03" on, "cv04" on, "cv09" on, "cv11" on`); display Alliance No.2 (Google Fonts substitute `Fraunces` -2% ls, OpenType `"ss10" on, "cv03" on, "cv04" on, "cv09" on, "cv11" on`); mono Geist Mono (Google Fonts substitute `JetBrains Mono`)
- scale: `caption` Geist Mono 400 12px/1.2/+0.72px (`+0.06em`, UPPERCASE eyebrows above section headlines); `body-sm` Geist 400 14px/1.4/-0.28px; `body` Geist 400 16px/1.4/-0.32px; `body-lg` Geist 400 19px/1.5/-0.38px; `subheading` Geist 400 24px/1.4/-0.48px; `heading-sm` Alliance No.2 400 28px/1.2/-1.12px; `heading` Alliance No.2 400 52px/1.1/-2.08px; `heading-lg` Alliance No.2 400 58px/1.0/-2.32px; `display` Alliance No.2 300 80px/1.0/-4px (headings >=28px track -0.01em to -0.05em, lh 1.00-1.10; body lh 1.40-1.50)
- icons: Google Material Symbols/Icons; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Filled Dark (`#1e211e` bg, `#ffffff` text, 14px Geist, 2px radius, 11px/16px pad, no border); Filled Light (`#ffffff` bg, `#1e211e` text for dark hero); Outlined Dark (transparent, 1px `#1e211e` border/text, 2px radius); Outlined Light (transparent, 1px `rgba(255,255,255,0.5)` border, `#ffffff` text, 2px radius)
- card: 2px radius, 24px pad, no border, subtle bg; Stat Card (`#ffffff` bg, 2px radius, 24px pad, no border; 12px Geist Mono uppercase eyebrow, 80px Alliance No.2 Light 300 number, 16px Geist `#4b4d4b` descriptor, floats on `#90fc95`)
- other: FAQ Accordion (`#ffffff` bg, 1px `#d2d3d2` bottom border only, 24px v-pad, 19px Geist `#1e211e` Q, no card chrome)

## SECTIONS
- header: `#ffffff` bg, 64-72px height, flex 24px gap; logo left, dropdown links center, 2 dark buttons right; no shadow, no border-bottom
- hero: full-bleed `#1e211e` Obsidian, ~640px tall; split: left max-w 560px with 80px Alliance No.2 Light `#ffffff` headline (`-4px` ls, 1.00 lh), 19px Geist body at 80% opacity, Filled Light + Outlined Light buttons; right bleeding wireframe cube graphic (1px `#90fc95` strokes)
- features: white bg, eyebrow + 52px heading, 3-col card grid (24px pad, 2px radius)
- how_it_works: white bg, 3-col step layout (number, title, description)
- testimonials: white bg, 2-3 testimonial cards
- pricing: white bg, 3-col pricing cards, middle tier highlighted
- faq: white bg, max-w 800px centered, 52px heading, accordion rows
- cta: full-bleed `#1e211e` Obsidian section, headline + button
- footer: `#ffffff` bg, multi-col link grid, `#1e211e` text, 1px `#d2d3d2` top hairline divider
- extra: Neon Mint Highlight Band (full-bleed `#90fc95`, 120px v-pad; eyebrow + 52px `#1e211e` heading; 4-col Stat Cards; `#1e211e` wireframe cubes bleeding right)

## DO / DONT
- do: Alliance No.2 for all >=28px headings (`-0.01em` to `-0.05em` tracking); Geist Mono 12px UPPERCASE `+0.06em` eyebrows; 2px radius on UI, 8px on images only; `#1e211e` for filled buttons/primary text; >=1 full-bleed Obsidian and >=1 full-bleed Neon Mint section per page
- dont: no radius >8px; no Neon Mint as button/link/text accent on small elements; no drop shadows or blur; no body copy <14px or >24px; no `#000000` for large fills/text; no >1 chromatic color per page; no headings in Geist when Alliance No.2 is available
