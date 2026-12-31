# THEME: MotherDuck
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: neo-brutalist, technical-playful; warm cream canvas with monospace terminal-readout typography subverted by hand-drawn duck mascots, clouds, and crayon-bright rainbow outlines; hard `2px` corners, zero-blur offset shadows; sky-blue carries primary actions while yellow/orange belong to illustration and marquee.
- brand: fictional data-infrastructure brand, product name, and English copy throughout; never use "MotherDuck", its logo, trademarks, or product names; consistent BEM or fixed utility class naming.

## TOKENS
- light: `--color-cream-paper:#f4efea` (canvas; use `#fefefe` for near-white, never pure white page bg); `--color-frost-white:#ffffff` (card/nav/input); `--color-chalk-gray:#f8f8f7` (secondary surface); `--color-ice-wash:#ebf9ff` (soft blue hover wash); `--color-notebook-pale:#f9fbe7` (yellow-green tint); `--color-charcoal-ink:#383838` (text, borders, shadow color; never pure black); `--color-pencil-gray:#a1a1a1` (muted helper text, disabled outlines); `--color-graphite:#818181` (tertiary borders/dividers); `--color-soft-silver:#c0c0c0` (icon strokes, low-contrast accents); `--color-sky-crayon:#6fc2ff` (sole filled-action color); `--color-canary-banner:#ffde00` (marquee/highlight); `--color-duck-bill-orange:#ff9538` (illustration only, never UI control fill); `--color-wet-cement:#54b4de` (illustration stroke); `--color-peach-blush:#fdedda` (illustrated section bgs only); rainbow outline palette: `--color-coral-sketch:#f38e84`, `--color-peach-sketch:#f5b161`, `--color-mint-sketch:#38c1b0`, `--color-lilac-sketch:#b291de`, `--color-lime-sketch:#b3c419`, `--color-periwinkle-sketch:#7597ee`, `--color-slate-sketch:#84a6bc`, `--color-marigold-sketch:#e1c427`.
- dark: full dark mode via `@media (prefers-color-scheme: dark)` and `.dark` persisted in `localStorage`; switch surface/text pairings seamlessly.
- shape: `--radius-sm:2px` (all radii `2px`, non-negotiable); `--shadow-subtle:rgb(56, 56, 56) -6px 6px 0px 0px` (hard offset, zero blur); `--spacing-gap:8px`, `--spacing-section:80px`, `--spacing-card-pad:40px`; max-width `1200px` centered, section gaps `64-80px`; `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast:150ms`, `--transition-normal:250ms`, `--ease-standard:ease`.

## TYPOGRAPHY & ICONS
- fonts: `--font-aeonik-mono` (`--font-base`: JetBrains Mono, IBM Plex Mono, or Space Mono; weights `300, 400, 500, 600`); `--font-inter` (Inter `300, 400, 600, 700`). Global letter-spacing `0.0200em`; line-heights `1.00, 1.20, 1.30, 1.40, 1.60`.
- scale: `--text-caption:11px`, `--text-body:14px`, `--text-body-lg:16px`, `--text-subheading:18px`, `--text-heading-sm:24px`, `--text-heading:32px`, `--text-heading-lg:40px`, `--text-display:56px`.
- icons: Google Material Symbols/Icons only (no inline SVGs or local icon files); CSS shapes/borders for decorative line art.

## COMPONENT OVERRIDES
- btn: primary filled (`#6fc2ff` fill, `#383838` `1.5-2px` border, `#383838` Aeonik Mono `500` `14px`, `2px` radius, `10px 24px` pad, hard offset shadow; hover shifts `+6px` right and `+6px` down to press into shadow; active returns to rest); secondary outlined (white/transparent fill, `#383838` `2px` border, same text/pad/shadow); rainbow outline (white fill, `#383838` text, `2px` radius, `2px` border cycling coral/peach/mint/lilac/lime/periwinkle/slate/marigold, same shadow); nav Start Free (`#6fc2ff` fill, `#383838` `1.5px` border, white Aeonik Mono `600` `12px` uppercase, `2px` radius, `8px 16px` pad, no shadow).
- card: `2px` radius, `#ffffff` fill, `#383838` `1.5-2px` border; elevated cards carry hard offset shadow.
- other: input (`#ffffff` fill, `#383838` `1.5-2px` border, `2px` radius, `10-12px` px; focus thickens border or shifts `#6fc2ff` with no glow; `#a1a1a1` placeholder Aeonik Mono `400` `14px`; square-cornered `#6fc2ff` submit button attached right); yellow status badge (`#ffde00` fill, `#383838` `1px` border, `2px` radius, Aeonik Mono `600` `11-12px` uppercase `#383838`, `4px 8px` pad).

