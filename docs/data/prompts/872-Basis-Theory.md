# THEME: Basis Theory
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: clean developer infrastructure and payment relay aesthetic; crisp paper/cloud surfaces contrasted with dark graphite/ink bands and electric aqua/lime accents
- brand: fictional brand name, product, and English copy; never use "Basis Theory", its logo, trademarks, or product names

## TOKENS
- light: `--color-paper: #ffffff` (use `#fefefe` for near-white surfaces where pure white is avoidable); `--color-ink: #18181b` (headings, primary text, logo, dark bands); `--color-graphite: #27272a` (dark cards, code panels, utility buttons); `--color-cloud: #f4f4f5` (muted surfaces, pale cards); `--color-steel: #d4d4d8` (hairline separators, diagram outlines); `--color-slate: #71717a` (nav labels, supporting copy, inactive tabs); `--color-charcoal: #3f3f46` (emphasized body copy); `--color-aqua-relay: #94faf0` (filled conversion buttons, selected markers, diagram highlights); `--color-lime-notice: #d4f796` (announcement strips, promo controls); `--color-volt-lime: #bff660` (developer buttons, compact highlights); `--color-signal-sweep: linear-gradient(90deg, #07cddf 52%, #9eed15 100%)` (rare connector accent)
- dark: `@media (prefers-color-scheme: dark)` + `.dark` class (`localStorage` persisted); inverted contrast pairings (light bg pairs with dark text; dark bg pairs with light text)
- shape: spacing `4,8,10,12,16,22,24,30,32,40,48,56,72,88,112,120`; `--spacing-gap`; radius: `--radius-sm/md/lg`, cards 16px, buttons 12px (Aqua conversion 16px), links 4px, pills/images 1000px; shadows: `--shadow-sm/md`, subtle inset, subtle-2 inset; Cloud Product Card `0 0 0 1px rgba(0,0,0,.08), 0 .602px 2.288px -1.25px rgba(0,0,0,.18), 0 2.289px 8.696px -2.5px rgba(0,0,0,.16), 0 10px 38px -3.75px rgba(0,0,0,.06)`; Graphite Product Card `0 .602px 2.529px -1.25px rgba(0,0,0,.18), 0 2.289px 9.612px -2.5px rgba(0,0,0,.16), 0 10px 42px -3.75px rgba(0,0,0,.06)`; White Technical Card `0 2.767px 2.214px rgba(0,0,0,.02), 0 6.65px 5.32px rgba(0,0,0,.03)`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: `Inter`; `Neo Grotesk` (substitutes `Arial Narrow`, `Helvetica Neue`); `Chivo Mono`; `Kode Mono`
- scale: `--text-nav`: Inter 500 14px/1; `--text-body`: Inter 500 14px/1.4 -0.098px; `--text-body-compact`: Inter 500 14px/1.14 -0.14px; `--text-button-label`: Inter 500 14px/1 -0.14px; `--text-technical-label`: Chivo Mono 400 14px/1.5; `--text-feature-heading`: Neo Grotesk 500 32px/1.2 -0.96px; `--text-testimonial`: Inter 500 32px/1.3 (41.6px) -1.28px; `--text-display-section`: Neo Grotesk 400 56px/1 -2.24px; `--text-display-section-inverse`: Neo Grotesk 500 56px/1 -2.24px; `--text-display-hero`: Neo Grotesk 400 80px/0.8 (64px) -3.2px
- icons: Google Material Symbols only; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Graphite Header Button (`#27272a` fill, white 14px Inter 500, 12px radius, 8px 16px pad, inset `0 0 0 2px rgba(255,255,255,.13)`); Aqua Conversion Button (`#94faf0` fill, `#18181b` 14px Inter 500, 16px radius, 12px 16px 12px 22px pad, 8px gap to arrow icon); Volt Lime developer buttons (`#bff660`)
- card: 16px radius; Cloud Product Card (`#f4f4f5`, 0px outer pad, edge-to-edge visuals, Cloud elevation); Graphite Code Card (`#27272a`, 16px radius, 14px/21px Chivo/Kode Mono, white core syntax with colored accents only inside code content, Graphite elevation); White Technical Card elevation
- other: Lime Announcement Strip (`#d4f796`, 0px radius, 8px 16px pad, 14px/21px Inter 500 `#18181b` at 80% opacity, centered single line); Signal Sweep used only as rare connector accent

## SECTIONS
- header: Public Navigation Bar (`#ffffff`), 14px Inter 500 labels (`#71717a`), 16px utility control gaps, 24px group gaps, `#18181b` logo/icons, 4px focus rounding, 1px `#d4d4d8` bottom separator, Graphite Header Button
- hero: two-column; Left: Neo Grotesk 80px/64px weight 400 -3.2px track `#18181b` headline, 14px Inter `#71717a` supporting copy, 3-item capability row (16px gaps, 12px dark square icon tile, 14px Inter 500 `#18181b`, 8px icon-to-label gap), Aqua Conversion Button; Right: layered payment diagram (overlapping `#ffffff`/`#f4f4f5` 16px-radius sheets, `#d4d4d8` outlines, `#27272a` central tile, `#94faf0`/`#bff660` tiny accents)
- features: 3 cards using Cloud Product Card (edge-to-edge visuals, 0px outer pad) or Graphite Code Card
- how_it_works: 3 numbered steps with icons, concise copy, Chivo Mono technical labels
- testimonials: Inverse Testimonial Panel (`#18181b` band, white 56px Neo Grotesk heading, 32px/41.6px Inter 500 quote at `rgba(255,255,255,.5)`, `#27272a` 16px-radius cards)
- pricing: 3 tiers with tier name, price, feature list, CTA (Aqua for recommended, Graphite/Translucent for others)
- faq: accessible keyboard-operable accordion
- cta: large headline + Aqua Conversion Button
- footer: secondary links, logo, copyright
- extra: Lime Announcement Strip positioned above navigation bar

## DO / DONT
- do: use `#fefefe` for near-white surfaces where pure white is avoidable; restrict colored syntax accents to Graphite Code Card code blocks; stop and ask before inserting HTML if a requested change requires new markup
- dont: use "Basis Theory", its logo, trademarks, or product names; use Signal Sweep as a broad fill; use inline SVGs or local icon files
