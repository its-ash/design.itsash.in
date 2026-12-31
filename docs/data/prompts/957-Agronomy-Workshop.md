# THEME: Agronomy Workshop
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: print-meets-product catalog and newsprint zine aesthetic; dense, full-bleed, 1px hairline-bordered grid with flat surfaces and zero shadows
- brand: invent fictional brand name, product names, and English copy; never use "Agronomy Workshop", its logo, trademarks, or product names

## TOKENS
- light: `--color-workshop-blue:#0076ff` (action buttons and active link states only); `--color-hail-yellow:#f4eb59` (promo strip); `--color-pale-sky:#c3d7ee` (soft blue callout); `--color-canvas:#ffffff` (page canvas; use `#fefefe` where near-white needed); `--color-bone:#eeede8` (panels/cards); `--color-ink:#000000` (headings/borders); `--color-press-black:#1e1e1e` (body text); `--color-smudge:#888888` (muted); `--color-ash:#666666` (helper); map into `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success` with contrast pairing
- dark: `@media (prefers-color-scheme: dark)` and `.dark` overrides with inverted contrast-paired `--bg-*`, `--text-*`, `--border-*` tokens
- shape: flat surfaces, `--shadow-sm:none`, `--shadow-md:none`; elevation via surface color shifts and 1px solid black hairline borders only; base unit `4px`, compact density; spacing scale `4, 8, 12, 16, 20, 40px` (`--spacing-gap`); radii: tags `5px`, buttons `5px`, cards `0px`, banners `0px` (map `--radius-sm`/`md`/`lg`); full-bleed layout (no max-width container); section gap `40px`; card padding `16-20px`; element gap `4-12px`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts: condensed grotesque display (`Oswald` or `Barlow Condensed`, weight 500) for headings; serif (`IBM Plex Serif`) for body (`--font-base`); mono (`Space Mono`) for micro-labels
- scale: `--text-caption:10px` (lh 1.2, ls `1px` / +0.1em, mono uppercase for prices/tags/nav); `--text-body:14px` (lh 1.14, ls `-0.28px` / -0.02em, serif stamped editorial feel); `--text-heading-sm:32px` (lh 0.81, ls `-0.64px` / -0.02em, weight 500 condensed); `--text-display:54px` (lh 1.0, ls `-1.08px` / -0.02em, weight 500 condensed; display range 32-54px, lh ~0.81)
- icons: Google Material Symbols/Icons only

## COMPONENT OVERRIDES
- btn: Shop CTA `#0076ff` bg, white text, `5px` radius, `6-10px 20px` padding, uppercase tracked text, full column width in sidebars
- card: `#eeede8` (Bone) bg, `0px` radius, `16-20px` padding, 1px solid `#000000` hairline border, no shadow
- other: promo strip `#f4eb59` bg (`0px` radius); callout `#c3d7ee` bg; tags `5px` radius

## SECTIONS
- header: dense hairline-bordered nav with 10px mono uppercase labels and `#0076ff` active links; optional `#f4eb59` promo strip
- hero: large 32-54px condensed display heading, serif subcopy, `#0076ff` CTA, large full-bleed sharp-edged (`0px` radius) editorial photo (no overlays/filters, e.g., picsum)
- features: 3 `#eeede8` cards (`0px` radius, 1px black border) with Material Icon, title, description
- how_it_works: 3 numbered steps in hairline-bordered grid
- testimonials: quotes with attribution
- pricing: 3 tiers with feature lists and CTAs
- faq: collapsible questions
- cta: centered call to action
- footer: secondary links, fictional brand mark, copyright

## DO / DONT
- do: separate sections/cards with 1px solid black hairline borders rather than whitespace; maintain tight 40px section rhythm and full-bleed `0px` radius imagery; restrict `#0076ff` to action buttons and active link states
- dont: no extra accents beyond Workshop Blue `#0076ff`, Hail Yellow `#f4eb59`, Pale Sky `#c3d7ee`; never use `#0076ff` decoratively; no drop shadows; no image overlays, filters, or rounded card/image/banner corners
