# THEME: Space Grotesk Typography
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Techy, retro-futuristic sans; keywords: Space Grotesk, Web3, crypto, data-driven, code DNA; era: Retro-Futuristic; category: Typography-Driven (zero photographic imagery; mood/rhythm via type scale, weight/tracking contrast, solid color blocks, Material Symbols)
- brand: Invent one coherent Web3 / crypto / data-driven product (e.g. on-chain analytics platform); polished English copy, no lorem ipsum

## TOKENS
- light: NONE (Dark-Only exception: "Light: No / Dark: Full"; `:root` burgundy/cream is the single always-on theme; no light palette, no theme toggle, no `prefers-color-scheme` overrides; only near-light surface is the on-palette inverted cream Final CTA `#FFE3C3`, never `#ffffff`)
- dark: `--primary:#FFE3C3` (warm cream: CTA fills, highlights, featured surfaces); `--secondary:#73001C` (deep burgundy: base brand); `--bg-primary:#73001C` (page base); `--bg-secondary:#8A0023` (cards, sticky header); `--bg-inset:#5C0016` (alternating bands, footer); `--text-primary:#FFE3C3`; `--text-secondary:#E3C3A4` (muted cream, verify >=4.5:1 on every bg); `--text-success` mint green readable on burgundy (e.g. `#7BE3A2`); `--text-error` bright coral red distinct from burgundy (e.g. `#FF8A8A`, never burgundy-adjacent); `--border-default:rgba(255,227,195,0.25)`; `--border-success` & `--border-error` derived from feedback tokens; mandatory pairing: cream bg <-> burgundy text, burgundy bg <-> cream text everywhere
- shape: `--radius-sm:2px`; `--radius-md:4px`; `--radius-lg:8px` (sharp techy corners); `--shadow-sm` & `--shadow-md` deep low-opacity shadows tuned for dark burgundy; `--spacing-gap:1.5rem`; container max-width 72rem
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.22, 1, 0.36, 1)`; `--z-header:50`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`; optional IntersectionObserver scroll reveal (fade + <=12px translate, disabled under `prefers-reduced-motion`, content visible without JS)

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Space Grotesk', sans-serif` ONLY (Google Fonts, weights 300-700)
- scale: Display (`h1`-`h3`, hero headline, section titles, step numerals, prices): `letter-spacing:-0.03em; line-height:0.9; font-weight:700`, fluid `clamp()`, add vertical padding so descenders (g, y, p) never clip at 0.9 leading; Hero `clamp(3.25rem, 9vw, 8rem)` (~50% desktop viewport width); Body: `line-height:1.6; letter-spacing:0; font-weight:400` in `--text-secondary` (never 0.9 leading on paragraphs); Eyebrows: uppercase, weight 500, tracking `0.12em`-`0.16em`, small size; strictly left-aligned everywhere (`text-align:center` forbidden on headings/paragraphs; button labels only)
- icons: Google Material Symbols (Outlined) via Google Fonts stylesheet; feature icons, pricing checks, quote glyphs, CTA arrows, accordion chevrons, mobile menu, footer social icons, validation icons; raw inline SVGs and local icon files forbidden

## COMPONENT OVERRIDES
- btn: Space Grotesk 500, `--radius-md`; `.btn--primary` cream fill + burgundy text; `.btn--secondary` transparent, 1.5px cream border, cream text (hover inverts to cream fill + burgundy text); `:focus-visible` `outline:2px solid var(--primary); outline-offset:3px`; `.btn--danger` visually distinct on burgundy; featured card button uses burgundy fill + cream text
- card: `--bg-secondary`, 1px `--border-default`, `--radius-lg`, `--shadow-sm`, `align-items:flex-start` (sanctioned left-align exception); `.card--featured` inverted cream surface + burgundy text + "Most popular" badge; `.card--skeleton` shimmer & `.card--empty` defined
- other: Tailwind CSS Play CDN for layout utilities only (flex, wrap, gap, padding, responsive prefixes; permitted inline `tailwind.config` in `<head>`; no hardcoded color utilities); sticky header `--bg-primary` with `--border-default` bottom; FAQ `.faq__trigger` (`grid-template-rows:0fr->1fr`) with rotating chevron, strictly left-aligned Q&A; omit modal unless explicitly needed

## SECTIONS
- header: Sticky; Space Grotesk 700 wordmark, anchor links to all sections, primary CTA; mobile Material Symbol hamburger toggling flex-column menu (focus moves in on open, returns on close)
- hero: Solid `#73001C` field; 2D isolated oversized left-aligned headline block vertically centered (~50% viewport width), eyebrow, subcopy, primary + secondary CTA
- features: Alternate bands (`--bg-primary`/`--bg-inset`/`--bg-secondary`); section title + 3 cards (flex row -> column on mobile) with Material Symbol icon, title, description
- how_it_works: Section title + 3 steps with oversized `01 / 02 / 03` display numerals (numerals are the visual)
- testimonials: Section title + 3 left-aligned quote cards (Material Symbol quote glyph, quote, author + role)
- pricing: Section title + 3 tiers; middle tier `.card--featured` inverted (cream surface, burgundy text, "Most popular" badge, inverted button), check icons on feature list
- faq: Section title + 5-6 accordion items
- cta: Inverted solid `#FFE3C3` cream block (on-palette color block, NOT light mode) with oversized `#73001C` display headline, burgundy-fill/cream-text CTA and/or email capture
- footer: `--bg-inset`; wordmark, 2-3 secondary link columns, Material Symbol social icons, copyright, optional newsletter form

## DO / DONT
- do: Alternate section bands between `--bg-primary`, `--bg-inset`, `--bg-secondary`; strictly left-align all headings, paragraphs, card interiors (`align-items:flex-start`), and FAQ text; add vertical padding to 0.9-leading display text; use strict BEM custom classes + Tailwind layout utilities only
- dont: Do NOT invent a light-mode palette, render a theme toggle, or add `prefers-color-scheme` overrides; do NOT use `#ffffff`, photography/imagery, or inline SVGs; do NOT center headings/paragraphs or hardcode hex values in HTML/component CSS
