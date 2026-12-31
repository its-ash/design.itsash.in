# THEME: Art Hoe
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2015-present art-student creative-expression subculture; Van Gogh/sunflower motifs, paint splatter, warm earthy paper tones + sunflower/terracotta accents, journals, film photos, collage, hand-kept sketchbook feel
- brand: `"Sunhouse Studio"` (or equivalent on-theme English name), art-journaling & collage-making web studio; warm, first-person, art-student English copy

## TOKENS
- light: `:root` (`color-scheme: light`); `--color-bg: #f5ead9`; `--color-surface: #fdf3e0`; `--color-surface-strong: #f7e2c3`; `--color-border: #3a2b1e`; `--color-text: #3a2b1e`; `--color-text-muted: #6b5847`; `--color-primary: #c1440e`; `--color-accent: #d4a017`; `--color-olive: #6b7a3f`; `--color-clay: #b5651d`; `--color-success: var(--color-olive)`; `--color-error: #b3261e`; `--color-border-success: var(--color-success)`; `--color-border-error: var(--color-error)`; `--color-focus: var(--color-olive)`; `--color-on-primary: #fff8ec`; `--color-on-accent: #3a2b1e`; never `#ffffff` (use `#fefefe` or `--color-surface`)
- dark: `.dark` on `<html>`/`<body>` + `@media (prefers-color-scheme: dark)` fallback (`color-scheme: dark`; `localStorage` key `art-hoe-theme` in `script.js`); `--color-bg: #241c13`; `--color-surface: #2e2419`; `--color-surface-strong: #3b2e1e`; `--color-border: #ead9bd`; `--color-text: #f2e8d5`; `--color-text-muted: #c9b294`; `--color-primary: #e8661f`; `--color-accent: #e6b52a`; `--color-olive: #a8ba6f`; `--color-clay: #d98f57`; `--color-error: #f28b82`; `--color-on-primary: #2b1f14`; `--color-on-accent: #2b1f14`
- shape: `--radius-sm: 6px; --radius-md: 12px; --radius-lg: 18px; --radius-pill: 999px`; light shadows `--shadow-sm: 0 2px 6px rgba(58,43,30,0.14); --shadow-md: 0 8px 20px rgba(58,43,30,0.18); --shadow-lg: 0 16px 36px rgba(58,43,30,0.22)`; dark shadows `0 2px 6px rgba(0,0,0,0.45)` / `0 8px 20px rgba(0,0,0,0.5)` / `0 16px 36px rgba(0,0,0,0.55)`; `--splatter` 4-stop `radial-gradient` dot cluster (`12% 20%` primary `6px`, `78% 15%` accent `4px`, `88% 70%` olive `5px`, `25% 85%` clay `3px`); `--tilt-card: rotate(-1.2deg); --tilt-card-alt: rotate(1.4deg); --tilt-badge: rotate(2deg)`; `--space-1`..`--space-24` (4-96px), `--spacing-gap: clamp(1rem, 2.5vw, 1.5rem)`; `--z-dropdown: 100; --z-modal: 1000; --z-toast: 1100`
- motion: `--ease-standard: cubic-bezier(0.33, 1, 0.68, 1); --transition-fast: 150ms; --transition-normal: 250ms`; optional IntersectionObserver scroll-reveal gated by reduced motion

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Nunito Sans` (`--font-sans`, fallback `'Avenir Next', system-ui, sans-serif`), `Playfair Display` (`--font-display`, fallback `'Cormorant Garamond', Georgia, serif`), `Courier Prime` (`--font-mono`, fallback `ui-monospace, monospace`), `Caveat` (`--font-hand: 'Caveat', var(--font-display), cursive`)
- scale: `--text-xs`..`--text-5xl` (`0.75rem`..`4rem`); H1 `clamp(2.25rem, 6vw, 4rem)`
- icons: Google Material Symbols Rounded (`light_mode`/`dark_mode`, `menu`, `local_florist`, `menu_book`, `palette`, `diversity_3`, `photo_camera`, `brush`, `push_pin`, `star`, `check`, `expand_more`, `error`, `alternate_email`, `mail`, `close`); decorative art from CSS gradients & Material Symbols only (`https://picsum.photos` permitted only for polaroid film-photo slots with warm sepia/duotone CSS filter + `loading="lazy"`)

