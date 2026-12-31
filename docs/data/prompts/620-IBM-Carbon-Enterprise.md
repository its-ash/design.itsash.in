# THEME: IBM Carbon Enterprise
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: IBM Carbon Enterprise; zero radius, shadowless flat depth via surface layering, strict 8px spacing grid, single `#0f62fe` interactive accent
- brand: enterprise-grade product in English with real dollar pricing, realistic quotes, and 4-5 genuine FAQ entries

## TOKENS
- light: `:root` `--cds-*` tokens + semantic aliases (`--primary`, `--bg-primary`, `--bg-secondary`, `--bg-tertiary`, `--text-primary`, `--text-secondary`, `--text-error`, `--border-default`); `--cds-blue-60: #0f62fe` (sole interactive accent); `--cds-blue-hover: #0043ce`; `--cds-white: #ffffff`; `--cds-gray-100: #161616`; `--cds-gray-70: #525252`; `--cds-gray-30: #c6c6c6`; `--cds-gray-20: #e0e0e0`; `--cds-gray-10: #f4f4f4`; `--cds-red: #da1e28`; page canvas `#f4f4f4` or `#fefefe` (layer `#ffffff` -> `#f4f4f4` -> `#e0e0e0`)
- dark: `@media (prefers-color-scheme: dark)` + `.dark` class; `--cds-gray-100: #161616` background, `#f4f4f4` text; inverted layering (gray 100 -> gray 90 -> gray 80); `--cds-blue-60` remains accent
- shape: `--radius-sm: 0px`, `--radius-md: 0px`, `--radius-lg: 0px`; `--shadow-sm: none`, `--shadow-md: none`; `--spacing-gap` strict 8px multiples across all margins/padding; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast: 110ms`; `--transition-normal: 160ms`; `--ease-standard: cubic-bezier(0.2, 0, 0.38, 0.9)`

## TYPOGRAPHY & ICONS
- fonts: `--font-base`: Google Fonts `IBM Plex Sans`, weights `300`, `400`, `600` only
- scale: `60px` desktop display headlines (fluid to ~`36px` mobile) at weight `300`; `14px` body at weight `400`, `letter-spacing: 0.16px`; `12px` labels/eyebrows at weight `600`, `letter-spacing: 0.32px`
- icons: Google Material Symbols only (theme toggle, feature cards, loading spinner, validation icons)

## COMPONENT OVERRIDES
- btn: `border-radius: 0px`; `.btn-primary` solid `#0f62fe` bg, `#ffffff` text, hover `#0043ce`; `.btn-secondary` transparent with `1px solid #161616`, hover `#c6c6c6` border; focus `2px solid #0f62fe` outline with `2px` offset; active `scale(0.97)` or `1px` inset border shift; `.btn-danger` uses `--cds-red` (`#da1e28`)
- card: `background: var(--bg-secondary)` (`#f4f4f4` on white sections), `1px solid #c6c6c6` border, `0px` radius, 8px-grid padding; hover shifts border to `#0f62fe` (no shadows, no transforms)
- other: bottom-border inputs only (`border: none; border-bottom: 2px solid var(--cds-gray-100); background: transparent; border-radius: 0px`), focus/valid border `#0f62fe` (+ check icon), invalid `--cds-red` (+ error icon); FAQ accordion acts as disclosure (not modal) with Carbon focus ring

## SECTIONS
- header: logo, nav links, Material Symbol theme toggle, primary CTA button
- hero: `60px` weight-`300` headline, subcopy, primary + secondary CTAs, layered `--bg-primary` background
- features: 3 cards on Gray 10 (`#f4f4f4`) background, each with a Material Symbol icon
- how_it_works: 3 numbered steps (`01`/`02`/`03` eyebrow labels, weight `600`) on `#ffffff` background
- testimonials: 3 quote cards on Gray 10 (`#f4f4f4`) background
- pricing: 3 tiers with real dollar amounts; middle tier emphasized with `#0f62fe` border and "Recommended" label
- faq: 4-5 genuine enterprise entries in accessible disclosure accordion
- cta: Gray 100 (`#161616`) dark band, white weight-`300` headline, bottom-border email input + primary button
- footer: Gray 100 (`#161616`) background, secondary link columns, copyright

## DO / DONT
- do: enforce 8px grid multiples everywhere; create depth solely via background layering; keep `#0f62fe` as the sole interactive accent; use 2px bottom-border inputs
- dont: never use pure `#ffffff` as page canvas; never use box-shadows or card hover transforms; never use rounded corners (`>0px`); never render boxed text inputs
