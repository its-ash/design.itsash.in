# THEME: Moonli
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: stark Swiss geometric light theme, binary black + paper-white with Lime Voltage atmospheric section blocks, generous 30-40px radii, single-weight black line art
- brand: fictional brand; invent brand name, product, English copy; forbid "Moonli", real logo, trademarks, or product names

## TOKENS
- light: `--color-lime-voltage:#b8ff65` (full-section or full-card atmospheric bg only: hero, feature blocks; never button fill, text, or icon tint); `--color-obsidian:#000000` (primary text, all borders, all icons, logo mark); `--color-paper-white:#fefefe` (canvas, card surfaces, nav fills; never `#ffffff`); `--color-fog-white:#f3f3f3` (secondary card surface, alternating section bg); `--color-ash-border:#e2e2e2` (card borders, hairline dividers); `--color-smoke:#757575` (muted helper text, metadata, captions); semantic `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` invert surfaces (near-black canvas, light text, dark borders, `#b8ff65` lime atmospheric block preserved with verified contrast; maintain two-tone-plus-lime discipline)
- shape: `--radius-sm:30px`, `--radius-md:30px` (all cards/containers); `--radius-lg:40px` (nav pills, buttons); `--radius-circle:9999px` (circles); no corners <30px; `--shadow-sm`/`--shadow-md` unused (strictly flat, zero shadows/gradients; elevation via 1px `#e2e2e2` borders + surface shifts `#fefefe` -> `#f3f3f3` -> `#b8ff65`); max-w ~1200px centered; 4px base scale (12, 16, 20, 40, 60, 80, 100, 120, 184, 200px); `--spacing-gap:20px`; 40-70px section spacing; pair sections as adjacent rounded blocks rather than divider lines
- motion: `--transition-fast:150ms`; `--transition-normal:250ms`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'DM Sans', sans-serif` (Google Fonts, 400/500/700)
- scale: `--text-display:58px` (700, `-0.05em` tracking, lh 1.08); `--text-heading:48px` (700, `-0.05em` at >=48px, `-0.03em` at 38-48px, lh 1.13-1.17); `--text-heading-sm:38px` (`-0.03em`, lh 1.13-1.17); `--text-subheading:24px` (`-0.01em`, lh 1.26); `--text-body-sm:16px` (400, `-0.01em`, lh 1.45-1.50); `--text-caption:14px` (`-0.01em`, lh 1.75)
- icons: Google Material Symbols/Icons (`#000000`); decorative single-weight `#000000` ~1.5px stroke line-art 3D geometric objects (monitors, coins, books, crystals) on lime backgrounds

## COMPONENT OVERRIDES
- btn: 40px pill/button radius; never `#b8ff65` fill
- card: 30px radius, `#fefefe`/`#f3f3f3`/`#b8ff65` fill, 1px `#e2e2e2` border, 30-40px pad, zero shadows
- other: scroll-down indicator (48px `#000000` circle, white chevron) overlapping hero bottom boundary; horizontal-scroll row of `#fefefe` 30px-radius network cards inside `#f3f3f3` container

## SECTIONS
- header: minimal top bar with 40px pill CTA on right
- hero: full-width `#b8ff65` block, 30px radius, 60px v-pad; 58px DM Sans 700 `#000000` (`-0.05em`, lh 1.08) centered headline, 16px 400 (lh 1.5) subtext, flanked by `#000000` ~1.5px single-stroke geometric line illustrations; 48px black circle scroll indicator overlapping boundary; horizontal-scroll `#fefefe` network cards in `#f3f3f3` container below
- features: 3 cards (`#fefefe`, 1px `#e2e2e2` border, 30px radius, 30-40px pad, 38-48px black headings, 16px body); plus 2-col `#b8ff65` + `#f3f3f3` 30px-radius paired blocks
- how_it_works: 3 steps as 30px-radius rounded blocks
- testimonials: rounded quote cards
- pricing: 3 tiers as 30px-radius cards
- faq: keyboard-accessible accordion
- cta: `#b8ff65` lime atmospheric block
- footer: secondary links, `#000000` logo mark

## DO / DONT
- do: binary `#000000`/`#fefefe`/`#f3f3f3` + `#b8ff65` lime atmospheric blocks only; >=30px radii; DM Sans 700 `-0.05em` at >=48px; single-weight black line-art geometric illustrations on lime; adjacent rounded blocks instead of dividers
- dont: no `#b8ff65` on buttons, text, or icons; no lime text on white or white text on lime at small sizes (keep large for 17.5:1 contrast); no extra chromatic colors (blues, purples, status hues); no shadows or gradients; no corners <30px; no tracking looser than `-0.01em` at body or tighter than `-0.05em` at display; no photography or filled illustrations
