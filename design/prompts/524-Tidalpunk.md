# THEME: Tidalpunk
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Tidalpunk (oceanpunk / retrofuturism, 2019-present); wave & tidal energy, kelp, coral, blues & teals, salvaged materials; hopeful, aquatic, resourceful, sustainable seafaring future
- brand: original English ocean-tech copy (tidal turbines, kelp forests, coral restoration, salvaged hulls, grid parity, seafaring cooperatives); both light ("Sunlit Shallows") and dark ("Deep Current") themes required (`localStorage` key `tidalpunk-theme`, fallback `prefers-color-scheme`)

## TOKENS
- light: `:root` ("Sunlit Shallows"); `--bg-primary: #e8f6f3`; `--bg-secondary: #d7ece7`; `--bg-tertiary: #bfdcd5`; `--primary: #0b6e60`; `--on-primary: #fefefe` (never `#ffffff`); `--secondary: #2f6b3a`; `--accent: #8a6420` (darkened gold for text/borders; `#d9a441` allowed only as fill with dark text); `--text-primary: #0a3d3f`; `--text-secondary: #456d67`; `--text-success: #256b43`; `--text-error: #b3402e`; `--border-default: #7fb5ad`; `--border-success: #2e7d4f`; `--border-error: #b3402e`; shadows `rgba(10,61,63,.10/.14/.18)`
- dark: `.dark` on `<html>` ("Deep Current"); `--bg-primary: #0a3d3f`; `--bg-secondary: #0f4d4f`; `--bg-tertiary: #145e60`; `--primary: #22b8a3`; `--on-primary: #04211f`; `--secondary: #3f7d4a` (kelp); `--accent: #d9a441` (driftwood gold); `--text-primary: #e8f6f3`; `--text-secondary: #a9d6cf`; `--text-success: #8fe3b0`; `--text-error: #ff8a7a` (coral); `--border-default: #2f8b83`; `--border-success: #4fae7a`; `--border-error: #ff8a7a`; shadows `0 2px 8px / 0 8px 20px / 0 16px 40px rgba(0,0,0,.25/.30/.35)`
- shape: `--radius-sm: 8px`; `--radius-md: 14px`; `--radius-lg: 22px`; `--radius-pill: 999px`; `--shadow-sm`, `--shadow-md`, `--shadow-lg`; `--spacing-gap: 16px` + `--space-1`..`--space-24`; signature motif tokens `--wave-crest` (repeating scalloped radial-gradient arc pattern in teal) and `--kelp-fade: linear-gradient(180deg, var(--bg-secondary), var(--bg-primary))`
- motion: `--transition-fast: 150ms`; `--transition-normal: 250ms`; `--ease-standard: cubic-bezier(0.2,0,0,1)`; `--z-dropdown: 1000`; `--z-modal: 1100`; `--z-toast: 1200`; optional slow ambient wave animation disabled under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` (`preconnect`); `--font-base` and `--font-display` bound to `'Space Grotesk'` (400-700) with `'Inter'` and `system-ui` fallbacks
- scale: `--text-xs`..`--text-5xl`; fluid `clamp()`; centered container max-width ~1140px
- icons: Google Material Symbols (Rounded); glyphs: `light_mode`, `dark_mode`, `waves`, `bolt`, `grass`, `recycling`, `sailing`, `anchor`, `person`, `star`, `check`, `expand_more`; no inline SVGs, local files, or emoji-as-icons

## COMPONENT OVERRIDES
- btn: `--radius-pill`, weight 600; `.btn--primary` (teal fill + `--on-primary`); `.btn--accent` (gold fill + dark text); `.btn--ghost` (transparent + `--border-default`); `.btn--danger` (coral, distinct in both themes); hover `translateY(-1px)` + `--shadow-md`; focus `2px solid var(--accent)` outline with `2px` offset; active `scale(0.97)`; loading `aria-busy="true"` + CSS border/conic spinner or pulsing Material icon
- card: `--bg-secondary`, `1px solid var(--border-default)`, `--radius-lg`, `--shadow-md`, `--wave-crest` via `::before` top edge; hover `translateY(-2px)` + `--shadow-lg`; focus-within border shifts to `--primary`; `.card--skeleton` shimmer + empty-state pattern defined in CSS
- other: Tailwind CSS + `@layer components`/`@apply` mapped to tokens; BEM naming; input focus ring `0 0 0 3px rgba(34,184,163,0.28)`; every raised surface (header bottom, card tops, CTA band edges, footer top) carries CSS-only `--wave-crest` scallop via `::before`/`::after`; no modal unless needed

## SECTIONS
- header: sticky flex row; `waves` icon + wordmark, links (Features, How It Works, Testimonials, Pricing, FAQ), `light_mode`/`dark_mode` toggle, primary CTA; `--wave-crest` bottom edge via `::after`; mobile disclosure menu (`--z-dropdown`) or wrapped links
- hero: kelp `.badge` eyebrow; `h1` in `--font-display` with teal-to-gold gradient text (`background-clip: text`); subheadline; `.btn--primary` ("Join the Tide") + `.btn--ghost` ("See How It Works"); 3-chip flex stats row (deployed capacity, uptime, emissions avoided); CSS-only wave scene with layered `--kelp-fade` gradients and `--wave-crest` bands (no images)
- features: 3-col -> 1-col; Material icon in circular token chip (`bolt` tidal energy, `grass` kelp farming, `recycling` salvaged materials), `h3`, 2-3 sentences
- how_it_works: 3 steps; numbered pill badges `01`/`02`/`03` joined by CSS wave/line motif, icon, `h3`, short copy
- testimonials: 3 non-interactive cards; circular Material icon avatar (`sailing`, `anchor`, `person`), `star` rating, quote, name, role (no fake links, no images)
- pricing: 3 equal-height tiers (`align-items: stretch`): Drift, Current, Tidal; name, price + period, `check` feature list, CTA (middle `.btn--primary`, others `.btn--ghost`); middle card has gold "Most Popular" `.badge`, accent border, elevated shadow
- faq: 5-6 native `<details>`/`<summary>` items; flex summary with `expand_more` rotating 180deg when open; card-like panel
- cta: full-bleed `--kelp-fade` band with `--wave-crest` top/bottom edges; headline, supporting line, newsletter `.input-group` (loading -> success via `setTimeout` + `aria-live`), secondary anchor CTA
- footer: `--wave-crest` top edge; brand + tagline, 3 `<nav>` link groups (Product, Company, Resources), Material-icon social buttons (44px), copyright in `--text-secondary`

## DO / DONT
- do: apply CSS-only `--wave-crest` scallops on all raised surfaces; validate >= 4.5:1 body and >= 3:1 large/UI contrast in both themes; pair `#d9a441` fills with dark text only
- dont: use any image assets anywhere; use pure `#ffffff`; use `#d9a441` for text or borders on light backgrounds
