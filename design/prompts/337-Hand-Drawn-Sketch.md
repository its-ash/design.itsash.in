# THEME: Hand-Drawn / Sketch
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2016-present (`claude-artisan/texture`); Excalidraw, tldraw, Basecase feel; doodle, sketchy, hand-illustrated, rough wobbly strokes, marker/pencil textures, friendly, human
- brand: fictional Art & Illustration toolkit (e.g., "Doodlio"); English, friendly, approachable voice; no lorem ipsum or real brand trademarks

## TOKENS
- light: `--bg-primary: #fffdf7` (paper cream; use `#fefefe` only for extra uncovered near-white), `--bg-secondary: #ffffff` (theme-declared card surface), `--bg-surface-strong: #fff5e0`, `--text-primary: #2b2b2b` (ink), `--text-secondary: #5c5c54` (pencil gray), `--primary: #ff6b4a` (coral marker; pair with `#2b2b2b` ink text ~4.9:1, never `#fffaf0` ~2.7:1), `--secondary: #3b7dd8` (ballpoint blue), `--marker: #ffd93b` (highlighter yellow; text over marker band must stay dark ink in both themes), `--text-success: #2f7d32`, `--text-error: #c62828`, `--border-default: #2b2b2b`, `--border-success: #2f7d32`, `--border-error: #c62828`
- dark: charcoal sketchbook under `@media (prefers-color-scheme: dark)` + `.dark`; `--bg-primary: #211d18`, `--bg-secondary: #2b2620`, `--bg-surface-strong: #332d24`, `--text-primary: #f7efdd`, `--text-secondary: #b3a892`, `--primary: #ff8a70`, `--secondary: #7fb1f0`, `--border-default: #f0e6d2`, `--marker: #ffd93b` (unchanged; wrap highlighted text in dark ink); shadows re-based on `rgba(0,0,0,0.55)`
- shape: `--radius-sm: 6px 9px 7px 10px`, `--radius-md: 12px 16px 13px 18px`, `--radius-lg: 22px 28px 24px 30px`, `--radius-pill: 999px`; `--shadow-sm: 2px 3px 0 rgba(43,43,43,0.5)`, `--shadow-md: 3px 5px 0 rgba(43,43,43,0.4)`, `--shadow-lg: 5px 8px 0 rgba(43,43,43,0.3)`; `--sketch-border: 2px solid var(--border-default)`; `--marker-swipe: linear-gradient(180deg, transparent 55%, var(--marker) 55%, var(--marker) 85%, transparent 85%)`; `--spacing-gap: 1rem`, `--space-1/2/3/4/6/8/12/16/24: 4/8/12/16/24/32/48/64/96px`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`
- motion: `--transition-fast: 120ms`, `--transition-normal: 180ms`, `--ease-standard: cubic-bezier(0.34, 1.56, 0.64, 1)`; global `prefers-reduced-motion: reduce` disables transforms, animations, transitions site-wide

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Patrick Hand` (`--font-base`, fallback `'Comic Neue', 'Segoe Print', sans-serif`), `Caveat` (`--font-display`, fallback `'Kalam', 'Patrick Hand', cursive`), `--font-mono: 'Courier New', ui-monospace, monospace` (tiny annotations only)
- scale: `--text-xs: 0.8rem`, `--text-sm: 0.95rem`, `--text-base: 1.05rem`, `--text-lg: 1.2rem`, `--text-xl: 1.5rem`, `--text-2xl: 1.9rem`, `--text-3xl: 2.5rem`, `--text-4xl: 3.4rem`, `--text-5xl: 4.6rem`
- icons: Google Material Symbols Rounded (`<=3deg` rotation for hand-placed feel); no inline SVG, no local icon/image files, no emoji

## COMPONENT OVERRIDES
- btn: `.btn` (`600 var(--text-base)/1`), `--radius-md`, `--sketch-border`, `--shadow-sm`; `.btn--primary` (`--primary` bg, `#2b2b2b` ink text); `.btn--secondary`, `.btn--danger`; hover `rotate(-1deg) translateY(-1px)` + shadow shift; active `translate(1px,1px)` + `box-shadow: none`; focus-visible `3px dashed var(--secondary)` + `3px` offset; `.is-loading` wobbly ink-circle CSS spinner or rotating Material icon
- card: `.card` on `--bg-secondary`, `--sketch-border`, `--radius-lg`, `--shadow-md`, `--space-6` padding; `h3` uses `background-image: var(--marker-swipe); background-repeat: no-repeat; display: inline;`; hover `translateY(-2px)` + `--shadow-lg` + `<=1deg` rotation on interactive cards; `.skeleton` marker-tinted shimmer; `.card--empty` large Material icon + 1-line text
- other: `.badge` (`--marker` bg, `--sketch-border`, `--radius-pill`, `--font-display`, `--text-xs`, `transform: rotate(-2deg)`); `.input` (`--sketch-border`, `--radius-md`, focus border `--secondary` + `--shadow-sm`); FAQ native `<details>`/`<summary>` with sketch border, uneven radius, rotating `expand_more` chevron; `.toast` sketch-card at `--z-toast`; Tailwind Play CDN for structural utilities only (no inline `tailwind.config` script; arbitrary `var(...)` values); strict BEM naming

## SECTIONS
- header: sticky `.nav` sketch-card (`--radius-lg`, `--sketch-border`, `--shadow-sm`, `margin: var(--space-4)`), Caveat wordmark, anchors (Features, How It Works, Pricing, FAQ), sun/moon toggle, primary CTA; hamburger <768px
- hero: rotated `.badge`, Caveat `<h1>` with `--marker-swipe` on key phrase, subhead, `.btn--primary` + `.btn--secondary`, rotated hand-written annotation + CSS sketch arrow pointing at CTA, CSS-only doodle visual (stacked sketch cards or rotated Material-icon cluster; no raster images)
- features: 3 `.card`s (1 col mobile -> 3 col desktop): Material icon in rotated sketch-bordered circle, `<h3>` with marker swipe, friendly copy
- how_it_works: 3 steps: oversized Caveat numerals in sketch circles, title + copy, connected by CSS-drawn sketch arrows (pseudo-element strokes + rotated arrowheads or rotated Material arrows), hidden or vertical on mobile
- testimonials: 3 cards: Material `star` row in `--marker` yellow, Caveat quote, rotated sketch-bordered CSS initials circle avatar, name + role in `--text-secondary`
- pricing: 3 tiers; middle `.card--featured` with rotated "Most popular" `.badge`, stronger shadow, slight scale/rotation; Caveat price, Material `check` list, primary CTA on featured / secondary on others; optional monthly/yearly toggle
- faq: 4-6 `<details>`/`<summary>` accordion items
- cta: full-width `--bg-surface-strong` band, swipe-highlighted `<h2>`, `.form-field` email capture with loading -> success + toast feedback
- footer: sketch top border, brand blurb, Product / Company / Support link groups, Material social icons, copyright

## DO / DONT
- do: apply uneven multi-value radii, 2px ink borders, scratchy offset shadows, marker-swipe highlights, and -1deg to -2deg rotations everywhere; build all doodles, arrows, and textures with CSS + Material Symbols Rounded
- dont: put light `#fffaf0` text on coral, use inline SVG / raster images / emoji, add a modal, or include an inline `tailwind.config` script
