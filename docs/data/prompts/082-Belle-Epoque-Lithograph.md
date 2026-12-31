# THEME: Belle Époque Lithograph
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Nostalgic, Aristocratic, Elegant; late 19th-century Art Nouveau / Alphonse Mucha lithograph aesthetic; aged parchment, watercolor radial washes, ink hatching, ribbon banners, floral flourishes
- brand: unified Cultural & Heritage concept (e.g., museum membership, heritage experience, or artisan atelier) carried consistently in English across all sections; no lorem ipsum

## TOKENS
- light: `--primary: #A83E36` (accent red); `--secondary: #C5A065` (gold); `--bg-primary: #F3EAD3` (parchment); `--bg-secondary: #EFE3C8`; `--text-primary: #3E2F26`; `--text-secondary: #6B5544`; `--text-success: #7DA37D` (sage green); `--text-error: #A83E36`; `--border-default: #C5A065`; `--border-error: #A83E36`; `--border-success: #7DA37D`; supporting `--sage: #7DA37D`, `--rose: #D48C8C`, `--gold: #C5A065`; dark ink surfaces (`#3E2F26`, e.g., footer) pair with `#F3EAD3` text
- dark: `@media (prefers-color-scheme: dark)` + `.dark` class + `localStorage`; `--bg-primary: #2B211B` (aged dark leather); `--bg-secondary: #3E2F26`; `--text-primary: #F3EAD3`; `--text-secondary: #D8C9A8`; `--primary: #D48C8C`; `--secondary: #C5A065`; muted gold borders `#8A744A`; ornamental gold-framed toggle button
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px` (sharp ornamental corners); warm shadows `--shadow-sm`, `--shadow-md` (`0 4px 12px rgba(62,47,38,0.15)`); inset vignette `box-shadow: inset 0 0 20px rgba(0,0,0,0.1)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`
- motion: `--transition-fast: 0.15s`; `--transition-normal: 0.3s`; `--ease-standard: cubic-bezier(0.25, 0.8, 0.25, 1)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Cinzel Decorative` (`--font-display`, display headings), `Cormorant Garamond` (`--font-base`, body), `Great Vibes` (ornamental accents/signatures/quotes)
- scale: fluid sizing, breakpoints at ~768px and ~480px
- icons: Google Material Symbols exclusively (check marks, expand/collapse, loading spinner, validation, empty state); zero inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-primary` (`--primary` bg, `--bg-primary` text), `.btn-secondary` (transparent, `--secondary` gold border), `.btn-danger`; gold `outline`/`box-shadow` focus ring
- card: `.card` on `--bg-secondary` parchment; fine double-line gold `#C5A065` and red `#A83E36` lithograph borders (`border-image` or layered pseudo-element corner flourishes) + inset vignette; parchment-toned `.skeleton` shimmer
- other: Tailwind CSS via CDN driven through `@layer`/`@apply` in `style.css` mapped to CSS vars + `.btn`, `.card`, `.input-group`, `.section-title`, `.ribbon-banner`; CSS-only Art Nouveau floral borders, layered `radial-gradient` paper washes, low-opacity `repeating-linear-gradient` ink hatching; `.ribbon-banner` headings via `clip-path`/pseudo-elements in `--primary` or `--sage` with `--bg-primary` text

## SECTIONS
- header: nav + ornamental gold-framed dark-mode toggle
- hero: full-width framed lithograph composition with inset vignette, `Cinzel Decorative` headline, `.ribbon-banner` subtitle, dual CTAs (primary red, secondary gold-outlined)
- features: 3 `.card` items with double-line ornamental frames and heritage copy
- how_it_works: 3 steps in ornamental layout
- testimonials: 3 `.card` items with quotes in `Great Vibes` or italic `Cormorant Garamond`, attribution, `--sage`/`--rose` accents
- pricing: 3 `.card` tiers; middle tier visually elevated (larger scale/ornate frame, "Most Cherished" ribbon); Material `check` lists + CTA
- faq: >=5 Q&As using `<details>`/`<summary>` or ARIA disclosure, ornamental gold dividers, Material Symbol indicator, optional `.input-group` search field
- cta: Final CTA with `.input-group` email capture (sage-green valid state + `check`, `--border-error` invalid state)
- footer: deep ink `#3E2F26` background with `#F3EAD3` text; secondary link columns + copyright

## DO / DONT
- do: build all floral, hatching, vignette, and ribbon ornamentation in pure CSS; keep radii <= `8px`; maintain one consistent naming convention (BEM or fixed utility set)
- dont: use inline SVGs, local icon files, or lorem ipsum; rely on color alone for states; mix naming conventions
