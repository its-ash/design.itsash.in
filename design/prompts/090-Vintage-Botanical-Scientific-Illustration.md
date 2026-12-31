# THEME: Vintage Botanical Scientific Illustration
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Victorian scientific folios & herbarium specimen plates; scholarly, organic, timeless; aged parchment, hand-inked botanical anatomy, ornate vine borders, watercolor washes, coffee stains, ink bleed, academic figure annotations ("Fig. 1", "Plate II")
- brand: coherent Art & Illustration product (e.g. curated archive/shop of vintage botanical plates or botanical illustration masterclass, e.g. "The Herbarium Press"); scholarly English voice

## TOKENS
- light: `:root` "Aged Parchment" (default); `--bg-primary:#F0E5D3` (aged parchment), `--bg-secondary:#FAF4E8` (elevated plates/cards), `--text-primary:#1A1512` (faded ink), `--text-secondary:#5D4037` (earth brown), `--primary:#4A6741` (leaf green: buttons/links/frames), `--secondary:#5D4037` (earth brown), `--accent:#BF6B63` (dried rose: decorative flourishes & large display text only), `--accent-deep:#A34F47` (darkened rose required for small accent text AA), `--text-success:#4A6741`, `--text-error:#9C3D2E` (madder red), `--border-default:#4A6741` (`rgba(74,103,65,0.35)` hairline), `--border-success:#4A6741`, `--border-error:#9C3D2E`; near-white `#FEFEFE` max if needed, never `#ffffff`
- dark: `.dark` + `@media (prefers-color-scheme: dark)` "Midnight Herbarium" (mandatory despite source light-only wish); `--bg-primary:#1E1A14` (deep umber parchment), `--bg-secondary:#2A241B`, `--text-primary:#EFE6D5`, `--text-secondary:#C9B99B`, `--primary:#7A9A6E` (sage), `--secondary:#A98A72`, `--accent:#D98E85`, `--accent-deep:#E3A49C`, `--text-success:#7A9A6E`, `--text-error:#E08573`, `--border-default:rgba(122,154,110,0.45)`; persistence key `'theme'`
- shape: `--radius-sm:2px` (buttons), `--radius-md:4px`, `--radius-lg:8px`; `--shadow-sm:0 1px 3px rgba(93,64,55,0.15)`, `--shadow-md:0 4px 12px rgba(93,64,55,0.22)` (warm brown-tinted shadows, never pure black); `--spacing-gap`; `--z-dropdown:10`, `--z-modal:100`, `--z-toast:200`
- motion: `--transition-fast:150ms`, `--transition-normal:300ms`, `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-display:'Playfair Display'` (headings/display), `--font-base:'Lora'` (body copy)
- scale: fluid `clamp()` typography; italic Latin specimen captions; small-caps section labels ("PLATE I - FEATURES") via `text-transform` + `letter-spacing`; subtle 1px low-opacity ink `text-shadow` (ink bleed) on headings
- icons: Google Material Symbols Rounded only (`local_florist`, `eco`, `spa`, `science`, `menu_book`, `search`, `archive`, `auto_stories`, `check`, `help`, `expand_more`, `close`, `arrow_forward`, `dark_mode`, `light_mode`); zero inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--secondary`, `.btn--danger` (madder red, distinct in both themes); `1px solid` border (green for outline), `--radius-sm`; hover brightness shift + warm shadow; focus `outline:2px solid var(--primary); outline-offset:2px`
- card: `.card` / `.plate` specimen-plate framing: `--bg-secondary`, double ornate border (outer `1px solid --border-default` + inner offset rule via `::after` with `inset`), `padding:20px`, `--shadow-sm`, "Fig. N" annotations, italic captions; hover `translateY(-2px)` + `--shadow-md` + border shift toward `--accent`; `.card--skeleton` parchment-tinted shimmer
- other: parchment texture on body (`background-image:url('https://www.transparenttextures.com/patterns/ag-square.png')` over `--bg-primary`); watercolor wash (`radial-gradient` leaf green/dried rose, opacity <= 0.12) via pseudo-elements; 1-2 concentric `radial-gradient` earth-brown coffee stains (Hero & Footer); corner flourishes via rotated Material Symbols glyphs; dotted leader lines (`border-bottom:1px dotted`); ink-tinted modal backdrop; reusable `.input-group`, `.section-label`, `.fig-caption`

## SECTIONS
- header: sticky parchment bar, hairline bottom border; wordmark (e.g. "The Herbarium Press"), anchor nav (Features, Method, Testimonials, Pricing, FAQ), Material sun/moon theme toggle
- hero: Victorian folio title plate; small-caps eyebrow "PLATE I", oversized Playfair Display `h1`, Lora subheadline, 2 CTAs (solid leaf-green primary, outlined secondary), "Fig. 1" annotation with dotted leader line, watercolor wash, 1 coffee stain, 4 corner flourishes
- features: 3 specimen-plate cards with circular icon medallion (Material Symbol inside 1px green ring), "Fig. 2-4" numbering, title, 2-3 sentences
- how_it_works: 3 numbered field-note entries connected by dotted vine CSS border, numbers in small-caps circles
- testimonials: 3 "letters of correspondence" on `--bg-secondary` framed cards; italic Lora quotes, oversized decorative quotation mark, small-caps attribution + role
- pricing: 3 catalogue plates (e.g. $12 / $29 / $79); middle tier elevated (extra padding, accent double border, "Most Selected" badge, `translateY(-4px)` desktop); Material `check` feature lists; per-tier CTAs (may open pricing detail modal)
- faq: 5-6 genuine Q&As (licensing, formats, print shipping, refunds); `<details>/<summary>` or button accordion styled as index entries with dotted leaders & rotating `expand_more`
- cta: full-width parchment banner, ornate double border, watercolor wash, strong CTA + email capture `.input-group`
- footer: deep ink-brown panel (inverted tokens), wordmark, secondary link columns (Resources, Company, Legal), coffee stain, small print, JS dynamic copyright year

## DO / DONT
- do: mark all decorative texture/wash/stain/flourish layers `aria-hidden="true"` and `pointer-events:none`; document equal-height stretch exception on pricing cards in CSS; use BEM (`block__element--modifier`)
- dont: never use pure `#ffffff` or pure black shadows; never use `--accent` (`#BF6B63`) for small text (use `--accent-deep`); never include inline SVGs or lorem ipsum
