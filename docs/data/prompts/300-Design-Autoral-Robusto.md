# THEME: Design Autoral Robusto ("Robusto Atelier")
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Cultural & Heritage; Era 2026+ "The Value of Craftsmanship"; digital atelier of solid wood, full-grain leather, aged gold, warm beige canvas; inspired by Sergio Rodrigues; generous whitespace, slow confident motion (0.6s ease-in-out)
- brand: "ROBUSTO" / "Robusto Atelier" ("Authorial Brazilian Design"); English copy (Brazilian proper nouns like "Sérgio Rodrigues", "São Paulo" ok; BRL prices e.g. "R$ 4.900"); no lorem ipsum

## TOKENS
- light: default "Atelier" mode; `--primary:#4A2C2A` (Dark Brown); `--secondary:#B8860B` (Aged Gold, 2px borders/icons); `--gold-text:#8B6508` (AA-safe small gold text); `--bg-primary:#F5F5DC` (Beige); `--bg-secondary:#fefefe` (never `#ffffff`); `--text-primary:#4A2C2A`; `--text-secondary:#36454F` (Lead Gray); `--text-success:#006400` (Bottle Green); `--text-error:#8B0000` (Deep Red); `--border-default:rgba(74, 44, 42, 0.25)`; `--border-success:#006400`; `--border-error:#8B0000`; supporting `--wood:#4A2C2A`, `--leather:#3B2422`, `--green:#006400`, `--navy:#000080`, `--lead:#36454F`; `#000000` reserved for footer band and text accents only
- dark: "Workshop Night" (`.dark` + `@media (prefers-color-scheme: dark)`, persisted in `localStorage` key `robusto-theme`); `--bg-primary:#1C110E`; `--bg-secondary:#2A1A15`; `--text-primary:#F5F5DC`; `--text-secondary:#C9B8A6`; `--secondary:#D4A017` and `--gold-text:#D4A017`; `--border-default:rgba(245, 245, 220, 0.2)`; primary buttons invert to aged-gold bg with `#1C110E` text
- shape: `--radius-sm:5px` (signature border `2px solid var(--secondary)`); `--radius-md:10px`; `--radius-lg:18px`; warm `--shadow-sm`/`--shadow-md` (e.g., `0 2px 8px rgba(74,44,42,0.12)`); `--spacing-gap`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`
- motion: `--transition-fast:0.25s ease-in-out`; `--transition-normal:0.6s ease-in-out`; `--ease-standard:ease-in-out` (prefer property-specific transitions over `all`); IntersectionObserver layer-reveal `.is-revealed` (`opacity:0; translateY(24px)` -> settled over 0.6s, 80-120ms child stagger, visible if no JS); `prefers-reduced-motion` disables zoom & reveal transforms (opacity only)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Lora` (`--font-display`) + `Inter` (`--font-base`)
- scale: hero `clamp(2.5rem, 6vw, 4.5rem)` Lora; section headings `clamp(1.75rem, 3.5vw, 2.5rem)` Lora; body `1rem`-`1.0625rem` Inter `line-height:1.65`
- icons: Google Material Symbols Rounded (`light_mode`/`dark_mode`, `menu`, `forest`, `texture`, `history_edu`, `format_quote`, `star`, `check`, `expand_more`, `progress_activity`, `close`); zero inline SVGs, local files, or emoji icons

## COMPONENT OVERRIDES
- btn: `--radius-sm`, Inter 600, min 44x44px; `.btn--primary` (dark brown bg, beige text, 2px gold border; dark mode gold bg `#1C110E` text); `.btn--secondary` (transparent, brown text, 2px gold border, fills beige on hover); `.btn--danger` (deep red bg/border); focus-visible `3px` gold outline offset 2px; active `scale(0.97)`; `.is-loading` animated `progress_activity` or CSS border spinner
- card: flex col, `--bg-secondary`, 1px `--border-default` -> `2px` gold on hover/focus-within, `--radius-md`, `--shadow-sm`, hover `translateY(-2px)` + `--shadow-md` over 0.6s; `.skeleton` shimmer
- other: custom CSS in Tailwind-style `@layer` blocks (`tokens -> base -> layouts -> components -> utilities`), BEM + 3 mandatory CSS-only utilities: `.solid-wood-texture` (layered `repeating-linear-gradient` wood grain), `.leather-detail` (layered `radial-gradient` leather stippling), `.product-zoom-hover` (`overflow:hidden`, `scale(1.08)` + brightness lift on hover/`:focus-within` over 0.6s); product photos via `https://picsum.photos` stable seeds + `filter:sepia(0.15) saturate(0.95) contrast(1.02)`; FAQ `.faq-item` button+region using `grid-template-rows:0fr -> 1fr` and 180deg `expand_more`; `.input-group` gold focus ring

## SECTIONS
- header: sticky; Lora wordmark "ROBUSTO" + "Authorial Brazilian Design", nav (Craft, Process, Testimonials, Pricing, FAQ), theme toggle, primary CTA; beige bg, 2px gold bottom border, `--shadow-sm` on scroll; mobile `menu` dropdown (`--z-dropdown`)
- hero: split flex (col mobile); left: eyebrow ("Handcrafted in the Brazilian atelier tradition"), Lora H1, subcopy, "Explore the Collection" + "Our Craft"; right: hero photo in 2px gold frame with `.product-zoom-hover` + `.leather-detail` badge ("Solid hardwood & full-grain leather"); anchored by `.solid-wood-texture` strip
- features: "The Craft" 3 wrapping cards (`forest` Solid Hardwood, `texture` Full-Grain Leather, `history_edu` Built for Generations)
- how_it_works: 3 steps (01 "Choose Your Piece", 02 "We Craft It by Hand", 03 "Delivered & Guaranteed") with large Lora gold numerals, gold rule line on desktop, icons, staggered layer-reveal
- testimonials: 3 cards with `.leather-detail` accent band, `format_quote`, 5 gold `star`s (`aria-label="Rated 5 out of 5"`), collector quotes (e.g., "Mariana C., Collector, São Paulo"), picsum avatars
- pricing: 3 tiers: "Signature Piece" (R$ 4.900), "Atelier Collection" (R$ 18.900, featured "Most Chosen" badge, 2px gold border, `--shadow-md`, slight elevation), "Bespoke Commission" ("Request a Quote"); `check` lists, BRL formatting
- faq: 5-6 items (lead times, wood species, leather care, delivery/assembly, warranty, international shipping)
- cta: full-width `.solid-wood-texture` band with beige text over solid scrim; Lora H2; email consultation form (loading->success, `aria-live`)
- footer: `#000000` bg, beige text, gold hover underlines; brand blurb, 4 link cols (Collection, The Atelier, Care & Support, Legal), contact line, copyright ("© 2026 Robusto Atelier, Authorial Brazilian Design. All rights reserved."), back-to-top link

## DO / DONT
- do: use `#fefefe` instead of `#ffffff`; use `--gold-text` (`#8B6508`) for small gold text in light mode; apply warm sepia filter to all product photos; use CSS-only wood/leather textures
- dont: use external texture image files; use `#000000` outside footer band and text accents; omit "Workshop Night" dark mode
