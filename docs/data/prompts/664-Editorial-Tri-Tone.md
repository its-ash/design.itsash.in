# THEME: Editorial Tri-Tone
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2010s fashion-magazine editorial system built from strictly three colors (Dusty Pink, Mustard Cream, Deep Burgundy); moody, full-bleed color-block collision, typographic only (zero external/CDN images)
- brand: fictional fashion-editorial brand; original English editorial copy; BEM exclusively; custom CSS (optionally `@layer`/`@apply` mapped to tokens); build ONLY the exact 8 sections listed

## TOKENS
- light: brand `--pink:#F2B6C6`, `--cream:#F2D86A`, `--burgundy:#7A1F35`, `--burgundy-deep:#4A0F20`; semantic `--primary:#7A1F35`, `--secondary:#F2D86A`, `--bg-primary:#F2B6C6`, `--bg-secondary:#F2D86A`, `--text-primary:#7A1F35`, `--text-secondary:rgba(122,31,53,0.75)`, `--border-default:#7A1F35`, `--border-width:2px`; functional exception ONLY for success/error: muted editorial green/red (e.g. `#2F6B4F` / `#B3261E` on light fields, brightened on burgundy/dark, >=4.5:1); `#fefefe` only if near-white unavoidable (never `#ffffff`)
- dark: complete dark token set + functional toggle under `.dark` + `@media (prefers-color-scheme: dark)` (source marks "Partial": signature tri-tone full-bleed fields may persist or darken while cards, forms, buttons, footer, text fully invert); `--bg-primary:#2A0B14`, `--bg-secondary:#3A1220`, `--text-primary:#F2B6C6`, `--text-secondary:rgba(242,182,198,0.75)`, inverted borders, brightened success/error
- shape: `--radius-sm:0px`, `--radius-md:2px`, `--radius-lg:4px` (sharp editorial corners); `--border-width:2px`; `--shadow-sm`, `--shadow-md` tinted `rgba(74,15,32,...)` (never pure black); `--spacing-gap:1.5rem`; `--z-dropdown:10`, `--z-modal:100`, `--z-toast:200`; single col `<900px`, 3 cols >=900px
- motion: `--transition-fast:200ms`, `--transition-normal:250ms`, `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; `prefers-reduced-motion:reduce` disables transforms, spinner motion, and accordion height animation (instant state changes)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`: `--font-display:'Bricolage Grotesque'` (400/500/700/800; 800 headlines, 700 titles/buttons), `--font-base:'Bricolage Grotesque'`, `--font-serif:'Instrument Serif'` (400 + italic; subheads, pull-quotes, italic testimonial quotes); eyebrow kickers uppercase letter-spaced Bricolage Grotesque
- scale: H1 `clamp()` (~3rem -> 8rem)
- icons: Material Symbols Outlined only (`dark_mode`, `light_mode`, `format_quote`, `check`, `expand_more`, `error`, `close`, social icons)

## COMPONENT OVERRIDES
- btn: 2px solid `--border-default`, Bricolage 700, sharp corners; light fields: burgundy fill + pink text; burgundy fields: cream fill + burgundy text; hover `translateY(-2px)` + `--shadow-md` or brightness (200-250ms); focus-visible 2px outline `--cream`/`--pink`, offset `3px`; active `scale(0.97)`; `.is-loading` CSS border spinner in `currentColor`; `.btn-danger` if destructive control exists
- card: `align-items:center`, `--bg-secondary` or field-matched bg, 2px solid `--border-default`, `--radius-md`; hover `translateY(-2px)` + shadow lift; focus-within border thickens/shifts color; define CSS shimmer skeleton utility & `.card--empty` fallback pattern
- other: `.input-group` valid (`--border-success` + `check`), invalid (`--border-error` + `error` + text)

## SECTIONS
- header: fixed always-visible top-right viewport theme toggle (`dark_mode`/`light_mode`); skip link + semantic header landmark
- hero: full-bleed Pink `#F2B6C6`; eyebrow kicker, giant Bricolage 800 H1, Instrument Serif subhead, dual CTAs (primary + ghost); visuals strictly from type scale, color blocks, thick borders
- features: full-bleed Cream `#F2D86A`; 3 `.card`s (1->3 cols >=900px), 48px Material icon, Bricolage 700 title, editorial copy
- how_it_works: full-bleed Burgundy `#7A1F35`; 3 steps with oversized Bricolage 800 numerals `01 / 02 / 03` alternating pink/cream, pink/cream text throughout
- testimonials: full-bleed Pink `#F2B6C6`; 3 editorial pull-quotes in Instrument Serif italic, `format_quote` icon, name + role; row -> stacked col
- pricing: full-bleed Cream `#F2D86A`; 3 `.card` tiers; middle `.card--featured` full-bleed burgundy card with cream text + "Most Popular" badge; Bricolage 800 prices, Material `check` lists, field-paired `.btn` per tier
- faq: full-bleed Burgundy `#7A1F35`; >=4 items, `<button aria-expanded>` + `aria-controls`, `expand_more` rotates 180deg, `grid-template-rows:0fr->1fr` over `--transition-normal`
- cta: full-bleed Pink `#F2B6C6`; giant Bricolage 800 statement + email capture form (`.input-group` + submit loading -> success + `aria-live`)
- footer: deep burgundy `#4A0F20` with pink text; brand mark, secondary cols (About, Contact, Privacy Policy, Terms, social labels Instagram/Pinterest/TikTok + Material icons), copyright, back-to-top link, animated underline hover

## DO / DONT
- do: enforce tri-tone pairing (pink/cream -> burgundy text ~5.9:1 / ~7.1:1; burgundy -> pink/cream text); render the exact 8 sections in order
- dont: introduce colors outside the tri-tone except muted editorial success/error tokens; use pure black shadows (`rgba(74,15,32,...)` only) or `#ffffff`; add external images or extra sections
