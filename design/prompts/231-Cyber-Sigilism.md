# THEME: Cyber Sigilism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: chrome ink on near-black grounds; medieval-signature forms fused with cybernetic linework; distressed metal; dark fashion-graphic energy; spined/thorned linework, circular seals, tight ornamental density framed by generous dark space (`--space-24` section padding preserves the void); Era: 2020s-present; Category: Dark Tech & Cyber
- brand: one coherent fictional Dark Tech & Cyber product (e.g., encrypted creative workspace or cyber-defense tool) with consistent name, claims, and terminology in English; no lorem ipsum

## TOKENS
- dark: canonical theme in `:root`; `--primary: #d6d8e4`; `--secondary: #282832`; `--bg-primary: #0e0e12`; `--bg-secondary: #17171d`; `--text-primary: #ececf2`; `--text-secondary: #aaaab8`; `--accent: #b068ff`; `--chrome: #7d8495`; keep original `--color-*` aliases mapped to these; `--border-default: #7d8495` (chrome); `--text-success`, `--text-error`, `--border-success`, `--border-error`; fixed `--sigil-grid` overlay (`pointer-events: none`, opacity <= 0.2, must not reduce text contrast)
- light: "bone/graphite paper" under `[data-theme="light"]` and `@media (prefers-color-scheme: light)` (when no stored preference); `--bg-primary: #e8e8ee`; `--bg-secondary: #f2f2f6`; surfaces `#fefefe` (never `#ffffff`); ink `#101016`; muted `#55555f`; accent darkened to ~`#7c3fd6` for text/icons; `--sigil-grid` line colors swapped to dark ink tones; validate AA contrast (4.5:1 body, 3:1 large/UI borders) in both modes
- shape: `--radius-sm: 0`, `--radius-md: 2px`, `--radius-lg: 6px`, `--radius-pill: 999px`; `--shadow-metal`, `--shadow-sigil`, `--shadow-sm`, `--shadow-md`; keep `--space-*` scale (including `--space-24` section padding); `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast: ~0.18s`, `--transition-normal: ~0.3s`, `--ease-standard: cubic-bezier(.22,.61,.36,1)`; `prefers-reduced-motion: reduce` kill-switch for all animations, transitions, and smooth scrolling; `scroll-padding-top` compensating for sticky nav

## TYPOGRAPHY & ICONS
- fonts: Google Fonts overriding system Arial/Georgia/ui-monospace: `--font-display` engraved serif (`'Cinzel'` or `'Cormorant Garamond'`); `--font-sans` (`'Inter'` or `'Space Grotesk'`); `--font-mono` (`'JetBrains Mono'` or `'Space Mono'`)
- scale: display serif for headlines; mono uppercase with `letter-spacing: .12em` for eyebrows, badges, step numerals (`01 / 02 / 03`), and labels; sans for body copy
- icons: Google Material Symbols only; pure-CSS spined/thorned linework (1px chrome rules + pseudo-element thorn ticks + `clip-path` corner notches) and circular seals (`conic-gradient` rings + radial halos, `aria-hidden="true"`); zero inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: build on `.btn` (`min-height: 44px`); hover chrome/accent shift + `--shadow-sigil` glow + `translateY(-2px)`; focus `outline: 3px solid var(--accent); outline-offset: 3px`; loading rotating conic-gradient sigil ring; `.btn--primary` (bone/chrome fill, sigil glow), `.btn--ghost` (1px chrome outline), `.btn--danger`
- card: `--bg-secondary`, `1px solid var(--border-default)` chrome edge, `--shadow-metal`; hover `translateY(-2px)` + shadow shift toward `--shadow-sigil`; `:focus-within` highlights border in `--accent`; chrome shimmer skeleton; CSS Grid `repeat(auto-fit, minmax(220px, 1fr))` permitted for card/pricing/feature grids (all other containers Flexbox)
- other: extend primitives (`.wrap`, `.nav`, `.btn`, `.card`, `.row`, `.badge`, `.input`, `.grid`) with BEM; sticky nav & modal backdrops use `backdrop-filter: blur`; `.input` focus accent outline ring; FAQ `<button aria-expanded>` with rotating Material Symbol chevron + `max-height`/`opacity` transition (panels unfocusable when closed)

## SECTIONS
- header: sticky chrome-bordered surface with `backdrop-filter: blur`; text wordmark, anchor links to all sections, `dark_mode`/`light_mode` toggle, primary CTA
- hero: mono uppercase eyebrow badge (`0.12em` tracking), display serif headline, subcopy, primary + ghost CTA pair, pure-CSS circular seal ornament (`conic-gradient` ring + radial halo, `aria-hidden="true"`), optional mono stat row
- features: 3 cards; each with Material Symbol seated in a CSS seal ring, title, copy; grid stacks below ~620px
- how_it_works: 3 steps; mono numerals (`01`, `02`, `03`), pure-CSS thorned connector line between steps, vertical stack on mobile
- testimonials: 3 cards; pure-CSS sigil-seal avatars with initials (no external images), quote, name, role
- pricing: 3 equal-height tiers; middle tier featured (accent border, `--shadow-sigil`, badge); `check` Material Symbol lists; per-tier CTA
- faq: accessible accordion with 5-6 real Q&As
- cta: centered composition, seal ornament, headline, email form with full validation + `aria-live` success confirmation
- footer: secondary link groups, Material Symbol social icons, mono copyright line, muted text on `--bg-primary`, visible hover/focus states

## DO / DONT
- do: confine tight ornament to seals, dividers, and card corners framed by `--space-24` dark space; keep `--sigil-grid` `pointer-events: none` at opacity <= 0.2; apply stored theme early in `script.js`
- dont: use inline SVG for thorned linework/seals; ship system font stacks; use `#ffffff` in light mode; let closed FAQ panels remain focusable