## SECTIONS
- header: flat non-sticky top bar, `#ffffff` fill, full-width, `1px` `#383838` bottom border; left orange duck + `16px` Aeonik Mono `600` wordmark; center `12px` `500` links (PRODUCT, COMMUNITY, COMPANY with chevron-down carets, PRICING, DOCS, CONTACT US; `2px` radius hover); right LOG IN ghost + START FREE `#6fc2ff` button.
- hero: `#f4efea` canvas; centered `56px` Aeonik Mono `300` uppercase `#383838` headline (`0.0200em` tracking); `18px` `400` `#383838` centered subtext (`max-width ~600px`); primary + secondary button row; `#383838` monochrome logo strip below.
- features: 3 cards in flex row (wrap mobile); `#ffffff`, `#383838` border, `2px` radius, hard offset shadow, `40px` pad; `#6fc2ff` Material Symbol icon, `18px` Aeonik Mono `600` heading, `14px` `400` body.
- how_it_works: 3 numbered steps; `40px` Aeonik Mono `300` `#a1a1a1` numeral, `18px` `600` title, `14px` `400` description, connected by dashed `#383838` line or arrow.
- testimonials: canary-yellow `#ffde00` quote card (`#383838` `2px` border, `2px` radius, `32-40px` pad, hard offset shadow, large open-quote glyph, `18-20px` `400` quote, underlined `500` READ MORE link + external-link icon, speaker headshot overlapping bottom-left with white name-label card) + community tweet grid (`#ffffff`, `1.5-2px` `#383838` border, `2px` radius, `24-32px` pad, no shadow, circular avatar + `14px` `600` name + `12px` `400` `#a1a1a1` handle + `#6fc2ff` platform icon + `14px` `400` body).
- pricing: 3 tiers; middle highlighted with `#6fc2ff` border or `#ffde00` fill; name, price, feature list, CTA (distribute rainbow-outline buttons across tiers).
- faq: accordion (`16px` Aeonik Mono `600` question, `14px` `400` answer, Material Symbol toggle icon, CSS transitions).
- cta: `#f4efea` canvas, centered `40px` Aeonik Mono `300` headline, subtext, single `#6fc2ff` primary button with hard shadow.
- footer: `#ffffff` or `#f4efea`, `1px` `#383838` top border, `48-64px` vertical pad; multi-col link grid (`14px` `600` headers, `14px` `400` links); bottom logo + `12px` `#a1a1a1` copyright + duck mascot in corner.
- extra: product screenshot frame (`#ffffff`, `1.5-2px` `#383838` border, `2px` radius, hard offset shadow, dark-mode UI mock, flanked on `#f4efea` by CSS-drawn wobbly line-art clouds/triangles/ducks in `#54b4de`/`#383838` strokes + `#ff9538` fills bleeding past edges); full-bleed `#ffde00` marquee banner (`12px` vertical pad, scrolling `18-20px` Aeonik Mono `600` `#383838` uppercase text with separator gaps, no border/shadow); alternating rhythm (cream hero -> cream showcase -> yellow marquee -> white/cream 2-col text+UI splits or 3-4-col grids -> yellow testimonial -> cream community grid).

## DO / DONT
- do: enforce `2px` radius everywhere; use hard `rgb(56,56,56) -6px 6px 0 0` offset shadows; approximate hand-drawn wobbly line art with CSS shapes/borders; allow photography only for testimonial executive headshots.
- dont: never use pure black `#000000` or pure white page bg; never use `#ff9538` on UI controls; never use inline SVGs, stock photos, or gradient blobs; never make header sticky; never use "MotherDuck" or its trademarks.
