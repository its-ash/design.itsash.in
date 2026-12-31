# THEME: Papercut / Paper Collage
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: tactile, hand-crafted storybook papercut and layered paper collage; warm pastel paper stock with torn edges, fold creases, and offset paper shadows
- brand: fictional craft/storybook English copy (e.g. "Cut, fold, create"); no lorem ipsum

## TOKENS
- light: `:root` default; `--color-bg` (`--bg-primary`): `#fbf3e7`; `--color-surface` (`--bg-secondary`): `#fff9f0`; `--color-surface-strong`: `#ffe8cc`; `--color-border` (`--border-default`): `#e3c9a3`; `--color-text` (`--text-primary`): `#3b2c22`; `--color-text-muted` (`--text-secondary`): `#6b5847`; `--color-primary` (`--primary`): `#e8623d`; `--color-accent` (`--secondary`): `#4f9c8e`; `--color-torn-shadow`: `rgba(59, 44, 34, 0.18)`; `--color-success` (`--text-success`): `#4f9c8e`; `--color-error` (`--text-error`): `#c0392b`; never `#ffffff` (use `#fefefe` / `#fff9f0` for near-white)
- dark: `.dark` class + `@media (prefers-color-scheme: dark)` fallback; deep warm brown `#241a13` bg, `#2f2219` surface, `#3b2c22` surface-strong, `#f5e9d8` text, `#c4b09a` muted; keep `#e8623d` primary & `#4f9c8e` accent (lighten if needed for AA contrast); reduce `--color-torn-shadow` alpha for dark
- shape: `--radius-sm: 4px`; `--radius-md: 8px`; `--radius-lg: 14px`; `--radius-pill: 999px`; `--shadow-sm: 2px 3px 0 rgba(59,44,34,0.12), 0 2px 6px rgba(59,44,34,0.1)`; `--shadow-md: 4px 6px 0 rgba(59,44,34,0.14), 0 6px 14px rgba(59,44,34,0.12)`; `--shadow-lg: 6px 10px 0 rgba(59,44,34,0.16), 0 12px 28px rgba(59,44,34,0.14)`; `--spacing-gap: 16px`; `--z-dropdown: 10`; `--z-modal: 100`; `--z-toast: 1000`; `--torn-edge-clip: polygon(0% 2%, 3% 0%, 8% 3%, 14% 0%, 20% 2%, 27% 0%, 34% 3%, 41% 0%, 48% 2%, 55% 0%, 62% 3%, 69% 0%, 76% 2%, 83% 0%, 90% 3%, 97% 0%, 100% 2%, 100% 98%, 96% 100%, 90% 98%, 83% 100%, 76% 98%, 69% 100%, 62% 98%, 55% 100%, 48% 98%, 41% 100%, 34% 98%, 27% 100%, 20% 98%, 14% 100%, 8% 98%, 3% 100%, 0% 98%)`; `--fold-line: linear-gradient(90deg, transparent 0%, rgba(59,44,34,0.08) 50%, transparent 100%)`
- motion: `--transition-fast: 0.15s`; `--transition-normal: 0.25s`; `--ease-standard: cubic-bezier(0.34, 1.56, 0.64, 1)`; button hover lift + tilt `translateY(-2px) rotate(-1deg)`; decorative rotations `<= 2deg` (never rotate text blocks); disable all transforms/transitions under `prefers-reduced-motion: reduce`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`: `--font-display: 'Caveat', 'Comic Neue', cursive` (headings, testimonial attributions); `--font-sans: 'Quicksand', 'Comic Neue', system-ui, sans-serif` (base)
- scale: fluid type via `--text-*` scale
- icons: Google Material Symbols only; inline SVGs and local icon files forbidden

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--danger` (distinct in both themes); hover `translateY(-2px) rotate(-1deg)` + `--shadow-md`; focus-visible `outline: 2px solid var(--color-primary); outline-offset: 2px`; active `scale(0.97)`
- card: `.card` with `--color-surface`, `clip-path: var(--torn-edge-clip)`, `--shadow-md`; simulate depth clipped by `clip-path` via offset `::before` pseudo-element using `--color-torn-shadow`; interactive hover `translateY(-2px)` + `--shadow-lg`; BEM modifiers e.g. `.card--pricing`, `.card--featured` (`--color-surface-strong`, `--shadow-lg`, `.badge` "Most Popular")
- other: `.nav` with torn-edge clip; `.input` inside flex column with label + `.input` + `aria-live="polite"` error container (valid uses `--color-accent` border + check icon, invalid uses `--color-error` border + error icon + text); `.badge` rotation `<= 2deg`; `--fold-line` dividers

## SECTIONS
- header: `.nav` with torn-edge clip, theme toggle (`aria-pressed`, `aria-label`)
- hero: torn-edge clipped hero panel, Caveat display headline, primary CTA
- features: 3 torn-edge `.card`s in flex row (stack on mobile)
- how_it_works: 3 steps with slightly rotated `.step__number` elements (`<= 2deg`), fold-line accents
- testimonials: quote cards with torn edges, Caveat attribution, Material Icon avatar inside a paper circle
- pricing: 3 tier `.card--pricing` cards; featured tier uses `.card--featured` (`--color-surface-strong`, `--shadow-lg`, "Most Popular" `.badge`)
- faq: small paper-card `<details>/<summary>` (or `aria-expanded` button + region) with rotating Material chevron and smooth CSS open/close
- cta: email capture using `.input` states (empty, focused, filled, valid, invalid, disabled) + feedback
- footer: secondary links in responsive flex layout

## DO / DONT
- do: define both `--color-*` tokens and canonical mappings (`--bg-primary`, `--primary`, etc.); simulate shadows behind `clip-path: var(--torn-edge-clip)` via `::before` with `--color-torn-shadow`; keep decorative rotations `<= 2deg`
- dont: use `#ffffff`, inline SVGs, local icon files, or rotated text blocks