## COMPONENT OVERRIDES
- btn: `600 var(--text-base)/1 var(--font-sans)`, `--radius-pill`, `padding: var(--space-3) var(--space-6)`, `--color-surface-strong` + `2px solid var(--color-border)` + `--shadow-sm`, min 44x44px; `.btn--primary` (`--color-primary` / `--color-on-primary`), `.btn--ghost`, `.btn--danger`, `.btn--success`, `.btn--error`; hover `translateY(-2px)` + `--shadow-md`; `:focus-visible` 3px `--color-focus` offset 3px; `:active` `scale(0.97)`
- card: `--color-surface`, `background-image: var(--splatter)`, `border: 2px solid var(--color-border)`, `--radius-lg`, `--shadow-md`, alternating `--tilt-card`/`--tilt-card-alt`; interactive hover `translateY(-4px)` with tilt + `--shadow-lg`; `:focus-within` border `--color-primary` + shadow; `.card--skeleton` gradient shimmer
- other: `.nav` (`background: var(--color-surface); background-image: var(--splatter); border-bottom: 2px solid var(--color-border); box-shadow: var(--shadow-sm); padding: var(--space-3) var(--space-6)`); `.input` (`border-radius: var(--radius-md); border: 2px solid var(--color-border)`, focus `border-color: var(--color-primary); box-shadow: 0 0 0 3px color-mix(in srgb, var(--color-primary) 25%, transparent)`); `.badge` (`--color-accent`, `--color-on-accent`, `2px solid var(--color-border)`, `--radius-pill`, `transform: var(--tilt-badge)`); pure custom BEM CSS (no Tailwind)

## SECTIONS
- header: sticky `--z-dropdown` `.nav` with splatter, Playfair wordmark, links, theme toggle, `"Start sketching"` CTA; mobile `menu` panel at `--z-dropdown`
- hero: tilted `.badge` kicker, Playfair H1 (`"Keep a sketchbook, not a feed."`), Nunito `--color-text-muted` subcopy, `.btn--primary` `"Start your first spread"` + `.btn--ghost` `"See how it works"`; clipped `aria-hidden` decorative layer with splatter clusters, CSS-gradient sunflower or oversized tinted `local_florist`, and 2-3 tilted cream polaroid frames (sepia picsum, Caveat captions, CSS tape strips)
- features: 3 `.card`s with tilted icon medallions (`menu_book`, `palette`, `diversity_3`), Playfair titles, alternating tilts
- how_it_works: 3 steps with Courier Prime numerals inside tilted `.badge` circles + dashed CSS connector line (`1) Snap & tape`, `2) Scribble & layer`, `3) Pin & share`)
- testimonials: 3 polaroid `.card`s with sepia photo/gradient slot, Caveat quote caption, Nunito name + role, Material `star` row + text, alternating tilts
- pricing: 3 `.card`s; middle highlighted (`--color-primary` border, slight scale, tilted `.badge` `"Most loved"`, `.btn--primary`, first on mobile); `check` feature items + Courier fine print (`"Cancel any time - no ripped pages."`)
- faq: 5 accordion Q&As (`expand_more` rotation, CSS grid-rows `0fr->1fr`, 1 open at a time)
- cta: full-width splatter panel, Playfair H2 (`"Your next spread is waiting."`), `.input-group` -> ~1.2s loading -> `.btn--success` (`"You're on the list - a little sunflower is on its way."`), Courier privacy microcopy
- footer: brand blurb + Caveat tagline, 3 columns (Product, Community, Resources), social Material Symbols (`alternate_email`, `photo_camera`, `mail`), Courier copyright

## DO / DONT
- do: repeat `--splatter` system-wide (nav, cards, badges, polaroids, final CTA) and clip tilted decorative layers via `overflow: hidden`; persist theme in `script.js` only
- dont: use `#ffffff`, Tailwind, inline scripts, inline SVGs, or decorative images outside the sepia polaroid picsum slots
