# THEME: Goblincore
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: chaotic nature, lovingly collected; moss-and-mud found-object aesthetic; whimsical English collector copy (mushrooms, moss, frogs, shiny trinkets, muddy greens)
- brand: unnamed Goblincore landing page; no lorem ipsum

## TOKENS
- light: `.light` + `@media (prefers-color-scheme: light)` remap tokens to muddy greens/browns (bg `#eae3c8`, surface `#d8cfae`, text `#33291a`) preserving contrast pairings
- dark: default `:root`; `--color-bg: #3a3222`; `--color-surface: #4a4128`; `--color-surface-strong: #574c2e`; `--color-border: #6b5c34`; `--color-text: #f1ead2`; `--color-text-muted: #c9bd97`; `--color-primary: #7c9a4a`; `--color-accent: #d4a72c`; `--color-moss: #556b2f`; `--text-success`, `--text-error`, `--border-success`, `--border-error`; dark bgs pair with `--color-text`/`--color-text-muted`; light fills (`#d4a72c`, `#7c9a4a`) pair with `#1c2410`/`#2c2205`
- shape: `--radius-sm: 6px`; `--radius-md: 40% 60% 55% 45% / 45% 40% 60% 55%`; `--radius-lg: 55% 45% 40% 60% / 50% 55% 45% 50%`; `--radius-pill: 999px`; `--mottle` multi-stop radial-gradient spot texture; `--shadow-sm`, `--shadow-md`, `--shadow-lg`; `--space-*`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--ease-standard: cubic-bezier(0.34, 1.4, 0.64, 1)`

## TYPOGRAPHY & ICONS
- fonts: `--font-sans: 'Atkinson Hyperlegible', 'Nunito', system-ui, sans-serif`; `--font-display: 'Fredericka the Great', 'Amatic SC', Georgia, serif`; `--font-mono`; load all 4 Google Fonts
- scale: `--text-*`; `--font-display` on all section headings
- icons: Google Material Symbols only (`mushroom`, `forest`, `frog`, `spa`, `auto_awesome`, nature/trinket glyphs); no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `--mottle` texture + irregular blob radii (`--radius-md`/`--radius-lg`); hover `rotate(-1deg) translateY(-1px)` + shadow; focus-visible `outline: 2px solid var(--color-accent)`; active `scale(0.97)`; `.btn--primary`, `.btn--danger`
- card: `.card` with `--mottle` surface + blob radius + `--shadow-md`; hover `translateY(-2px)` + shadow shift; `:focus-within` border highlight
- other: `.input` focus ring `0 0 0 3px rgba(212,167,44,0.28)` (newsletter signup in footer/CTA); `.badge`, `.nav`

## SECTIONS
- header: sticky `.nav` with `--mottle` surface + blob radius; logo + links + theme toggle + primary CTA
- hero: display headline, supporting copy, primary CTA + secondary button, `.badge` ("chaotic nature, lovingly collected"), mottled card or trinket cluster visual
- features: 3 `.card` items with blob radius, `--mottle` texture, Material Symbol icon, title, description
- how_it_works: 3 numbered step cards with accent badges connected by `--color-moss` (`#556b2f`) borders
- testimonials: 2-3 quote cards with avatar placeholders, `--color-text-muted`, whimsical collector voice
- pricing: 3 tier cards with feature list + `.btn--primary`; middle tier highlighted with `--color-primary` and "Most Hoarded" `.badge`
- faq: animated `<details>`/`<summary>` or ARIA accordion
- cta: full-width `--mottle` band, display headline, primary button (optional newsletter form)
- footer: secondary links row (column on mobile), muted text, small print (optional newsletter form)

## DO / DONT
- do: keep dark/earthy palette as default `:root` with `.light` + `prefers-color-scheme: light` remap; apply `--radius-md`/`--radius-lg` blob radii and `--mottle` texture to nav, cards, and buttons so nothing aligns tidily; pair `#d4a72c`/`#7c9a4a` fills with `#1c2410`/`#2c2205` text
- dont: use raw inline SVGs, local icon files, or lorem ipsum; replace irregular blob radii with tidy uniform corners
