# THEME: Henry
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: near-monochrome dark editorial; coal-black canvas, warm bone-gray text/hairlines, whisper-light 300-weight headlines, 100px pill CTAs, single golden-hour mountain hero
- brand: invent fictional brand name, product, and English copy; never use "Henry", its logo, trademarks, or product names

## TOKENS
- light: inverted contrast-paired light theme via semantic tokens (`--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`)
- dark: primary signature mode under `@media (prefers-color-scheme: dark)` and `.dark`: `--color-obsidian: #000000` (page bg); `--color-tar: #0c0c0c` (nested surfaces); `--color-carbon: #141414` (cards); `--color-bone: #d4d0c9` (primary text & 10-15% opacity hairline borders); `--color-ash: #878581` (secondary text); `--color-smoke: #615f5c` (tertiary text & lowest-emphasis borders); `--color-pearl: #d9d9d9`; `--color-graphite: #a1a1a1`; `--color-chalk: #fefefe` (near-white; product mockup card only; pure white `#ffffff` for filled CTA only); stat-card-only accents `#1fe274`, `#00a8f0`, `#ff9634`
- shape: `--radius-sm: 6px; --radius-md: 10px` (cards); `--radius-lg: 100px` (mandatory pill for all interactive elements); `--shadow-sm: rgba(20,21,26,0.05) 0px 1px 2px 0px` (max 1px whisper-soft lift, no card hover elevation); spacing `--spacing-4`..`--spacing-160` (4px base, compact density); max-width 1200px content frame after hero; section gap 80px
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-base` Inter (300 all headlines, 400 body, never 600+ display; NB International Pro substitute); `--font-mono` JetBrains Mono (10px uppercase plain-text section tags e.g. "READY", "SKILL", "PROOF", no chip styling)
- scale: caption 10px; body-sm 14px; body 16px (-0.02em); subheading 20px; heading-sm 24px; heading 32px; heading-lg 64px (-0.037em at 64px+); display 96px (204px optional)
- icons: Google Material Symbols/Icons only; no inline SVGs or local files

## COMPONENT OVERRIDES
- btn: Pill CTA filled (white `#ffffff` fill, black text, 100px radius, 8px 12px padding, weight 500, 12-14px); Ghost CTA (transparent, 1px `#615f5c` border, `#d4d0c9` text, 100px radius, 8px 12px padding)
- card: Skill card (`#141414` bg, 10px radius, 1px `#d4d0c9` at ~12% opacity, 20px padding); Stat card (transparent/`#141414` bg, no border, 32-48px weight 400 number, left vertical accent bar `#1fe274` / `#00a8f0` / `#ff9634`, 16-20px `#d4d0c9` label below); Product mockup card (`#fefefe` bg, 10px radius, 20px padding, max-width 480px centered, sole light surface)
- other: centered mono section tags above centered headlines; 3-column grids collapse to 1 column on mobile

## SECTIONS
- header: transparent, flush to edges, no border/bg; lowercase logo ~14-16px weight 400 left; nav links 12px weight 400 white ~24px gap; right cluster secondary links + white pill CTA
- hero: full-bleed golden-hour mountains landscape photo, 80px padding; centered 64-96px weight 300 white headline; subtext 16px weight 400 `#d4d0c9` max-width 480px; side-by-side white filled pill + ghost pill CTAs
- features: 3 skill cards (`#141414`, 10px radius, 1px `#d4d0c9` ~12% border, 20px padding)
- how_it_works: 3 steps inside 1200px frame, 80px gap, centered mono tag + Inter 300 headline
- testimonials: dark editorial layout with `#d4d0c9`/`#878581` text on `#141414`/`#0c0c0c` surfaces
- pricing: 3 tiers with 100px pill CTAs (filled white + ghost)
- faq: accordion items with `#d4d0c9` 10-15% hairline borders
- cta: centered Inter 300 headline + 100px pill CTAs
- footer: secondary links on `#000000`/`#0c0c0c` with `#878581`/`#615f5c` text
- extra: Integration logo chip row (transparent, no containers, brand logo + 12px `#d4d0c9` name, ~32-48px gaps); Stat cards & centered `#fefefe` Product mockup card

## DO / DONT
- do: `#000000` bg, `#141414` cards, `#0c0c0c` nested; Inter 300 headlines, -0.02em body / -0.037em >=64px; 100px pill radius on all interactive elements; warm `#d4d0c9`/`#878581`/`#615f5c` neutrals; JetBrains Mono 10px uppercase plain-text tags
- dont: drop shadows beyond 1px whisper lift or card hover elevations; Inter 600+ for display; cool blue-gray text; chromatic accents outside stat-card left bars; additional surface colors; chip styling on mono section tags
