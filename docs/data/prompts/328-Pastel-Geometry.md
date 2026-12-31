# THEME: Pastel Geometry
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: friendly, organized, modern, approachable Corporate & SaaS (2024-2026 Friendly Modern era); white cards floating on pastel blue with geometric vertical pill accents
- brand: realistic English copy for a fictional SaaS product (real headlines, features, quotes, tiers, FAQ answers); no lorem ipsum

## TOKENS
- light: default; `--bg-primary: #c8d9e6` (pastel blue; never pure `#ffffff`, use `#fefefe` if near-white needed); `--bg-secondary: #faf9f7` (card white); `--text-primary: #1a1a1a`; `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; `--pill-pink: #f0b4d4`; `--pill-mint: #a8d4c4`; `--pill-sage: #5a7c6a`; `--pill-lavender: #9b8dc4`; `--pill-violet: #7c6aad`; `--primary: var(--pill-violet)` (#7c6aad + white text, AA); `--secondary: var(--pill-sage)` (#5a7c6a + white text, AA); pink/mint/lavender are accent-only paired with `--text-primary`
- dark: "Pastel Dusk" under `.dark` + `@media (prefers-color-scheme: dark)` (mandatory override of light-only brief); `--bg-primary: #232939`; `--bg-secondary: #2c3244`; `--text-primary: #f2f4f8`; `--text-secondary: #b9c0d0`; keep 5 pill hues recognizable, lightening sage and violet for AA contrast on dark surfaces
- shape: `--radius-sm`, `--radius-md`, `--radius-lg: 24px`; `--shadow-sm`, `--shadow-md: 0 8px 32px rgba(0,0,0,0.08)`; `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast: 150ms`; `--transition-normal: 250ms` (all hover/state transitions 250ms); `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Plus Jakarta Sans', sans-serif` (weights 400, 500, 600, 700, 800) via Google Fonts
- scale: display headings 700/800; body 400/500
- icons: Google Material Symbols only (`download`, `menu`, `close`, `check`); no inline SVGs, local icon files, or emoji icons

## COMPONENT OVERRIDES
- btn: primary uses `--pill-violet` + white text; secondary uses `--pill-sage` + white text or outlined; `.btn-danger` distinct in both themes; active `scale(0.97)`; 250ms transitions
- card: mandatory `.card { background: #faf9f7; border-radius: 24px; box-shadow: 0 8px 32px rgba(0,0,0,0.08); }` mapped via `--bg-secondary`, `--radius-lg`, `--shadow-md`; hover `translateY(-2px)` + shadow shift in 250ms
- other: mandatory decorative classes `.pill { width: 24px; border-radius: 12px; position: absolute; right: -12px; }`, `.pill-short { height: 40px; }`, `.pill-medium { height: 60px; }`, `.pill-tall { height: 80px; }`; Tailwind CSS or `@layer`/`@apply` custom CSS mapping utilities to CSS variables or `.btn`/`.card`/`.input-group`; single consistent convention (BEM or fixed set); contain `-12px` pill overhang with `overflow-x: clip` on `body` or section wrapper

## SECTIONS
- header: sticky nav hosting theme toggle, logo, section anchors, primary CTA; mobile menu with Material `menu`/`close`
- hero: display headline (800), subheadline (400/500), primary + secondary CTA, hero `.card` with CSS-only abstract geometric product-preview mock (circles, bars, blocks in the 5 pill colors, no screenshots) + vertical pill stack centered on right edge (~12px gap, `aria-hidden="true"`, top to bottom: pink `.pill-short`, mint `.pill-medium`, sage `.pill-tall`, lavender `.pill-medium`, violet `.pill-short`) + Material `download` action icon inside rounded accent chip in card corner
- features: 3 `.card`s with Material icon in pastel accent chip rotating pink, mint, lavender; title (700), description
- how_it_works: 3 numbered steps with geometric number badges in pill colors, short title + description
- testimonials: 2-3 `.card`s with quote, CSS pastel initial-circle avatar (no external images), name, role
- pricing: 3 tiers; middle highlighted with "Most popular" badge; Material `check` checklists; 1 `.btn` per tier
- faq: 5-6 accordion items (`<details>`/`<summary>` or button + `aria-expanded`), 250ms expand/collapse
- cta: large `.card` with headline, copy, email `.input-group` + submit button; optionally repeat smaller pill motif
- footer: Product, Company, Resources, Legal link columns; Material-icon social links; copyright

## DO / DONT
- do: ship complete "Pastel Dusk" dark mode; contain `-12px` pill overhang via `overflow-x: clip`; mark decorative pills `aria-hidden="true"`; keep mandatory class names (`.card`, `.pill`, `.pill-short`, `.pill-medium`, `.pill-tall`)
- dont: place white text on pink, mint, or lavender pills; use pure `#ffffff` background; let `-12px` pills cause horizontal scroll on mobile; mix naming conventions
