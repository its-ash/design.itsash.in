# THEME: Pre-Raphaelite (1848-1880s)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Pre-Raphaelite Brotherhood romanticism (Rossetti *Proserpine*/*Beata Beatrix*, Millais *Ophelia*, Burne-Jones *The Golden Stairs*); saturated glazed jewel tones (emerald, crimson, gold); specific asymmetric botanical framing (vines, hair, drapery); medieval-romantic illuminated panels, never SaaS templates
- brand: original English copy in illuminated, romantic, painterly voice; real headings, labels, plausible attributions, concrete pricing

## TOKENS
- dark: default & `.dark` / `prefers-color-scheme: dark`; `--color-bg`/`--bg-primary: #1a0f14`; `--color-surface`/`--bg-secondary: #2a151c`; `--color-surface-2`/`--border-default: #3d1f28`; `--color-text`/`--text-primary: #f3e6d8`; `--color-text-muted`/`--text-secondary: #cbb8a8`; `--color-primary`/`--primary: #8c1f3f`; `--color-accent`/`--secondary: #1f6b4a`; `--color-gold: #c9a227`; `--gold-ink: #c9a227`; `--color-ivory: #fff6e8`; preserve `--gold-glaze`, `--vine-border`, `--bg-image`
- light: parchment/ivory bgs derived from `--color-ivory: #fff6e8` (near-white `#fefefe`, never `#ffffff`); dark ink (`#1a0f14`, `#2a151c`); retain crimson/emerald/gold; darken `--gold-ink` (approx `#8a6d1a`) for contrast on light surfaces
- semantics: derive `--text-success`/`--border-success` from emerald family and `--text-error`/`--border-error` from crimson distinct from `--primary` (readable in both modes)
- shape: preserve spec radius, blur, `--space-*`, `--shadow-glaze`, `--shadow-gilt`; extend `--spacing-gap`, `--shadow-sm`/`--shadow-md` (aliased/complemented to `--shadow-glaze`/`--shadow-gilt`), `--z-dropdown`, `--z-modal`, `--z-toast`; organic pseudo-element `border-radius` shapes
- motion: preserve `--ease-*` tokens + `--transition-fast`, `--transition-normal`; staggered scroll-reveal on features (disable reveals, shimmer, spinner, accordion, modal under `prefers-reduced-motion`)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` `EB Garamond` (`--font-base`, alias `--font-sans`) & `Cormorant Garamond` (`--font-display`)
- scale: fluid `clamp()` via `--text-*` scale up to `--text-5xl` on hero H1
- icons: Google Material Symbols only; florals `local_florist`, `filter_vintage`, `eco`, `grass`, `spa`, `forest`; `format_quote` for quotes; check & chevron glyphs

## COMPONENT OVERRIDES
- btn: `.btn--primary` crimson with gilt shadow lift on hover; ghost/secondary variant; `.btn--danger` distinct in both modes; `.btn--loading` CSS spinner or rotating Material Symbol
- card: `.card` with `--gold-glaze` surface and `::before` `--vine-border`; `:focus-within` gold border highlight
- other: custom CSS framework (`@layer`/`@apply` mapped to tokens if Tailwind used); BEM (`block__element--modifier`); `.input` gold focus ring; `.badge` for featured pricing tier; CSS-crafted layered gradients (`--gold-glaze`, `--vine-border`) & pseudo-elements for botanical ornaments

## SECTIONS
- header: sticky `.nav` with gold bottom border; wraps/stacks on mobile; theme toggle (`aria-pressed`, `aria-label`, `localStorage`)
- hero: Cormorant Garamond fluid headline (up to `--text-5xl`), muted subcopy, primary + secondary CTAs; specific asymmetric botanical framing via CSS pseudo-element vines/florals at frame edges; `--gold-glaze` wash
- features: 3 equal-height `.card`s; Material Symbol icon, title, copy; hover elevation; staggered scroll-reveal
- how_it_works: 3 numbered steps connected by organic CSS-gradient vine linework; gold step numerals
- testimonials: 3 quote cards; italic serif quotes; gold `format_quote` Material Symbol ornament; muted attributions
- pricing: 3 tiers; middle tier highlighted with `--shadow-gilt`, gold border, `.badge`; price, Material Symbol check feature list, CTA
- faq: `<details>`/`<summary>` or ARIA accordion with rotating Material Symbol chevron
- cta: full-width crimson/gold glazed panel; headline; email `.input` + button with inline `aria-live` feedback
- footer: secondary link columns in muted text, Material Symbol social links, copyright line, gold hairline top border

## DO / DONT
- do: enforce light/dark contrast pairing with darkened `--gold-ink` in light mode; craft all botanicals via CSS gradients, pseudo-elements, and Material Symbols florals
- dont: use `#ffffff` backgrounds; use raster images, raw inline SVGs, local icon files, or emoji as icons; use flat repeating/tiled botanical patterns
