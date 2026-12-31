# THEME: Privy (Editorial Crypto-Fintech)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: editorial crypto-fintech; clean light canvas, Source Serif 4 editorial display headings, deliberate flatness via 1px low-opacity hairlines, full-bleed Iris Pulse announcement bar, sectional Carbon/Graphite dark bands
- brand: invent fictional brand name, product, and English copy; never use "Privy", its logo, trademarks, or product names

## TOKENS
- light: `--color-canvas:#ffffff` (cards/canvas; near-white `#fefefe` for body where needed), `--color-obsidian-ink:#010110`, `--color-carbon:#111117`, `--color-graphite:#22222a`, `--color-fog:#73737c`, `--color-ash:#d9d9d9`, `--color-iris-pulse:#635bff` (announcement bar fill, inline link hover, decorative chart strokes only), `--color-deep-teal:#072723`; 1px hairline borders in `#010110` at reduced opacity (15% on nav)
- dark: mandatory `.dark` and `@media (prefers-color-scheme: dark)` token overrides, keeping default light editorial canvas; Carbon (`#111117`) and Graphite (`#22222a`) appear as full-bleed sectional bands regardless of theme
- shape: max-width 1200px centered; `--radius-sm:2px` (icons), `--radius-md:8px` (cards, images), `--radius-lg:100px` (buttons, tags); `--shadow-sm`/`--shadow-md` defined but unused on cards/buttons (deliberate flatness); `--spacing-gap`
- motion: `--transition-fast:150ms ease`, `--transition-normal:200ms ease`, `--ease-standard:ease`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Source Serif 4', serif` (400, Google substitute for ABC Favorit; all display headlines >=26px); `--font-base:'Inter', sans-serif` (400,500,700; body/UI)
- scale: `--text-display`:76px / lh 1.03 / ls -2.28px (-0.03em); `--text-heading-lg`:56px / lh 1.07 / ls -1.68px (-0.03em); display headlines 56-76px weight 400, lh 1.03-1.15, ls -0.03em; body ls max -0.02em; subtext Inter 400 18px `#73737c`; card title Inter 500 18-20px, body Inter 400 14-15px
- icons: Google Material Symbols, monochrome outlined 16-20px, stroke 1.5px; header nav stacks 14px icon above 13px label

## COMPONENT OVERRIDES
- btn: Primary Filled `#010110` fill, white text, 15px Inter 500, ls -0.02em, 12px 20px pad, 100px radius, no border/shadow, 14px right arrow at 6px gap; Ghost Outline transparent, 1px `#010110` border, `#010110` text, inverts to `#010110` fill + white text on hover; Header Pill Link transparent, 1px white border, white 13-14px Inter, 6px 14px pad, 100px radius
- card: light card `#ffffff`, 8px radius, 1px `#010110` low-opacity hairline, 24px pad, flat; dark feature card `#22222a` on `#111117` band, 8px radius, 24-32px pad, no border/shadow, white 18-20px Inter 500 heading + `#73737c` 14-15px body
- other: no photography or lifestyle imagery; 3D isometric line-art (`#333`-`#444` strokes) on `#22222a` dark sections; phone/dashboard mockups as crisp white frames

## SECTIONS
- header: full-width `#635bff` Announcement Bar above nav (10px 24px pad, centered white 13px Inter 500 + right white-outlined 100px pill link with arrow); Nav Bar `#ffffff`, 64px height, 1px `#010110` (15% opacity) bottom border; left 8px black dot + Inter 700 16px `#010110` (ls -0.02em) + optional `#73737c` 13px suffix; center stacked 14px icon + 13px label (10px row-gap); right links + 'Log in' ghost pill
- hero: white bg, 1200px 2-col; left Source Serif 4 400 (56-76px, `#010110`, ls -0.03em) + `#73737c` 18px subtext + primary filled & ghost pill CTAs; right CSS-painted green/teal wash (`#072723`) with angled overlapping white-frame phone + dashboard mockups; followed by horizontal partner Logo Strip (text logo placeholders on white)
- features: 3-col 8px-radius hairline cards (Material Symbol, Inter 500 18-20px `#010110`, Inter 400 14-15px `#73737c`); dark `#111117`/`#22222a` feature band with `#333`-`#444` isometric line-art
- how_it_works: 3 numbered steps, Inter typography, white bg, centered
- testimonials: white bg, 8px radius hairline cards with quote, name, role
- pricing: 3 tiers; highlight middle tier with `#010110` border or subtle bg shift
- faq: keyboard-accessible accordion with smooth height transition
- cta: centered Source Serif 4 headline + subtext + `#010110` primary pill button on white or subtle wash
- footer: `#ffffff` bg with `#d9d9d9` dotted halftone pattern at 20% opacity over top 60%; 4-col grid (Inter 700 14px `#010110` headings, Inter 400 14px `#73737c` links, 10px row-gap); bottom row Inter 12px `#73737c` copyright, 16px `#010110` social icons right, Inter 14px brand quote

## DO / DONT
- do: set all display headlines >=26px in Source Serif 4 weight 400 (ls -0.03em, lh 1.03-1.15); use `#010110` for all filled primary buttons; restrict `#635bff` to announcement bar, inline link hover, and chart strokes; enforce 100px pills, 8px cards/images, 2px icons
- dont: never use `#635bff` as CTA button fill; never set headlines in Inter at 40px+; never add drop shadows to cards/buttons; never add extra accent colors; never mix radius values between 8px and 100px; never apply dark palette globally in light mode
